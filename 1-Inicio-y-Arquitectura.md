# 1. Inicio y Arquitectura

## 1.1 Visión General del Sistema

**Ecosem H (`ecosem-h`)** es la aplicación web e interfaz operativa oficial de **EMPCOSEM S.A. (RUC 20573328168)**, empresa de transporte terrestre interprovincial de pasajeros y carga/encomiendas que opera en el corredor de la sierra central del Perú (**Lima – Cerro de Pasco – Huancayo**).

### Propósito de Negocio
El proyecto nació bajo la decisión arquitectónica **D-001** (*Reconstruir en vez de evolucionar WordPress*), ya que los requerimientos transaccionales y regulatorios exceden las capacidades de un CMS de contenido:
- **Eliminar la sobreventa de asientos (D-002)**: Garantizar un inventario único y transaccional con bloqueo pesimista (`SELECT ... FOR UPDATE`), expiración automática de reservas temporales a los 10 minutos y congelamiento del precio cotizado desde la selección del asiento hasta la emisión del boleto.
- **Cumplimiento normativo peruano**:
  - **SUNAT (RS 156-2003/SUNAT)**: Emisión de Boleto de Viaje con documento completo del pasajero, soporte opcional para sustento tributario (`billTo` con RUC y Razón Social, **D-045** / **D-046**) y auditoría numerada de impresiones/reimpresiones (`/panel/impresiones`).
  - **SUTRAN / MTC (RENAT DS 017-2009-MTC)**: Generación de Manifiesto de Pasajeros versionado en formato A4 horizontal (`lib/pdf/manifiesto.ts`), control de asignaciones de buses y conductores con licencias vigentes, y registro de menores de edad y menores en brazos.
  - **INDECOPI (Ley N.° 29571 y DS 011-2011-PCM)**: Libro de Reclamaciones virtual operativo (`/libro-de-reclamaciones`), Condiciones Generales del Contrato de Viaje literales (`/terminos`) y motor de precios por reglas explícitas y auditables con tope máximo obligatorio por ruta (**D-003**).
  - **Protección de Datos Personales (Ley N.° 29733 y DS 016-2024-JUS)**: Enmascaramiento obligatorio de documentos en pantalla (`maskDocumento`), registro mínimo sin solicitar DNI ni celular al crear cuenta (**D-047**) y vinculación segura de compras mediante token de sesión firmado (**D-048**).
- **Operación resiliente en terminales de altura**: Soportar conexiones lentas o intermitentes en ruta y terminales (timeouts holgados de `15_000 ms`, reintentos automáticos con backoff exponencial ante `503 Service Unavailable`) y **validación de embarque 100% sin conexión** en el andén mediante PWA con criptografía asimétrica **ECDSA P-256** (**D-054**).

### Usuarios Principales y Roles (`RolUsuario`)

El sistema distingue 4 roles verificados criptográficamente en el servidor a partir del claim `app_rol` del JWT de Supabase Auth (`lib/auth/roles.ts`), además del visitante sin sesión:

| Rol (`RolUsuario`) | Descripción del Actor | Rutas y Capacidades Autorizadas |
| :--- | :--- | :--- |
| **Visitante (Sin sesión)** | Comprador de pasajes en autoservicio o remitente/destinatario de encomiendas. | `/` (Buscador y rutas activas), `/pasajes/resultados`, `/pasajes/comprar/*` (Asientos, Datos, Pago, Confirmación + descarga PDF), `/encomiendas/enviar` (Cotizador), `/encomiendas/rastrear` (Rastreo público por guía), `/nosotros`, `/ayuda`, `/terminos`, `/privacidad`, `/libro-de-reclamaciones`, `/ingresar`, `/registro`, `/recuperar-clave`. |
| **`pasajero`** | Cliente autenticado con cuenta de correo en Supabase Auth. | Todo el portal público + `/mi-perfil` (pestañas *Mis viajes* y *Mis encomiendas*) + vinculación automática de reservas/compras realizadas en la misma pestaña (`POST /v1/sesiones/vincular`). |
| **`embarque`** | Operador de andén con dispositivo móvil / lector QR. | Exclusivamente `/embarque` y `/embarque/[viajeId]` (descarga de paquete de viaje a IndexedDB, lectura de QR por cámara/lector externo, validación offline ECDSA P-256 y sincronización por lotes). Si intenta acceder a `/panel`, recibe `<AccesoDenegado>` con redirección guiada a `/embarque`. |
| **`counter`** | Agente de mostrador asignado a una agencia específica (`app_terminal_id`). | Acceso a `/embarque` + secciones operativas de `/panel`: `/panel` (Índice), `/panel/viajes` y `/panel/viajes/[id]` (consulta y generación de manifiesto SUTRAN), `/panel/venta` (venta presencial en efectivo), `/panel/caja` (arqueo de su turno activo y cierre), `/panel/encomiendas` (registro, cobro, cambio de estado y entrega) y `/panel/impresiones` (reimpresión auditada). |
| **`supervisor`** | Administrador operativo y comercial (sin agencia fija: `terminalId = null`). | Acceso total a `/embarque` y a **todas** las rutas de `/panel/*`, incluyendo los módulos exclusivos con layout anidado de protección (**D-029**): `/panel/precios` (motor de precios y simulador), `/panel/tarifario` (rangos de encomiendas, equipaje y valor declarado), `/panel/flota` y `/panel/flota/[placa]` (unidades y documentos versionados), `/panel/conductores`, `/panel/alertas`, `/panel/personal` y `/panel/embarque` (regla de ventana de embarque e incidencias). |

