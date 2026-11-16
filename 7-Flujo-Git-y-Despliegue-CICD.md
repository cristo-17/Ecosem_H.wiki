# 7. Flujo Git y Despliegue CI/CD

## 7.1 Estrategia de Ramas

El flujo de control de versiones del proyecto está normado en `CONTRIBUTING.md` y `docs/GIT.md`. Cada tarea o historia funcional se desarrolla en una rama aislada y ningún cambio llega a producción sin haber sido validado previamente en un ambiente de *preview*:

```mermaid
flowchart LR
    MAIN_INIT["main (Versión Estable)"] --> DEV_BASE["develop (Rama de Integración)"]
    DEV_BASE --> FEAT["feature/motor-de-precios (Tarea de docs/prompts/)"]
    DEV_BASE --> FIX["fix/calidad-y-accesibilidad (Corrección QA / a11y)"]
    DEV_BASE --> SPIKE["spike/experimento (Exploración desechable)"]

    FEAT -->|"PR + Preview validado"| DEV_MERGE["develop (Integrado)"]
    FIX -->|"PR + Preview validado"| DEV_MERGE
    DEV_MERGE -->|"Release aprobado"| MAIN_REL["main (Producción)"]
```

### Jerarquía y Propósito de las Ramas

| Rama / Prefijo | Estabilidad | Propósito y Reglas de Uso |
| :--- | :--- | :--- |
| **`main`** | **Producción Estable** | Contiene el código listo para producción. Siempre debe compilar sin errores (`tsc`, `eslint`, `next build`). |
| **`develop`** | **Integración Continua** | Rama base donde convergen los Pull Requests de las tareas completadas antes de promoverse a `main`. |
| **`feature/<nombre-tarea>`** | Desarrollo de Funcionalidad | Una rama por cada tarea funcional o prompt de `docs/prompts/` (ej. `feature/motor-de-precios`, `feature/tarifario-encomiendas`, `feature/flota-y-alertas`, `feature/recuperar-compra`). |
| **`fix/<descripcion>`** | Corrección de Defectos / QA | Correcciones de bugs, accesibilidad o endurecimiento de seguridad (ej. `fix/calidad-y-accesibilidad`, `fix/compra-y-seguridad`). |
| **`docs/<descripcion>`** | Documentación | Actualizaciones exclusivas de documentación técnica, bitácora o guías de contribución (ej. `docs/conflictos-y-contributing`). |
| **`spike/<pregunta>`** | Exploración Desechable | Código experimental para responder una incógnita técnica puntual; no se fusiona directamente a `develop` ni a `main`. |

---

## 7.2 Convención de Commits (*Conventional Commits*)

El repositorio utiliza **Conventional Commits** en español, especificando el ámbito funcional entre paréntesis cuando el cambio afecta a un módulo concreto:

```text
<tipo>(<ámbito opcional>): <descripción concisa en español>
```

### Tipos de Commit Utilizados en el Repositorio

| Tipo | Cuándo Usarlo | Ejemplos Reales del Historial (`docs/GIT.md`) |
| :--- | :--- | :--- |
| **`feat`** | Nueva funcionalidad o conexión de un módulo con las Edge Functions del backend. | `feat(encomiendas): registro, estados y entrega; rastreo`<br/>`feat(embarque): QR firmado sin conexión y manifiesto real` |
| **`fix`** | Corrección de un fallo funcional, visual, de hidratación SSR o de accesibilidad. | `fix(perfil): Mis encomiendas sin guías inventadas`<br/>`fix(embarque): aislar IndexedDB por cuenta de operador` |
| **`docs`** | Cambios en `/docs`, `README.md`, `CONTRIBUTING.md` o Wiki. | `docs: versionar docs/ con el repositorio` |
| **`refactor`** | Reestructuración interna de código o extracción de helpers sin alterar el comportamiento externo. | `refactor(pdf): extraer helpers comunes a lib/pdf/comun.ts` |
| **`test`** | Adición o actualización de pruebas en `tests/` o scripts de verificación en `scripts/`. | `test(embarque): cubrir ventana operativa con precisión de ms` |
| **`chore`** | Actualización de dependencias (`package-lock.json`), configuración de build o `.gitignore`. | `chore(deps): actualizar lockfile tras instalar jsqr` |

