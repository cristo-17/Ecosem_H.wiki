# 2. Instalación y Configuración

## 2.1 Requisitos Previos

Para ejecutar, compilar y probar el repositorio **Ecosem H (`ecosem-h`)** localmente, asegúrate de contar con las siguientes herramientas instaladas en tu sistema operativo (Windows, macOS o Linux):

| Herramienta | Versión Requerida | Notas Técnicas |
| :--- | :--- | :--- |
| **Node.js** | `>= 20.x` (Recomendado `22.x LTS`) | Requerido por Next.js `16.3.4`, `@types/node: ^20` y para ejecutar la suite de pruebas nativa con soporte de TypeScript y hooks de módulos (`node --test` y `node:module` `registerHooks`). |
| **Gestor de Paquetes** | `npm` (`>= 10.x`) | El proyecto utiliza **exclusivamente `npm`** y mantiene el árbol de dependencias fijado mediante `package-lock.json` en la raíz. No mezclar con `yarn` ni `pnpm`. |
| **Git** | `>= 2.40+` | Necesario para manejo de ramas, `git worktree` en validaciones de commits y `git diff --check`. |
| **Navegador Basado en Chromium** | Chrome / Edge actualizados | Requerido en desarrollo para depurar el Service Worker (`/embarque-sw.js`), inspeccionar almacenes de `IndexedDB` y probar la API nativa `BarcodeDetector` en la PWA de embarque. |

### Extensiones Recomendadas para VS Code / Antigravity

Para garantizar que el autocompletado de tokens de diseño, la validación de tipos y el formateo funcionen sin fricción, instala las siguientes extensiones en tu editor:

1. **Tailwind CSS IntelliSense** (`bradlc.vscode-tailwindcss`): Autocompletado de las clases utilitarias y de los tokens personalizados definidos bajo `@theme` en `app/globals.css` (`bg-primary`, `text-navy`, `rounded-pill`, `shadow-medium`, etc.).
2. **ESLint** (`dbaeumer.vscode-eslint`): Ejecución en tiempo real de las reglas de `eslint.config.mjs` (`next/core-web-vitals` y `next/typescript`).
3. **TypeScript and JavaScript Language Features** (Nativo, usando la versión del workspace `^5`): Validación instantánea de los contratos de `lib/types/contratos-frontend.ts` y `lib/types/contratos-panel.ts`.
4. **Error Lens** (`usernamehw.errorlens`) *(Opcional)*: Visualización inline de errores de compilación TypeScript y advertencias de accesibilidad.

---

## 2.2 Paso a Paso de Instalación Local

1. **Ubícate en el directorio raíz del proyecto e instala las dependencias exactas**:
   ```bash
   npm install
   ```

2. **Crea tu archivo local de variables de entorno** copiando la plantilla versionada `.env.example`:
   ```bash
   cp .env.example .env.local
   ```
   *(En Windows PowerShell: `Copy-Item .env.example .env.local`)*

3. **Completa los valores en `.env.local`** siguiendo la tabla de la sección 2.3.

4. **Inicia el servidor de desarrollo**:
   ```bash
   npm run dev
   ```
   La aplicación estará disponible en `http://localhost:3000`.

> [!IMPORTANT]
> **Configuración de CORS con el Backend de Supabase:**  
> Las Edge Functions de Ecosem H autorizan por CORS el origen `http://localhost:3000`. Asegúrate de levantar siempre el servidor de desarrollo o de pruebas locales en el puerto `3000` (si otro proceso ocupa el puerto y Next.js salta al `3001` o `3017`, las peticiones desde el navegador hacia `/functions/v1/*` serán bloqueadas por CORS).

---

## 2.3 Variables de Entorno

El proyecto separa estrictamente las variables públicas (que llevan el prefijo `NEXT_PUBLIC_` y se incrustan en el bundle del navegador) de las variables exclusivas de servidor/desarrollo (que jamás llegan al cliente ni entran en el build de producción).

### Plantilla Base (`.env.example`)