---

## 1.2 Stack Tecnológico

Todas las dependencias están estrictamente acotadas para mantener el bundle liviano y evitar librerías redundantes (`package.json`):

| Categoría | Paquete / Tecnología | Versión Exacta (`package.json`) | Propósito en el Proyecto |
| :--- | :--- | :--- | :--- |
| **Framework Web** | `next` | `16.3.4` | Framework Full-Stack React con **App Router**, Server Components, Server Actions, Route Handlers, `proxy.ts` y compilador **Turbopack**. |
| ** Librería UI** | `react` / `react-dom` | `19.2.8` | Renderizado declarativo, hooks de concurrencia y estado (`useSyncExternalStore`, `useId`, `cache`), y Server Actions. |
| **Lenguaje** | `typescript` | `^5` | Tipado estático estricto (`strict: true`, `noEmit: true`), sincronizado con los contratos generados del backend (`lib/types/contratos-*.ts`). |
| **Estilos y Diseño** | `tailwindcss` / `@tailwindcss/postcss` | `^4` | Motor CSS utility-first configurado mediante directiva `@theme` en `app/globals.css` (Sistema de Diseño Ecosem H v2). |
| **Autenticación SSR** | `@supabase/ssr` | `0.12.7` | Gestión de sesiones de Supabase Auth basadas en cookies `httpOnly`/SSR tanto en `proxy.ts`, Server Components (`lib/supabase/servidor.ts`) como en navegador (`lib/supabase/navegador.ts`). |
| **Cliente Auth / Tipos** | `@supabase/supabase-js` | `2.117.2` | Operaciones de autenticación (`signInWithPassword`, `signUp`, `resetPasswordForEmail`, `updateUser`, `getClaims`, `getSession`). |
| **Generación de PDF** | `pdf-lib` | `^1.17.1` | Generación dinámica en cliente (importación diferida) del Boleto de Viaje A4 vertical (`lib/pdf/boleto.ts`) y del Manifiesto SUTRAN A4 horizontal (`lib/pdf/manifiesto.ts`). |
| **Generación de QR** | `qrcode` / `@types/qrcode` | `^1.5.4` / `^1.5.6` | Renderizado del código QR firmado (`EH1.<kid>...`) como imagen PNG y matriz vectorial dentro de los boletos web y PDF. |
| **Escaneo QR Fallback** | `jsqr` | `1.4.0` | Decodificador QR puro en JavaScript para navegadores que no implementan la API nativa `BarcodeDetector` (ej. iOS Safari) en `/embarque` (`lib/embarque/lector.ts`). |
| **Calidad / Linter** | `eslint` / `eslint-config-next` | `^9` / `16.3.4` | Linter estático con Flat Config (`eslint.config.mjs`) integrando `core-web-vitals` y reglas estrictas de TypeScript y React Hooks. |
| **Tipado Runtime Node** | `@types/node` / `@types/react` / `@types/react-dom` | `^20` / `^19` / `^19` | Definiciones de tipos para APIs de Node.js (pruebas `node:test`, `crypto`) y React 19. |

---

## 1.3 Estructura de Carpetas

A continuación se detalla el árbol real del repositorio y la responsabilidad arquitectónica de cada directorio y archivo clave:

```text
ecosem-h/
├── app/                                  # Rutas y vistas de Next.js 16 (App Router)
│   ├── auth/confirmar/route.ts           # Route Handler GET: canjea code/token_hash de correo por sesión SSR
│   ├── ayuda/                            # Centro de ayuda y FAQ agrupadas en acordeón accesible
│   ├── embarque/                         # PWA Offline-First para validación de boletos en andén
│   │   ├── [viajeId]/                    # Pantalla de escaneo QR por cámara/lector y cola de sincronización
│   │   ├── DatosPorUsuario.tsx           # Aísla la base IndexedDB por userId autenticado
│   │   ├── EmbarqueHeader.tsx            # Cabecera con estado En línea/Sin conexión y botón de sincronizar
│   │   ├── RegistrarServiceWorker.tsx    # Registra /embarque-sw.js con scope "/embarque/"
│   │   ├── SeleccionViajeView.tsx        # Descarga y caché local de paquetes de viaje del día
│   │   └── layout.tsx                    # Guardia SSR exigirAcceso("embarque") + metadata PWA
│   ├── encomiendas/
│   │   ├── enviar/                       # Cotizador público conectado a GET /v1/catalogo y POST cotizar
│   │   └── rastrear/                     # Rastreo público por código de guía con EncomiendaTimeline
│   ├── ingresar/                         # Inicio de sesión con correo/contraseña y vinculación de compras
│   ├── libro-de-reclamaciones/           # Formulario legal Ley 29571 (enlazado desde el Footer)
│   ├── mi-perfil/                        # Historial del pasajero autenticado (Mis viajes / Mis encomiendas)
│   ├── mis-viajes/                       # Redirect SSR permanente hacia /mi-perfil
│   ├── nosotros/                         # Página institucional, misión/visión y carrusel Cover Flow de flota
│   ├── panel/                            # Backoffice operativo y administrativo (protegido por rol)
│   │   ├── alertas/                      # Bandeja de alertas de flota (solo supervisor)
│   │   ├── caja/                         # Arqueo de turno activo y cierre de caja (counter/supervisor)
│   │   ├── conductores/                  # Catálogo, alta y control de licencias/horas (solo supervisor)
│   │   ├── embarque/                     # Configuración de regla de ventana e incidencias (solo supervisor)
│   │   ├── encomiendas/                  # Registro, cobro, cambio de etapa y entrega en agencia
│   │   ├── flota/ y flota/[placa]/       # Unidades, kilometraje y documentos versionados (solo supervisor)
│   │   ├── impresiones/                  # Reimpresión auditada y numerada de boletos
│   │   ├── personal/                     # Gestión de usuarios operativos y roles (solo supervisor)
│   │   ├── precios/                      # Tarifas base, topes, factores, simulador y auditoría (supervisor)
│   │   ├── tarifario/                    # Tarifas de encomiendas, equipaje y valor declarado (supervisor)
│   │   ├── venta/                        # Wizard de venta presencial en efectivo en una sola vista
│   │   ├── viajes/ y viajes/[id]/        # Salidas del día, asignación bus/chofer y Manifiesto SUTRAN PDF
│   │   ├── layout.tsx                    # Guardia SSR exigirAcceso("panel") y barra de navegación interna
│   │   └── page.tsx                      # Índice de tarjetas operativas según rol
│   ├── pasajes/
│   │   ├── resultados/                   # Resultados de búsqueda, filtros por clase/franja y selección
│   │   └── comprar/                      # Flujo de checkout de 4 pasos envuelto en <PurchaseProvider>
│   │       ├── asientos/                 # Paso 2: Mapa de bus de 2 pisos y bloqueo temporal de reserva
│   │       ├── datos/                    # Paso 3: Formularios de pasajeros, menores y contacto
│   │       ├── pago/                     # Paso 4: Resumen congelado, sustento RUC y redirección a pasarela
│   │       └── confirmacion/             # Retorno de pasarela, polling de webhook, QR y descarga de PDF
│   ├── privacidad/                       # Política de Privacidad (Ley N.° 29733 y DS 016-2024-JUS)
│   ├── recuperar-clave/                  # Solicitud de enlace y cambio de contraseña (/nueva)
│   ├── registro/                         # Alta de cuenta mínima (nombre, correo, contraseña)
│   ├── styleguide/                       # Catálogo vivo interactivo de todos los componentes UI
│   ├── terminos/                         # Términos y las 11 Condiciones Generales del Contrato de Viaje
│   ├── globals.css                       # Tokens de diseño Tailwind CSS v4 (@theme)
│   ├── layout.tsx                        # RootLayout SSR: fuente IBM Plex Sans, Nonce CSP, Toast y ShellPublico
│   ├── not-found.tsx                     # Pantalla 404 personalizada institucional
│   └── page.tsx                          # Portada principal (Hero, buscador, TrustRow, Nuestras rutas)
├── components/                           # Componentes React organizados por capa y dominio
│   ├── ui/                               # 16 primitivos reutilizables del Sistema de Diseño v2
│   ├── layout/                           # TopBar, Footer, ShellPublico, PanelMenu, AccesoDenegado, SelectorRolDemo
│   ├── home/                             # Hero, SearchForm, ServiceTabs, PassengerStepper, OurRoutes, TrustRow
│   ├── pasajes/                          # PurchaseProvider, SeatMap, ReservationTimer, QrBoleto, useVigenciaReserva
│   ├── encomiendas/                      # DesgloseCotizacion compartido entre público y counter
│   ├── nosotros/                         # FleetCarousel (Cover Flow accesible) y BuscarPasajesCta
│   ├── panel/                            # EstadoFlota y RegistroFlota
│   ├── perfil/                           # MisViajesTab y MisEncomiendasTab
│   └── legal/                            # SeccionPendiente
├── lib/                                  # Lógica de dominio, clientes HTTP, autenticación, criptografía y PDF
│   ├── api/                              # Adaptadores tipados hacia las 3 Edge Functions (ventas, encomiendas, flota)
│   ├── auth/                             # Verificación de sesión SSR, Server Actions, roles y rutas seguras
│   ├── embarque/                         # Motor offline: IndexedDB, verificación ECDSA P-256, cámara y sync
│   ├── pdf/                              # Generadores con pdf-lib: comun.ts, boleto.ts y manifiesto.ts
│   ├── supabase/                         # Clientes SSR (servidor.ts) y Browser (navegador.ts)
│   ├── types/                            # Contratos inmutables generados desde el backend (contratos-*.ts)
│   ├── asientos.ts                       # Traducción del plano de asientos de la API (planoDesdeApi)
│   ├── cn.ts                             # Helper ligero para clases condicionales (sin clsx)
│   ├── contacto.ts                       # Fuente única de teléfono de central telefónica
│   ├── format.ts                         # Formateadores es-PE (hora 12h AM/PM, S/, fechas y maskDocumento)
│   ├── routes.ts                         # Diccionario centralizado RUTAS y builders de URLs dinámicas
│   ├── servicios.ts                      # Catálogo de clases comerciales (Ejecutivo, Confort, Suite)
│   └── validacion.ts                     # Validadores isomórficos de nombres Unicode, correo y contraseña
├── public/                               # Activos estáticos, imágenes de marca, manifest.webmanifest y embarque-sw.js
├── scripts/                              # Script de verificación post-despliegue (verificar-embarque-despliegue.mjs)
├── tests/                                # Suite de pruebas unitarias con node:test (embarque y validacion)
├── docs/                                 # Documentación viva, decisiones (D-001..D-055+), bitácora, QA y prompts
├── proxy.ts                              # Proxy de Next.js 16: genera CSP con nonce por respuesta y renueva sesión
└── next.config.ts                        # Cabeceras HTTP de endurecimiento, CSP estáticos y alias Turbopack
```