### Regla de Oro para Reparto de Commits Atómicos (`docs/GIT.md`)

Cuando se divide trabajo acumulado en múltiples commits por tarea:
1. **Un archivo compartido entra entero en el primer commit que lo necesita**, y el orden de los commits debe respetar estrictamente el grafo de `imports` para que **cada commit individual compile por sí solo**.
2. Se verifica que cada commit compile de forma aislada utilizando un `git worktree` temporal:
   ```bash
   git worktree add --detach ../reparto <commit-hash>
   # Dentro del worktree (enlazando node_modules):
   npx next typegen && npx tsc --noEmit
   git worktree remove ../reparto
   ```

---

## 7.3 Proceso de Pull Requests y Code Review

Antes de abrir un Pull Request hacia `develop` (o aprobar su fusión), el autor y el revisor deben validar el siguiente checklist técnico:

- [ ] **Compuerta automática en verde**:
  - `node --test tests/embarque.test.mjs tests/validacion.test.mjs` pasa al 100%.
  - `npx tsc --noEmit` termina con código `0` (cero errores de tipos y cero uso de `any`).
  - `npx eslint .` termina con `0` errores.
  - `npm run build` genera el build de producción sin fallos.
  - `git diff --check` no reporta espacios residuales ni marcadores de conflicto.
- [ ] **Integridad de Contratos**: Si el PR actualiza `lib/types/contratos-frontend.ts` o `lib/types/contratos-panel.ts`, se comprobó que son copia literal sin ediciones manuales desde el repositorio del backend.
- [ ] **Cumplimiento del Sistema de Diseño v2**:
  - No existen colores hexadecimales sueltos ni atributos `style={{ ... }}` inline (todo usa tokens de `app/globals.css`).
  - Todo botón de red activa `isLoading` con el texto `"Procesando..."`.
  - Los campos bloqueados usan `locked` (`readOnly`), nunca `disabled`.
- [ ] **Privacidad y Seguridad**:
  - Ningún dato personal (DNI, nombres, teléfono, correo) se guarda en `localStorage`, ni se imprime en consola, ni viaja en query params de la URL.
  - Los documentos de identidad en listas o tablas usan `maskDocumento()`.
- [ ] **Verificación en los 3 Viewports (`360×640`, `768×1024`, `1440×900`)**: Sin desbordamiento horizontal y con navegación por teclado (`Tab`, `Escape`, flechas) verificada.
- [ ] **Trazabilidad Documental**: Se registró el avance en `docs/BITACORA.md`, las decisiones arquitectónicas en `docs/DECISIONES.md` y cualquier diagnóstico no trivial en `docs/FALLOS.md`.

---

## 7.4 Despliegue y Configuración en la Nube (Cloudflare Pages / Workers)

### Pipeline de Promoción de Ambientes (`docs/DESPLIEGUE.md`)

```mermaid
flowchart LR
    DEV["1. Desarrollo Local (localhost:3000 + Supabase Dev + SelectorRolDemo)"]
    PREV["2. Preview por Rama (Cloudflare Pages / Workers Preview + Supabase Preview)"]
    PROD["3. Producción (Dominio oficial con TLS + CDN + Supabase Prod)"]

    DEV -->|"Push rama + PR"| PREV
    PREV -->|"QA + verificar-embarque-despliegue.mjs"| PROD
```