```ini
# Copia este archivo a .env.local y completa los valores del proyecto Supabase.
# Solo valores públicos: la URL del proyecto y la anon key. Nunca la
# service_role_key ni contraseñas: todo NEXT_PUBLIC_ termina en el navegador.
NEXT_PUBLIC_SUPABASE_URL=https://tu-proyecto-ejemplo.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.ejemplo_anon_key_publica

# SOLO DESARROLLO: cuentas de prueba para la barra de cambio de cuenta
# (components/layout/SelectorRolDemo.tsx). Sin NEXT_PUBLIC_: nunca llegan al
# navegador, y en la compilación de producción el código que las lee no existe.
# Las de counter y supervisor las crea el administrador del backend.
DEV_CUENTA_PASAJERO_CORREO=pasajero.demo@ejemplo.pe
DEV_CUENTA_PASAJERO_CLAVE=ClaveSeguraEjemplo123
DEV_CUENTA_COUNTER_CORREO=counter.demo@ejemplo.pe
DEV_CUENTA_COUNTER_CLAVE=ClaveSeguraEjemplo123
DEV_CUENTA_SUPERVISOR_CORREO=supervisor.demo@ejemplo.pe
DEV_CUENTA_SUPERVISOR_CLAVE=ClaveSeguraEjemplo123
DEV_CUENTA_EMBARQUE_CORREO=embarque.demo@ejemplo.pe
DEV_CUENTA_EMBARQUE_CLAVE=ClaveSeguraEjemplo123
```

### Diccionario Completo de Variables de Entorno

| Variable de Entorno | Ámbito | Obligatoria | Propósito y Dónde se Consume | Origen del Valor (Ejemplo Seguro) |
| :--- | :--- | :--- | :--- | :--- |
| `NEXT_PUBLIC_SUPABASE_URL` | Cliente y Servidor | **Sí** | URL base del proyecto Supabase. Usada por `proxy.ts` (para armar `connect-src` e `img-src` de la CSP), `lib/supabase/servidor.ts`, `lib/supabase/navegador.ts` y `lib/api/cliente.ts` (`${url}/functions/v1/${servicio}`). | Panel de Supabase → *Project Settings* → *API* (`https://xyzcompany.supabase.co`). |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Cliente y Servidor | **Sí** | Clave pública anónima (`anon` / `public`) de Supabase. Se envía en la cabecera `apikey` de cada llamada a Edge Functions (`lib/api/cliente.ts`) y al inicializar el cliente Auth SSR. **Nunca colocar aquí la `service_role_key`.** | Panel de Supabase → *Project Settings* → *API* → *Project API keys (`anon` `public`)*. |
| `DEV_CUENTA_PASAJERO_CORREO` | Solo Servidor (`development`) | Solo en Dev | Correo de la cuenta de prueba con rol `pasajero` para el selector rápido `SelectorRolDemo` (`lib/auth/desarrollo.ts`). | Cuenta registrada en el entorno de desarrollo (`pasajero.qa@ecosemh.pe`). |
| `DEV_CUENTA_PASAJERO_CLAVE` | Solo Servidor (`development`) | Solo en Dev | Contraseña de la cuenta de prueba de `pasajero`. | Contraseña de prueba definida en Supabase Auth Dev. |
| `DEV_CUENTA_COUNTER_CORREO` | Solo Servidor (`development`) | Solo en Dev | Correo de la cuenta de prueba con rol `counter` y agencia asignada (`app_terminal_id`). | Creada por el admin del backend con `asignar_rol_operativo`. |
| `DEV_CUENTA_COUNTER_CLAVE` | Solo Servidor (`development`) | Solo en Dev | Contraseña de la cuenta de prueba de `counter`. | Contraseña de prueba definida en Supabase Auth Dev. |
| `DEV_CUENTA_SUPERVISOR_CORREO` | Solo Servidor (`development`) | Solo en Dev | Correo de la cuenta de prueba con rol `supervisor` (`app_rol = "supervisor"`). | Creada con `ventas.crear_primer_supervisor` en el backend de desarrollo. |
| `DEV_CUENTA_SUPERVISOR_CLAVE` | Solo Servidor (`development`) | Solo en Dev | Contraseña de la cuenta de prueba de `supervisor`. | Contraseña de prueba definida en Supabase Auth Dev. |
| `DEV_CUENTA_EMBARQUE_CORREO` | Solo Servidor (`development`) | Solo en Dev | Correo de la cuenta de prueba con rol `embarque` (`app_rol = "embarque"`). | Creada por el admin del backend para pruebas de `/embarque`. |
| `DEV_CUENTA_EMBARQUE_CLAVE` | Solo Servidor (`development`) | Solo en Dev | Contraseña de la cuenta de prueba de `embarque`. | Contraseña de prueba definida en Supabase Auth Dev. |
| `ECOSEM_SUPABASE_URL` | Script CLI (`scripts/`) | Solo en Script QA | URL del proyecto Supabase objetivo al correr `scripts/verificar-embarque-despliegue.mjs`. | Variable temporal de sesión en terminal (`https://preview-xyz.supabase.co`). |
| `ECOSEM_EMBARQUE_TOKEN` | Script CLI (`scripts/`) | Solo en Script QA | Token JWT `Bearer` de un supervisor activo para verificar la ventana y paquete de embarque tras un despliegue. | Obtenido al autenticar al supervisor en preview; se borra de la sesión tras correr el script. |
| `ECOSEM_EMBARQUE_VIAJE_ID` | Script CLI (`scripts/`) | Solo en Script QA | UUID de un viaje autorizado en preview para validar emisión de paquete y paginación de rechazos. | UUID de un viaje de prueba (`00000000-0000-4000-8000-000000000000`). |

