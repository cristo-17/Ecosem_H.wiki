# 3. Estándares y Convenciones

## 3.1 Reglas de Nombrado y Convenciones de Código

El repositorio aplica convenciones de nombrado estrictas que reflejan la separación entre los primitivos del Sistema de Diseño, la lógica de negocio del transporte interprovincial peruano y los contratos generados por el backend:

| Elemento | Convención | Ejemplos Reales del Repositorio | Regla Aplicada |
| :--- | :--- | :--- | :--- |
| **Rutas y Carpetas en `app/`** | `kebab-case` (español) y `[param]` para rutas dinámicas | `app/libro-de-reclamaciones/`, `app/recuperar-clave/nueva/`, `app/panel/viajes/[id]/`, `app/panel/flota/[placa]/`, `app/embarque/[viajeId]/` | Las URLs visibles para el usuario están 100% en español peruano y centralizadas en `lib/routes.ts` (`RUTAS`). |
| **Vistas Interactivas de Ruta** | `PascalCase` con sufijo `View.tsx` | `app/panel/venta/VentaView.tsx`, `app/pasajes/resultados/ResultadosView.tsx`, `app/embarque/[viajeId]/EscaneoView.tsx`, `app/panel/alertas/AlertasView.tsx` | Todo `page.tsx` es un Server Component delgado que delega la interfaz cliente en un archivo `*View.tsx` colocalizado. |
| **Componentes Base (`components/ui/`)** | `PascalCase.tsx` | `Button.tsx`, `DatePicker.tsx`, `PillTabs.tsx`, `ScrollRegion.tsx`, `EncomiendaTimeline.tsx`, `UrgenciaPill.tsx` | Un componente principal por archivo (con excepción de `icons.tsx`, que agrupa los íconos SVG puros del sistema). |
| **Custom Hooks** | `camelCase` con prefijo `use*` | `lib/useIsMounted.ts` (`useIsMounted`), `components/pasajes/useVigenciaReserva.ts` (`useVigenciaReserva`), `lib/embarque/useEstadoSincronizacion.ts` (`useEstadoSincronizacion`), `components/ui/Toast.tsx` (`useToast`) | Siguen las reglas estrictas del plugin `react-hooks` de ESLint 9 (prohibido llamar a `setState` síncronamente dentro de un `useEffect` o mutar `ref.current` durante el render). |
| **Funciones, Adaptadores y Variables** | `camelCase` | `pedirJson`, `conCuenta`, `reservarAsientos`, `decidirEscaneo`, `obtenerSesion`, `exigirAcceso`, `formatFechaLarga`, `maskDocumento` | Nombres descriptivos de la acción de dominio; las funciones de `lib/api/*` y `lib/embarque/*` expresan directamente la regla de negocio en español. |
| **Constantes Globales y Diccionarios** | `UPPER_SNAKE_CASE` | `RUTAS`, `TIEMPO_LIMITE_MS`, `PREFIJOS_CON_SESION`, `CABECERAS_ENDURECIMIENTO`, `LARGO_MINIMO_CONTRASENA`, `UMBRAL_DISPONIBILIDAD_BAJA`, `RETRY_MAX_ATTEMPTS` | Declaradas en el nivel superior del módulo con `as const` cuando representan catálogos o mapas inmutables. |
| **Tipos e Interfaces TypeScript** | `PascalCase` | `RolUsuario`, `OpcionesPeticion`, `ViajeDescargado`, `EscaneoLocal`, `Decision`, `ButtonProps`, `TripSummary` | Los tipos provenientes de `lib/types/contratos-frontend.ts` y `lib/types/contratos-panel.ts` se importan con `import type` y **jamás se redeclaran ni modifican a mano**. |
| **Sustitutos por Fase de Build** | `<Componente>.produccion.tsx` | `components/layout/SelectorRolDemo.produccion.tsx` | Patrón usado junto con `turbopack.resolveAlias` en `next.config.ts` para eliminar código de desarrollo en compilaciones de producción (**D-049**). |