> [!IMPORTANT]
> **Regla Inquebrantable de Despliegue:**  
> Ningún cambio llega a **Producción** sin haber sido desplegado y verificado antes en **Preview por rama**. Cuando una funcionalidad incluye cambios de base de datos o contratos (como la ventana de embarque, `docs/VERIFICACION-VENTANA-EMBARQUE.md`), el orden obligatorio de despliegue es:  
> **1.° Migración SQL versionada en Supabase → 2.° Edge Function (`ventas` / `encomiendas` / `flota`) → 3.° Frontend Next.js.**

### Configuración de Compilación para Cloudflare Pages / Workers (`next.config.ts`)

El archivo `next.config.ts` contiene adaptaciones específicas para que la aplicación corra de forma óptima y segura en el runtime de **Cloudflare Workers / Pages**:

1. **Imágenes Servidas sin Optimizador de Node (`images.unoptimized: true`)**:
   - Cloudflare Workers no ejecuta el endpoint `/_next/image` por defecto. Al configurar `unoptimized: true` junto con `qualities: [75, 90]`, se conservan todas las ventajas de `<Image>` (dimensiones explícitas que evitan saltos de layout CLS, `lazy loading` nativo y validación de props) sirviendo los activos originales directamente desde la CDN sin depender de un servidor de transformación de imágenes.
2. **Eliminación Física del Selector de Cuentas de Prueba en Producción (`turbopack.resolveAlias`)**:
   - Cuando Next.js ejecuta `PHASE_PRODUCTION_BUILD` (`npm run build`), el alias de Turbopack sustituye `@/components/layout/SelectorRolDemo` por `@/components/layout/SelectorRolDemo.produccion` (`() => null`), garantizando que ninguna credencial o Server Action de desarrollo llegue al artefacto desplegado (**D-049**).
3. **Política de Cabeceras HTTP y Dueño Único de CSP (`next.config.ts` + `proxy.ts`)**:
   - `poweredByHeader: false` oculta la cabecera `X-Powered-By: Next.js`.
   - `next.config.ts` aplica las 5 cabeceras de endurecimiento en todas las rutas (`/:path*`):
     - `Strict-Transport-Security: max-age=31536000; includeSubDomains`
     - `X-Frame-Options: DENY`
     - `X-Content-Type-Options: nosniff`
     - `Referrer-Policy: strict-origin-when-cross-origin`
     - `Permissions-Policy: camera=(self), microphone=(), geolocation=(), payment=()` *(permite la cámara únicamente al propio origen para el lector QR de `/embarque`)*.
   - **Separación de CSP entre Documentos y Estáticos**:
     - Para `/_next/static/:path*` (que el matcher de `proxy.ts` excluye), `next.config.ts` aplica una política cerrada: `default-src 'none'; base-uri 'none'; frame-ancestors 'none'`.
     - Para todos los documentos HTML y navegaciones, **`proxy.ts` es el único dueño de la cabecera `Content-Security-Policy`**, emitiendo un `nonce` criptográfico fresco en cada respuesta junto con `Cache-Control: private, no-store` para impedir que una CDN reutilice un HTML con un `nonce` antiguo o con cookies de sesión de otro usuario.

### Variables de Entorno en la Nube (Cloudflare / CI)

En los ambientes de **Preview** y **Producción** en Cloudflare Pages / Workers solo deben definirse las dos variables públicas del proyecto Supabase correspondiente a ese ambiente:

| Variable en la Nube | Ambiente Preview | Ambiente Producción |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_SUPABASE_URL` | `https://<proyecto-preview>.supabase.co` | `https://<proyecto-produccion>.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | `<anon-key-publica-preview>` | `<anon-key-publica-produccion>` |

> [!WARNING]
> Nunca configures en Cloudflare Pages / Workers las variables `DEV_CUENTA_*`, ni la `service_role_key` de Supabase, ni claves privadas de firma ECDSA, ni llaves secretas de Culqi/Izipay u OSE/PSE. Todos los secretos transaccionales viven exclusivamente en el entorno seguro de las **Edge Functions de Supabase**.
