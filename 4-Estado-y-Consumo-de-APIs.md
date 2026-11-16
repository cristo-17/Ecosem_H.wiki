# 4. Estado y Consumo de APIs

## 4.1 Manejo del Estado

La arquitectura de estado de **Ecosem H** está diseñada bajo una premisa estricta: **el servidor (PostgreSQL + Edge Functions) es la única fuente de verdad para el inventario de asientos, las tarifas, la vigencia de reservas y los permisos**. El frontend evita gestores globales pesados (no usa Redux ni Zustand) y distribuye el estado en 5 mecanismos especializados según su ciclo de vida:

| Nivel de Estado | Tecnología / Mecanismo | Dónde se Implementa | Qué Datos Almacena y Por Qué |
| :--- | :--- | :--- | :--- |
| **1. Estado Local de Vista** | `useState` / `useReducer` / `useRef` | Vistas cliente (`VentaView.tsx`, `PreciosView.tsx`, `EncomiendasView.tsx`, `FlotaView.tsx`) | Filtros de búsqueda, paso activo del wizard presencial de counter (`buscar → resultados → asientos → datos → confirmado`, **D-018**), borradores de formularios antes de guardar y banderas de carga (`isLoading`). |
| **2. Estado Compartido del Flujo de Compra Web** | React Context (`PurchaseProvider`) + URL (`?reserva=<uuid>`) | `components/pasajes/PurchaseProvider.tsx` (montado en `app/pasajes/comprar/layout.tsx`) | Mantiene en memoria el viaje elegido (`ViajeCompra`), la reserva devuelta por el backend (`ReservationResponse` con precio congelado), borradores de pasajeros/contacto y bandera `pagoIniciado`. Al recargar la página o volver de la pasarela, reconstruye el contexto consultando `GET /v1/reservas/:id` (**D-042**). |
| **3. Identificadores Anónimos de Sesión de Compra** | `sessionStorage` (`ecosemh.sesionCompra`, `ecosemh.reservaId`) | `lib/api/compra.ts` | Guarda únicamente el token anónimo firmado `x-session-token` y el UUID de la reserva para sobrevivir a la redirección de la pasarela de pago (**D-044**). **Jamás almacena datos personales ni el estado de la reserva.** Se limpia automáticamente al cerrar sesión (`olvidarSesionCompra`). |
| **4. Estado Reactivo del Navegador (Hidratación Segura)** | `useSyncExternalStore` | `lib/embarque/useEstadoSincronizacion.ts` y `lib/useIsMounted.ts` | Suscribe a los eventos `online`/`offline` del navegador devolviendo `true` en el snapshot de servidor (`getServerSnapshot = () => true`) para evitar errores de hidratación en Node 21+ (**F-006** / **H-001**), y coordina el montaje seguro de portales (`Modal`, `Toast`). |
| **5. Almacenamiento Offline de Embarque** | **IndexedDB** (`ecosem-embarque:usuario:{userId}`, v2) | `lib/embarque/db.ts` y `app/embarque/DatosPorUsuario.tsx` | Excepción documentada (**D-024**). Almacena los objetos `paquetes` (`keyPath: "tripId"`) y `escaneos` (`keyPath: "scanId"`, índice `"tripId"`). Cada operador autenticado abre una base de datos aislada por su `userId`, impidiendo que dos operadores en el mismo dispositivo vean o sincronicen escaneos ajenos. |

### Vigencia de Reserva Gobernada por el Reloj del Servidor (`useVigenciaReserva.ts`)

El temporizador de 10 minutos del flujo de compra (`components/pasajes/ReservationTimer.tsx`) nunca cuenta 10 minutos hacia atrás con un contador local ingenuo, ya que el reloj del teléfono puede estar desfasado o la pestaña móvil puede suspenderse (**D-043**):
- El tiempo visual restante se calcula en cada segundo como `Date.parse(expiresAt) - ahoraServidor()`.
- La decisión real de si la reserva sigue `activa`, pasó a `vencida` o fue `comprada` la toma exclusivamente el estado devuelto por `GET /v1/reservas/:id/pasajeros` (`consultarReserva`), consultado cada **30 segundos**, al recuperar el foco/visibilidad de la pestaña (`visibilitychange` / `focus`), y cada **5 segundos** cuando el reloj visual llega a cero (`CONSULTA_EN_CERO_MS`).