### Regla de Idioma en la Interfaz (Copywriting)
- **Interfaz 100% en español peruano**: Ningún texto visible al usuario ni ningún atributo `aria-label` puede estar en inglés.
- **Formato horario y monetario (`lib/format.ts`)**:
  - Moneda siempre con prefijo `S/ ` y dos decimales (`formatPrecio(35)` → `"S/ 35.00"`).
  - Hora en formato de 12 horas con `"AM"` / `"PM"` en mayúsculas sin puntos (`formatHora12`, p. ej. `"9:30 PM"`), evitando el `"a. m."` por defecto de `Intl` que rompe la especificación visual.
  - Fechas largas con día de la semana y mes capitalizados (`formatFechaLarga`, p. ej. `"Lunes, 15 de Septiembre"`).

---

## 3.2 Guía de Estilos y Arquitectura CSS (Tailwind CSS v4)

El proyecto utiliza **Tailwind CSS v4** procesado a través de `@tailwindcss/postcss` (`postcss.config.mjs`). En Tailwind v4 **no existe archivo `tailwind.config.js`**: toda la configuración del tema y los tokens de diseño se declaran directamente en **`app/globals.css`** mediante la directiva `@theme`.

### Configuración del Tema y Tokens (`app/globals.css`)

Cada variable declarada dentro de `@theme` queda expuesta simultáneamente como variable CSS nativa (`var(--color-primary)`) y como clase utilitaria de Tailwind (`bg-primary`, `text-primary`, `border-primary`, `rounded-pill`, `shadow-medium`, etc.):

```css
@import "tailwindcss";

@theme {
  /* Paleta Institucional y de Superficie (Sistema de Diseño Ecosem H v2) */
  --color-primary: #c8102e;
  --color-secondary: #0b62a4;
  --color-navy: #10233f;
  --color-surface-base: #f7f8fa;
  --color-text-primary: #16202c;
  --color-text-secondary: #5a6672;
  --color-text-muted: #606c78;
  --color-text-faint: #67737f;
  --color-border-default: #dce0e6;
  --color-skeleton: #dce0e6;

  /* Pares Semánticos v2 (Fondo Pastel + Texto con Contraste WCAG AA Garantizado) */
  --color-success-fill: #e8f5ee;
  --color-success-text: #0f7a4a;
  --color-warning-fill: #fdf3e4;
  --color-warning-text: #a65a00;
  --color-error-fill: #fdecee;
  --color-error-text: #c0203a;
  --color-info-fill: #e7f1f9;
  --color-info-text: #0b62a4;

  /* Escala de Espaciado (1 unidad = 4px) */
  --spacing: 0.25rem;

  /* Radios de Borde v2 */
  --radius-sm: 6px;
  --radius-md: 12px;
  --radius-pill: 9999px;
  --radius-field: var(--radius-md);
  --radius-modal: var(--radius-md);

  /* Sombras con Tinte Navy (#10233F) en lugar de negro puro */
  --shadow-low: 0 1px 2px 0 rgb(16 35 63 / 0.12);
  --shadow-medium: 0 4px 6px -1px rgb(16 35 63 / 0.2), 0 2px 4px -2px rgb(16 35 63 / 0.16);
  --shadow-high: 0 10px 15px -3px rgb(16 35 63 / 0.28), 0 4px 6px -4px rgb(16 35 63 / 0.2);

  /* Tipografía: IBM Plex Sans cargada vía next/font/google en app/layout.tsx */
  --font-sans: var(--font-ibm-plex-sans);
}
```

### Reglas Estrictas de Estilizado

