# 6. Testing y Calidad QA

## 6.1 Estrategia de Pruebas

La arquitectura de calidad de **Ecosem H** combina tres niveles complementarios de verificación para garantizar que las reglas críticas del negocio (cero sobreventa, precio congelado, validación criptográfica offline de embarque, enmascaramiento de DNI y accesibilidad WCAG 2.1 AA) nunca sufran regresiones:

```mermaid
flowchart TB
    subgraph Piramide["Estrategia de Verificación y QA en Ecosem H"]
        STATIC["1. Análisis Estático y Build de Producción — npx tsc --noEmit && npx eslint . && npm run build"]
        UNIT["2. Pruebas Unitarias e Isomórficas Nativas (node:test) — tests/embarque.test.mjs · tests/validacion.test.mjs"]
        POST["3. Verificación Automatizada de Contratos Desplegados — scripts/verificar-embarque-despliegue.mjs"]
        E2E["4. Recorrido E2E Multi-Rol y Auditoría Accesibilidad (Playwright + axe-core) — 3 Viewports · 4 Roles · Modo Offline Real"]
    end

    STATIC --> UNIT --> POST --> E2E
```

### 1. Pruebas Unitarias Nativas con `node:test` (`tests/*.test.mjs`)

El proyecto utiliza el runner nativo **`node:test`** y **`node:assert/strict`** de Node.js (sin sobrecargar `node_modules` con Jest) para probar directamente los módulos TypeScript isomórficos de `lib/`:

| Archivo de Prueba | Módulos Bajo Prueba | Casos Verificados |
| :--- | :--- | :--- |
| `tests/embarque.test.mjs` | `lib/embarque/decidir.ts`, `lib/embarque/qr.ts`, `lib/embarque/regla.ts` | • Generación y verificación real de firmas **ECDSA P-256 con SHA-256** vía `crypto.subtle`.<br/>• Precisión de milisegundo en límites inclusivos de apertura y cierre de ventana de embarque (`embarque_no_abierto`, `embarcar`, `embarque_cerrado`).<br/>• Rechazo de paquetes antiguos o incompletos (`paquete_incompleto`, `embarque_sin_configurar`), relojes atrasados (`incidencia_reloj`) y paquetes vencidos (`paquete_vencido`).<br/>• Prioridad de validación: firma inválida (`firma_invalida`), viaje distinto (`otro_viaje`), viaje cancelado (`viaje_cancelado`), boleto anulado (`boleto_anulado`) y boleto ya embarcado (`ya-embarcado`).<br/>• Validación de regla de ventana (`validarReglaEmbarque`: cero válido, rechazo de negativos, decimales y fuente vacía). |
| `tests/validacion.test.mjs` | `lib/validacion.ts` | • Validación Unicode de nombres (`validarNombre`): acepta alfabetos internacionales, tildes, diéresis, marcas combinantes y separadores válidos (`José Ñahui`, `O'Connor`, `Anne-Marie`), y rechaza números, símbolos, emojis o separadores sueltos.<br/>• Validación de correo electrónico (`validarCorreo`): patrón estricto, límite de 254 caracteres y soporte para modo obligatorio u opcional.<br/>• Validación de contraseña (`validarContrasena`): mínimo 8 caracteres y máximo 72 caracteres, conservando espacios significativos. |

#### Ejecución de las Pruebas Unitarias

```bash
node --test tests/embarque.test.mjs tests/validacion.test.mjs
```

#### Cómo Estructurar Nuevos Archivos `.test.mjs`

Los archivos de prueba se ubican en la carpeta `/tests` con extensión `.test.mjs`. Cuando el módulo TypeScript bajo prueba importa otros archivos locales sin extensión, se utiliza `registerHooks` de `node:module` como en `tests/embarque.test.mjs`:

```javascript
// Estructura estándar en tests/embarque.test.mjs
import test from "node:test";
import assert from "node:assert/strict";
import { registerHooks } from "node:module";

registerHooks({
  resolve(specifier, context, next) {
    if (specifier === "./qr" && context.parentURL?.endsWith("/lib/embarque/decidir.ts")) {
      return next(new URL("./qr.ts", context.parentURL).href, context);
    }
    return next(specifier, context);
  },
});

const { decidirEscaneo } = await import("../lib/embarque/decidir.ts");
```

### 2. Script de Verificación Post-Despliegue (`scripts/verificar-embarque-despliegue.mjs`)

Para validar la integración con el entorno de `preview` en Supabase sin modificar datos operativos, el repositorio incluye `scripts/verificar-embarque-despliegue.mjs`. Este script consulta únicamente endpoints `GET` con el token de un supervisor activo y comprueba con `node:assert/strict`:
- Que `/v1/configuracion/embarque` devuelva una regla válida (`opensBeforeMinutes`, `closesAfterMinutes`, `source`, `version`).
- Que `/v1/embarque/viajes/:id/paquete` emita un paquete con `boardingOpensAt` y `boardingClosesAt` exactamente coherentes con `departsAt` y la regla vigente, y que sus claves JWK sean `EC` `P-256` públicas (`!("d" in clave.publicKey)`).
- Que la paginación de incidencias (`/v1/embarque/viajes/:id/rechazados?offset=...`) recorra todos los lotes sin repetir offsets y sin exponer el string crudo del `qr`.

### 3. Pruebas Funcionales E2E y Auditoría de Accesibilidad (Playwright + `@axe-core/playwright`)