> [!CAUTION]
> **Seguridad de Credenciales:**  
> 1. El archivo `.env.local` está ignorado en `.gitignore` (línea `26: .env*`, con excepción `!.env.example`). Jamás subas `.env.local` al repositorio.  
> 2. Nunca agregues el prefijo `NEXT_PUBLIC_` a las variables `DEV_CUENTA_*`. Además, en las compilaciones de producción (`npm run build`), `next.config.ts` redirige `@/components/layout/SelectorRolDemo` hacia `@/components/layout/SelectorRolDemo.produccion`, garantizando que ni el componente ni el Server Action `entrarComoCuentaDePrueba` existan en el código compilado (**D-049**).

---

## 2.4 Comandos Disponibles

### Scripts de `package.json`

| Comando | Script Subyacente | Qué Hace | Cuándo Ejecutarlo |
| :--- | :--- | :--- | :--- |
| `npm run dev` | `next dev` | Levanta el servidor de desarrollo de Next.js 16 con Turbopack en `http://localhost:3000`, recarga en caliente (HMR) y habilita la barra inferior `SelectorRolDemo`. | Durante el desarrollo diario de componentes, páginas e integraciones. |
| `npm run build` | `next build` | Ejecuta la compilación de producción con Turbopack, valida tipos de rutas (`next typegen`), aplica el alias de exclusión de `SelectorRolDemo` y genera el directorio `.next/`. | **Obligatorio antes de cada commit** y en el pipeline de integración continua. |
| `npm run start` | `next start` | Inicia el servidor Node.js de producción sirviendo el resultado compilado en `.next/`. | Para verificar localmente el comportamiento real de producción (cabeceras CSP, HSTS, ausencia de herramientas dev-only). |
| `npm run lint` | `eslint` | Ejecuta ESLint 9 sobre todo el proyecto utilizando las reglas de `eslint.config.mjs`. | **Obligatorio antes de cada commit** para asegurar cero errores y cero `any` implícitos o explícitos. |

### Comandos Adicionales de Verificación y Calidad

Además de los scripts de `package.json`, el flujo de ingeniería del repositorio exige los siguientes comandos estándar:

| Comando | Propósito Técnico | Cuándo Ejecutarlo |
| :--- | :--- | :--- |
| `npx tsc --noEmit` | Ejecuta el compilador de TypeScript en modo de verificación pura sin emitir archivos JS (`tsconfig.json`). | **Obligatorio antes de cada commit**, o inmediatamente después de actualizar `lib/types/contratos-*.ts`. |
| `npx tsc --noEmit && npx eslint . && npm run build` | **Compuerta de Calidad Pre-Commit**: ejecuta en cadena la verificación de tipos, el linter y el build de producción. | **Antes de cualquier `git commit`** (`README.md`, `CONTRIBUTING.md`, `docs/PLAN-DE-PRUEBAS.md`). |
| `node --test tests/embarque.test.mjs tests/validacion.test.mjs` | Ejecuta la suite de pruebas unitarias nativas de Node.js para la lógica de ventana/criptografía de embarque (`lib/embarque/*`) y validadores de formularios (`lib/validacion.ts`). | Al modificar reglas de validación de entradas o lógica de decisión de escaneo QR en `/embarque`. |
| `node scripts/verificar-embarque-despliegue.mjs` | Consulta mediante `GET` la configuración de ventana de embarque, el paquete firmado ECDSA P-256 y la paginación de rechazos contra un ambiente desplegado. | Inmediatamente después de desplegar la migración y la Edge Function `ventas` en el entorno de `preview`. |
| `git diff --check` | Detecta errores de espacios en blanco al final de línea, conflictos de merge residuales o problemas de formato en el árbol de trabajo. | Antes de empaquetar cambios en un commit. |