---

## 4.2 Capa de Servicios (`lib/api/*`)

Todas las llamadas a los servicios de negocio se realizan desde el navegador hacia las tres **Edge Functions de Supabase** (`ventas`, `encomiendas` y `flota`) a través de un único cliente HTTP centralizado sin dependencias externas: **`lib/api/cliente.ts`**.

### Arquitectura del Cliente HTTP (`lib/api/cliente.ts`)

1. **Resolución de Servicio (`urlServicio`)**: Construye la URL base `${NEXT_PUBLIC_SUPABASE_URL}/functions/v1/${servicio}${ruta}` e inyecta automáticamente la cabecera `apikey: NEXT_PUBLIC_SUPABASE_ANON_KEY`.
2. **Timeout Resiliente (`TIEMPO_LIMITE_MS = 15_000`)**: Aplica un `AbortController` de 15 segundos que cubre tanto la conexión como la lectura completa del cuerpo JSON, pensado para señales móviles lentas en terminales de altura.
3. **Reintentos Automáticos en `503 Service Unavailable` con Jitter**:
   - Cuando el pooler de base de datos devuelve `503` (`SERVICE_BUSY`), `pedirJson` reintenta automáticamente hasta `RETRY_MAX_ATTEMPTS` (**4 veces**) calculando la espera mediante `retryDelayMs(attempt, retryAfterSeconds)` del contrato (duplicación exponencial acotada a `30_000 ms` con jitter aleatorio entre el 50% y el 100% del techo) y notificando a la UI mediante el callback `onReintento`.
4. **Clasificación Tipada de Errores (`ApiError`)**:

```ts
// Extracto real de lib/api/cliente.ts
export type TipoFalla = "red" | "tiempo" | "ocupado" | "servidor";

export class ApiError extends Error {
  constructor(
    readonly tipo: TipoFalla,
    message: string,
    readonly codigo: ErrorCode | null = null,
    readonly correlationId: string | null = null,
    readonly detalles: ErrorDetails | null = null,
  ) {
    super(message);
    this.name = "ApiError";
  }
}
```

### Mapa Completo de Módulos de la Capa `lib/api/`