1. **Cero colores hexadecimales sueltos en componentes**: Está prohibido usar valores arbitrarios como `bg-[#c8102e]` o colores por defecto de Tailwind (`bg-red-600`, `text-slate-500`). Todo componente debe usar los tokens del `@theme`.
2. **Jerarquía de Texto Secundario Opaca con Contraste AA (Corrección H-002)**:
   - Nunca usar opacidades sobre navy (`text-navy/60` o `text-navy/40`) para texto legible, ya que no alcanzan el ratio `4.5:1` sobre blanco o `surface-base`.
   - Usar siempre los tres tokens opacos verificados:
     - `text-text-secondary` (`#5A6672` — **5.87:1** sobre blanco, **5.52:1** sobre `surface-base`): subtítulos, metadatos, captions y etiquetas secundarias.
     - `text-text-muted` (`#606C78` — **5.37:1** sobre blanco, **5.05:1** sobre `surface-base`): énfasis intermedio.
     - `text-text-faint` (`#67737F` — **4.84:1** sobre blanco, **4.56:1** sobre `surface-base`): etiquetas de pasos pendientes, números de fila de asientos y placeholders sobre fondo blanco/base.
3. **Composición de Clases sin Dependencias Externas (`lib/cn.ts`)**:
   - El proyecto prescinde deliberadamente de `clsx` y `tailwind-merge` para evitar dependencias innecesarias, utilizando el helper minimalista `cn`:
   ```ts
   // lib/cn.ts
   export function cn(...classes: Array<string | false | null | undefined>): string {
     return classes.filter(Boolean).join(" ");
   }
   ```
4. **Prohibido usar atributos `style={...}` inline (Política CSP Estricta)**:
   - Debido a que `proxy.ts` aplica una cabecera `Content-Security-Policy` estricta donde `style-src-attr` solo autoriza mediante hash SHA-256 los dos estilos inline que inyecta internamente `next/image`, **ningún componente del proyecto puede usar la prop `style={{ ... }}`**. Toda variación visual se expresa con clases de Tailwind.
5. **Protección de Dimensiones en `next/image` (Corrección H-009)**:
   - El Preflight de Tailwind v4 aplica `img { height: auto }`. Cuando se usa `<Image width={40} height={36} />` sin `fill`, siempre se deben incluir clases explícitas de ancho y alto en Tailwind (p. ej. `className="h-9 w-10"`) para evitar advertencias de consola por desajuste de relación de aspecto.

### Reglas de Diseño Responsivo (Mobile-First)

El diseño parte del viewport mínimo objetivo de **360 × 640 px** (Android de gama media utilizado por pasajeros y operadores de embarque) y escala hacia tablet (**768 × 1024 px**) y escritorio (**1440 × 900 px**):

| Breakpoint Tailwind | Ancho Mínimo | Aplicación en el Proyecto |
| :--- | :--- | :--- |
| **Base (sin prefijo)** | `0px` (Evaluado desde `360px`) | Diseño en una columna (`flex-col`), botones de ancho completo en formularios móviles, menú móvil de pantalla completa con `min-h-0 overflow-y-auto` (**D-041**), tarjeta de búsqueda visible sin scroll en `/`. |
| **`sm:`** | `640px` | Paddings horizontales ampliados (`px-4 sm:px-6` o `sm:px-8`), botones de pie de modal en fila (`flex-col sm:flex-row sm:justify-end`), alturas de carrusel intermedias (`h-[360px] sm:h-[440px]`). |
| **`md:`** | `768px` | Transición de navegación móvil a barra horizontal en `TopBar` con desplegable `PanelMenu`, grillas de 2 o 3 columnas para tarjetas y formularios, proporciones de escritorio en `FleetCarousel` (`w-[75%] md:w-[60%]`). |
| **`lg:`** | `1024px` | Layout de dos columnas con barra lateral fija (`PurchaseSummary`) junto al mapa de asientos o formularios en el flujo de compra (`/pasajes/comprar/*`). |