---

## 1.4 Patrón de Arquitectura

El proyecto implementa una **Arquitectura Híbrida Basada en Dominios sobre Next.js App Router**, combinando **Server Components (RSC)** para seguridad, sesión e inicialización de rutas, con **Client Components (`*View.tsx`)** e **islas interactivas** que consumen directamente las **Edge Functions de Supabase** mediante contratos tipados de extremo a extremo.

### Principios Arquitectónicos Clave

1. **Separación Estricta `page.tsx` (Servidor) vs. `*View.tsx` (Cliente)**:
   - Cada ruta en `app/**/page.tsx` o `app/**/layout.tsx` es un **Server Component** que ejecuta validaciones de acceso en el servidor (`exigirAcceso`, `obtenerSesion`), define metadatos SEO/PWA y lee parámetros iniciales antes de montar la vista interactiva (`VentaView.tsx`, `PreciosView.tsx`, `EscaneoView.tsx`, etc.).
2. **Defensa en Profundidad para Rutas y Seguridad (`proxy.ts` → `layout.tsx` → Edge Functions)**:
   - **Nivel 1 (`proxy.ts`)**: Se ejecuta en cada petición de documento antes del renderizado. Genera un `nonce` criptográfico único por respuesta para la política `Content-Security-Policy` (sin `unsafe-inline` en scripts), renueva transparentemente los tokens vencidos de Supabase Auth escribiendo las cookies actualizadas y aplica un filtro optimista redirigiendo a `/ingresar` si se intenta visitar `/panel`, `/embarque` o `/mi-perfil` sin sesión.
   - **Nivel 2 (`layout.tsx` + `lib/auth/sesion.ts`)**: Los layouts de servidor (`app/panel/layout.tsx`, `app/embarque/layout.tsx` y los sub-layouts de supervisor como `app/panel/precios/layout.tsx`) llaman a `exigirAcceso()`, que verifica la firma **ES256** del JWT mediante `supabase.auth.getClaims()` y comprueba el rol firmado (`app_rol`).
   - **Nivel 3 (Servicios Backend)**: Toda petición desde el navegador (`lib/api/cuenta.ts` → `conCuenta`) adjunta el header `Authorization: Bearer <access_token>`. Las Edge Functions vuelven a validar el token y comprueban en base de datos que el operador siga activo.