| Módulo | Servicio Destino | Credencial Utilizada | Responsabilidad y Endpoints Principales |
| :--- | :--- | :--- | :--- |
| `lib/api/cliente.ts` | `ventas` \| `encomiendas` \| `flota` | `apikey` (Anon Key) | Primitiva `pedirJson<T>()`, manejo de timeouts de 15s, backoff de `503` y estimación de `ahoraServidor()`. |
| `lib/api/viajes.ts` | `ventas` | Pública / `Bearer` (Supervisor) | Catálogo público (`GET /v1/catalogo` con caché en vuelo), búsqueda de viajes (`GET /v1/viajes`) y gestión de conductores/buses del viaje (`/v1/viajes/:id/conductores`, `/v1/viajes/:id/bus`, `/v1/buses/desde-flota`). |
| `lib/api/compra.ts` | `ventas` | `x-session-token` y/o `Bearer` | Ciclo completo de compra web: crear sesión (`POST /v1/sesiones`), plano de asientos (`GET /v1/viajes/:id/asientos`), reservar (`POST /v1/reservas`), liberar (`DELETE`), recuperar (`GET /v1/reservas/:id`), guardar pasajeros/contacto (`PUT`), iniciar pago (`POST /v1/reservas/:id/pago`), obtener boletos (`GET /v1/reservas/:id/boletos`) y traductor `mensajeCompra(error)`. |
| `lib/api/cuenta.ts` | Todos (`conCuenta`) | `Authorization: Bearer <jwt>` | Wrapper autenticado `conCuenta<T>()`, vinculación de compras de la pestaña (`POST /v1/sesiones/vincular`) y listado de compras del perfil (`GET /v1/reservas`). |
| `lib/api/caja.ts` | `ventas` | `Bearer` (`counter`/`supervisor`) | Venta presencial en efectivo sin reserva previa (`POST /v1/caja/ventas`), consulta de arqueo del turno activo (`GET /v1/caja/arqueo`) y cierre de turno (`POST /v1/caja/cierres`). |
| `lib/api/operacion.ts` | `ventas` | `Bearer` (`counter`/`supervisor`/`embarque`) | Viajes operativos del día (`GET /v1/operacion/viajes`), versiones y generación de manifiesto SUTRAN (`/v1/operacion/viajes/:id/manifiestos`), descarga de paquete de embarque (`GET /v1/embarque/viajes/:id/paquete`), sincronización por lotes (`POST /v1/embarque/sincronizacion`), regla de ventana (`/v1/configuracion/embarque`) e incidencias (`/rechazados`). |
| `lib/api/ventas.ts` | `ventas` | `Bearer` (`counter`/`supervisor`) | Búsqueda de compra por código, reimpresión auditada de boletos (`POST /v1/boletos/reimpresiones`) e historial de impresiones (`GET /v1/impresiones`, solo supervisor). |
| `lib/api/precios.ts` | `ventas` | `Bearer` (`supervisor`) | Tarifas por ruta (`GET/PUT /v1/tarifas-ruta`), factores de precio (`GET/POST/PUT /v1/factores-precio`), simulador real (`GET /v1/viajes/:id/precio`) y auditoría (`GET /v1/auditoria-tarifas`). |
| `lib/api/tarifario.ts` | `encomiendas` | `Bearer` (`supervisor`) | Configuración de rangos de peso por ruta (`GET /v1/tarifario`, `PUT /v1/tarifario/rutas`), recargo por valor declarado (`PUT /v1/tarifario/recargo-valor-declarado`) y escalones de exceso de equipaje (`GET/PUT /v1/tarifario/equipaje`). |
| `lib/api/encomiendas.ts` | `encomiendas` | Pública (rastreo/cotizar) / `Bearer` | Cotización compartida público/counter (`POST /v1/encomiendas/cotizaciones`), registro (`POST /v1/encomiendas`), cobro (`POST /:id/cobro`), búsqueda por guía (`GET /v1/encomiendas/guia/:guia`), cambio de estado (`POST /:id/eventos`), entrega con validación de DNI (`POST /:id/entrega`) y rastreo público (`GET /v1/encomiendas/rastreo/:guia`). |
| `lib/api/flota.ts` | `flota` | `Bearer` (`supervisor`) | Unidades (`GET/POST/PUT /v1/unidades`), documentos versionados y cobertura por fecha (`/v1/unidades/:id/documentos`), conductores (`GET/POST/PUT /v1/conductores`) y bandeja de alertas con atención (`GET /v1/alertas`, `POST /v1/alertas/:id/atencion`). |
| `lib/api/personal.ts` | `ventas` | `Bearer` (`supervisor`) | Listado, alta por correo y edición de rol/agencia/activo del personal operativo (`GET/POST/PUT /v1/personal`). |

---

## 4.3 Autenticación, Autorización y Protección de Rutas

### Flujo de Sesión y Tokens (Supabase Auth SSR)

1. **Almacenamiento en Cookies SSR (`@supabase/ssr`)**:
   - La sesión de Supabase Auth vive en cookies gestionadas por `createServerClient` (`lib/supabase/servidor.ts` y `proxy.ts`) y leídas en el cliente por `createBrowserClient` (`lib/supabase/navegador.ts`).