- **Regla de Cero Desbordamiento Horizontal**: En toda ruta y en los tres viewports de referencia (`360×640`, `768×1024`, `1440×900`) debe cumplirse estrictamente `document.documentElement.scrollWidth === document.documentElement.clientWidth`. Cuando una tabla de datos requiere scroll horizontal propio en pantallas angostas, se envuelve obligatoriamente en `<ScrollRegion label="...">` (`components/ui/ScrollRegion.tsx`).

---

## 3.3 Linters, Compilador y Control de Calidad Estático

El repositorio no utiliza Prettier como dependencia separada; la consistencia de código, reglas de React 19, accesibilidad y tipado se gobiernan mediante **TypeScript (`tsconfig.json`)** y **ESLint 9 (`eslint.config.mjs`)**.

### Configuración de TypeScript (`tsconfig.json`)

```json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "react-jsx",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": {
      "@/*": ["./*"]
    }
  }
}
```

- **`strict: true` y Prohibición de `any`**: Todo el código nuevo tiene prohibido usar `any` (`docs/PLAN-DE-PRUEBAS.md`). Las respuestas desconocidas de red se reciben como `unknown` y se refinan mediante *type guards* explícitos (como `esErrorBody(cuerpo)` en `lib/api/cliente.ts`).
- **Alias de Importación (`@/*`)**: Todas las importaciones entre módulos de `app/`, `components/` y `lib/` utilizan el alias `@/` (p. ej. `import { Button } from "@/components/ui/Button"`).
  - **Excepción importante (`lib/embarque/decidir.ts` y `lib/embarque/qr.ts`)**: Estos módulos utilizan imports relativos sin alias para poder ejecutarse directamente en Node.js (`tests/embarque.test.mjs`) y Deno sin depender del bundler de Next.js.

### Configuración de ESLint 9 (`eslint.config.mjs`)

El proyecto usa la nueva arquitectura **Flat Config** de ESLint 9 combinando `eslint-config-next/core-web-vitals` y `eslint-config-next/typescript`:

```javascript
// eslint.config.mjs
import { defineConfig, globalIgnores } from "eslint/config";
import nextVitals from "eslint-config-next/core-web-vitals";
import nextTs from "eslint-config-next/typescript";

const eslintConfig = defineConfig([
  ...nextVitals,
  ...nextTs,
  globalIgnores([
    ".next/**",
    "out/**",
    "build/**",
    "next-env.d.ts",
  ]),
]);

export default eslintConfig;
```

### Reglas Críticas Vigiladas por el Linter en este Proyecto
1. **Reglas del Compilador de Hooks de React 19 (`react-hooks/*`)**:
   - **Prohibido `setState` síncrono dentro de `useEffect` (`react-hooks/set-state-in-effect`)**: Para detectar si el componente ya se montó en el cliente (por ejemplo, antes de usar `createPortal` en `Modal` o `Toast`), nunca se usa `useEffect(() => setMounted(true), [])`. En su lugar, se emplea el hook `useIsMounted()` basado en `useSyncExternalStore` (`lib/useIsMounted.ts`).
   - **Prohibido leer o escribir `.current` de un `useRef` durante el render**: La sincronización de refs mutables (como `onCloseRef` en `Modal.tsx` o `estadoRef` en `PurchaseProvider.tsx`) se realiza siempre dentro de un `useEffect` sin array de dependencias.
2. **Core Web Vitals y Next.js (`@next/next/*`)**:
   - Uso obligatorio de `<Image>` de `next/image` y `<Link>` de `next/link` para rutas internas.
   - Todo `<Script>` síncrono con estrategia `beforeInteractive` debe declararse dentro de `<head>` en `app/layout.tsx` con el atributo `nonce={nonce}`.
3. **Aislamiento de Módulos de Servidor (`import "server-only"`)**:
   - Archivos como `lib/auth/sesion.ts` y `lib/supabase/servidor.ts` incluyen `import "server-only";` en su primera línea, provocando un error de compilación inmediato si un Client Component intenta importarlos por accidente.