3. **Contratos Inmutables Generados desde el Backend (`lib/types/contratos-*.ts`)**:
   - El frontend no inventa ni duplica interfaces de red: copia literalmente los archivos `contratos-frontend.ts` y `contratos-panel.ts` generados por el repositorio backend (`deno task contratos:frontend`, verificados por hash SHA-256).
4. **Aislamiento de Herramientas de Desarrollo en Build de Producción (D-049)**:
   - La barra flotante para alternar cuentas de prueba (`SelectorRolDemo.tsx`) se excluye físicamente del bundle de producción mediante un alias de compilación en `next.config.ts` (`turbopack.resolveAlias`), reemplazándola por un módulo vacío (`SelectorRolDemo.produccion.tsx`) cuando `fase === PHASE_PRODUCTION_BUILD`.

### Diagrama de Flujo de Módulos y Capas

```mermaid
flowchart LR
    subgraph AppRouter["1. Capa de Rutas (app/)"]
        PROXY["proxy.ts (Nonce CSP + Refresh Cookie)"]
        LAYOUT["Layouts SSR (RootLayout / PanelLayout / EmbarqueLayout)"]
        PAGE["page.tsx (RSC: Guardias y Parámetros)"]
        VIEW["*View.tsx (Client: Interacción y Formularios)"]
    end

    subgraph Componentes["2. Capa de Componentes (components/)"]
        SHELL["layout/ShellPublico.tsx (Oculta TopBar/Footer en rutas internas)"]
        DOMAIN["pasajes/ · encomiendas/ · panel/ (PurchaseProvider, SeatMap, DesgloseCotizacion)"]
        UI["ui/* (Button, Input, Select, DatePicker, Modal, Toast)"]
    end

    subgraph DominioLib["3. Capa de Servicios y Dominio (lib/)"]
        AUTH_LIB["lib/auth/* (sesion.ts, acciones.ts, roles.ts)"]
        API_LIB["lib/api/* (cliente.ts, compra.ts, operacion.ts, flota.ts)"]
        EMB_LIB["lib/embarque/* (db.ts, decidir.ts, qr.ts, sync.ts)"]
        PDF_LIB["lib/pdf/* (boleto.ts, manifiesto.ts, comun.ts)"]
        TYPES["lib/types/* (contratos-frontend.ts, contratos-panel.ts)"]
    end

    subgraph Externos["4. Infraestructura Externa"]
        SUPA["Supabase Auth y Edge Functions (/functions/v1/ventas · encomiendas · flota)"]
        IDB_STORE[("IndexedDB + WebCrypto (Navegador del Operador)")]
    end

    PROXY --> LAYOUT --> PAGE --> VIEW
    LAYOUT --> SHELL
    LAYOUT --> AUTH_LIB
    VIEW --> DOMAIN --> UI
    VIEW --> API_LIB
    VIEW --> EMB_LIB
    VIEW --> PDF_LIB
    API_LIB --> TYPES
    EMB_LIB --> TYPES
    AUTH_LIB --> SUPA
    API_LIB --> SUPA
    EMB_LIB <--> IDB_STORE
```