2. **Verificación Criptográfica en el Servidor (`lib/auth/sesion.ts`)**:
   - En lugar de confiar en los datos de la cookie sin verificar, `obtenerSesion()` (memorizada por request mediante `React.cache`) invoca `supabase.auth.getClaims()`.
   - `getClaims()` verifica la firma **ES256** del JWT contra las claves públicas del proyecto Supabase.
   - El rol del usuario (`pasajero` | `counter` | `supervisor` | `embarque`) y su agencia (`terminalId`) se extraen exclusivamente de los custom claims firmados `claims.app_rol` y `claims.app_terminal_id`, **nunca de `user_metadata`** (que el propio usuario podría modificar).
3. **Confirmación de Correo y Recuperación de Clave (`app/auth/confirmar/route.ts`)**:
   - Los correos de confirmación de registro y restablecimiento de contraseña redirigen a `GET /auth/confirmar?code=...&siguiente=...`.
   - El Route Handler intercambia el `code` (`exchangeCodeForSession`) o `token_hash` (`verifyOtp`) por una sesión activa y redirige únicamente a una ruta interna validada por `rutaInterna()` (`lib/auth/rutas.ts`), bloqueando ataques de *Open Redirect*.

### Protección Multicapa de Rutas Privadas y Públicas

```ts
// Extracto real de lib/auth/sesion.ts
export async function exigirAcceso(
  requisito: "sesion" | "panel" | "embarque" | "supervisor",
  rutaActual: string,
): Promise<Acceso> {
  const sesion = await obtenerSesion();
  if (!sesion) redirect(rutaIngreso(rutaActual));
  const permitido =
    requisito === "sesion" ||
    (requisito === "panel" && usaPanel(sesion.rol)) ||
    (requisito === "embarque" && puedeEmbarcar(sesion.rol)) ||
    (requisito === "supervisor" && esSupervisor(sesion.rol));
  return { tipo: permitido ? "permitido" : "denegado", sesion };
}
```

### Diagrama de Secuencia: Autenticación, Renovación en `proxy.ts` y Guardia de Roles

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario / Operador
    participant P as proxy.ts (Next.js Runtime)
    participant L as Layout SSR (app/panel/layout.tsx)
    participant S as lib/auth/sesion.ts
    participant SA as Supabase Auth (JWKS / SSR)
    participant EF as Edge Function (ventas / flota)

    U->>P: GET /panel/precios (con cookies de sesión)
    Note over P: Genera nonce aleatorio y cabecera Content-Security-Policy por respuesta
    P->>SA: supabase.auth.getClaims()
    alt Token de acceso vencido pero Refresh Token válido
        SA-->>P: Renueva sesión y entrega nuevas cookies
        P->>P: setAll() escribe cookies en Request y Response
    end

    alt Sin sesión activa en ruta protegida (/panel, /embarque, /mi-perfil)
        P-->>U: 307 Redirect -> /ingresar?siguiente=/panel/precios (con CSP)
    else Con sesión activa
        P->>L: Continúa al árbol de Server Components (con header x-nonce)
        L->>S: exigirAcceso("panel", "/panel")
        S->>SA: Verifica firma ES256 y extrae claims.app_rol
        alt Rol es "pasajero" o "embarque"
            S-->>L: { tipo: "denegado", sesion }
            L-->>U: Renderiza AccesoDenegado (sin montar hijos)
        else Rol es "counter" o "supervisor"
            Note over L: Sub-layout app/panel/precios/layout.tsx ejecuta exigirAcceso("supervisor", "/panel/precios")
            alt Rol es "counter" en módulo exclusivo de supervisor
                L-->>U: Renderiza AccesoDenegado
            else Rol es "supervisor"
                L-->>U: Renderiza PreciosView.tsx (HTML + Nonce CSP)
                U->>EF: PUT /functions/v1/ventas/v1/tarifas-ruta (Bearer JWT)
                EF->>EF: Verifica JWT + personal activo en PostgreSQL
                EF-->>U: 200 OK (Tarifa actualizada y auditada)
            end
        end
    end
```