De acuerdo con `docs/PLAN-DE-PRUEBAS.md` y `docs/QA-HALLAZGOS.md`, las pruebas de interfaz y flujos de extremo a extremo se ejecutan con **Playwright** sobre un navegador Chromium real (los artefactos temporales se guardan en `/.qa-tmp/`, directorio excluido en `.gitignore`):
- **Matriz de Viewports Obligatoria**:
  1. **`360 × 640`** (Mínimo objetivo: smartphone Android de gama media).
  2. **`768 × 1024`** (Tablet vertical).
  3. **`1440 × 900`** (Escritorio estándar).
- **Matriz de los 4 Roles**: Visitante sin sesión, `pasajero`, `counter` y `supervisor`.
- **Auditoría Automática WCAG 2.1 A/AA**: Ejecución de `@axe-core/playwright` validando `color-contrast`, `scrollable-region-focusable`, roles ARIA y etiquetas de formulario.

---

## 6.2 Cobertura y Criterios de Calidad Pre-Producción

### Compuerta Obligatoria Antes de Cada Commit

Ningún cambio puede ser commiteado si falla cualquiera de los siguientes cuatro comandos (`docs/VERIFICACION-VENTANA-EMBARQUE.md` y `docs/PLAN-DE-PRUEBAS.md`):

```bash
node --test tests/embarque.test.mjs tests/validacion.test.mjs
npx tsc --noEmit
npx eslint .
npm run build
```

### Estándares de Calidad de Código y Tipado
1. **Cero `any` en TypeScript**: Prohibido introducir tipos `any` explícitos o implícitos.
2. **Integridad SHA-256 de Contratos Generados**: Al actualizar `lib/types/contratos-frontend.ts` o `lib/types/contratos-panel.ts`, su hash SHA-256 debe coincidir bit a bit con el archivo generado por `deno task contratos:frontend` en el repositorio del backend.
3. **Cero Violaciones de CSP en Consola**: Durante el recorrido en navegador contra `npm run build && npm run start`, la escucha de eventos `securitypolicyviolation` y `console.error` debe arrojar **0 errores**.
4. **Exclusión Verificada del Selector Dev-Only (D-049)**: El build de producción (`.next/`) no debe contener referencias a `SelectorRolDemo`, `entrarComoCuentaDePrueba` ni a las variables `DEV_CUENTA_*`.

### Checklist de Pruebas Funcionales Críticas Antes de Pasar a Producción

| Flujo / Módulo Crítico | Prueba Funcional Exigida | Criterio de Aceptación |
| :--- | :--- | :--- |
| **Desbordamiento Responsive** | Medir `document.documentElement.scrollWidth === document.documentElement.clientWidth` en las ~37 rutas a `360×640`, `768×1024` y `1440×900`. | Cero overflow horizontal a nivel de documento; tablas anchas envueltas en `<ScrollRegion>` desplazables con `Tab` + `ArrowRight`. |
| **Precio Congelado y Honestidad de Tarifa** | Cambiar una tarifa en `/panel/precios` mientras existe una reserva activa en `/pasajes/comprar/datos` o `/pago` y recargar la página. | La reserva existente conserva su `totalAmount` congelado original. Si al momento de crear una nueva reserva el precio difiere del mostrado en resultados, se abre un modal informativo con ambos importes antes de avanzar. |
| **Recuperación de Compra tras Recarga** | Recargar el navegador (`F5`) en Selección de Asientos, Datos, Pago y Confirmación. | `PurchaseProvider` reconstruye la reserva desde `GET /v1/reservas/:id` usando el token de sesión o la cuenta propietaria sin perder los asientos separados ni pedir de nuevo pasajeros ya guardados. |
| **Privacidad y Enmascaramiento (Ley 29733)** | Inspeccionar `localStorage`, URL, consola y tablas en `/mi-perfil`, `/pasajes/comprar/confirmacion`, `/panel/viajes/[id]` y `/panel/encomiendas`. | `JSON.stringify(localStorage)` es siempre `"{}"`. El DNI aparece enmascarado (`******13`) en todas las pantallas y solo se imprime completo en el PDF individual del boleto y en el PDF del manifiesto SUTRAN. |
| **Embarque 100% Offline y Ventana Operativa** | En `/embarque/[viajeId]`, descargar el paquete del viaje, activar `context.setOffline(true)` y escanear boletos válidos, duplicados, anulados, de otro viaje y fuera de ventana. | Valida localmente sin llamadas de red usando IndexedDB y WebCrypto ECDSA P-256. Al reconectar (`context.setOffline(false)`), sincroniza automáticamente el lote manteniendo el mismo `scanId` y `packageId`. |
| **Aislamiento de Sesiones en Embarque** | Cerrar sesión en `/embarque` e ingresar con un segundo operador en el mismo dispositivo. | El segundo operador abre su propia base `ecosem-embarque:usuario:{userId}` sin ver ni sincronizar los pendientes del primero; al volver la primera cuenta, sus pendientes siguen intactos. |
| **Preparación de Viaje y Manifiesto SUTRAN** | En `/panel/viajes/[id]`, comprobar un viaje futuro programado vs. un viaje cuya hora de salida ya pasó. | En viajes pasados o no programados se ocultan los controles de cambio de bus/conductores y se muestra *"Este viaje ya no admite cambios"*. En viajes futuros con conductores completos, genera el PDF A4 horizontal paginado. |
