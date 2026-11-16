# 5. Sistema de Diseño y Componentes

El proyecto implementa el **Sistema de Diseño Ecosem H v2 (Rounded / IBM Plex Sans)**, documentado en la decisión **D-004** y verificable de forma interactiva en la ruta viva **`/styleguide`** (`app/styleguide/page.tsx`).

---

## 5.1 Fundamentos y Tokens de Diseño (`app/globals.css`)

| Categoría | Token CSS / Clase Tailwind | Valor Exacto | Uso Prescrito |
| :--- | :--- | :--- | :--- |
| **Color Primario** | `--color-primary` / `bg-primary`, `text-primary` | `#C8102E` | Acción principal única por pantalla, paso activo del `Stepper` y punto actual en `EncomiendaTimeline`. |
| **Color Secundario** | `--color-secondary` / `bg-secondary`, `text-secondary` | `#0B62A4` | Botones secundarios (contorno), anillo de foco (`focus-visible:outline-secondary`), asiento seleccionado y pasos completados. |
| **Color Institucional** | `--color-navy` / `bg-navy`, `text-navy` | `#10233F` | Encabezados, TopBar/Footer, cabecera de `/panel`, placa `Completado` y tinte de sombras. |
| **Superficie Base** | `--color-surface-base` / `bg-surface-base` | `#F7F8FA` | Fondo general del `<body>` y lienzo de pantallas operativas. |
| **Jerarquía de Texto** | `text-text-primary` / `text-text-secondary` / `text-text-muted` / `text-text-faint` | `#16202C` / `#5A6672` / `#606C78` / `#67737F` | Todos los niveles garantizan contraste **WCAG 2.1 AA (`>= 4.5:1`)** sobre blanco y sobre `surface-base` (**H-002**). |
| **Estados Semánticos** | `bg-success-fill` + `text-success-text`<br/>`bg-warning-fill` + `text-warning-text`<br/>`bg-error-fill` + `text-error-text`<br/>`bg-info-fill` + `text-info-text` | `#E8F5EE` / `#0F7A4A`<br/>`#FDF3E4` / `#A65A00`<br/>`#FDECEE` / `#C0203A`<br/>`#E7F1F9` / `#0B62A4` | Pares de fondo pastel y texto de la misma familia cromática para `Badge`, `UrgenciaPill`, `Toast` y avisos de formulario. |
| **Radios de Borde** | `rounded-sm` / `rounded-md` (`rounded-field`, `rounded-modal`) / `rounded-pill` | `6px` / `12px` / `9999px` | `6px` para elementos internos/skeletons de texto; `12px` para inputs, tarjetas y modales; `9999px` (pill) para todos los botones. |
| **Elevación (Sombras)** | `shadow-low` / `shadow-medium` / `shadow-high` | Sombra con base `rgb(16 35 63 / ...)` | `low` para tarjetas en reposo, `medium` para desplegables (`Select`, `DatePicker`, `Toast`) y `high` para `Modal` y `TripCard` seleccionada. |

---

## 5.2 Catálogo de Componentes Base (`components/ui/*`)

Todos los primitivos de interfaz residen en `components/ui/` y están diseñados sin librerías externas de terceros (sin Radix ni Headless UI), garantizando control total sobre el DOM y la accesibilidad:

| Componente | Archivo | Props Clave | Descripción y Reglas de Comportamiento |
| :--- | :--- | :--- | :--- |
| **`Button`** | `components/ui/Button.tsx` | `variant?: "principal" \| "secundario" \| "terciario" \| "destructivo"`, `isLoading?: boolean`, `disabled?: boolean` | Altura fija de `48px` (`h-12`), radio `rounded-pill`, ancho táctil mínimo `min-w-11` (`44px`). Cuando `isLoading={true}`, bloquea clics, aplica `aria-busy="true"` y muestra el spinner junto al texto obligatorio **`"Procesando..."`**. |
| **`Input`** | `components/ui/Input.tsx` | `label: string`, `helperText?: string`, `errorText?: string`, `locked?: boolean` | Campo de texto de `48px` de alto con `<label>` siempre visible arriba. Cuando `locked={true}`, aplica `readOnly` (nunca `disabled`, **D-006**), fondo `bg-navy/5` e ícono `<LockIcon />`. |
| **`Textarea`** | `components/ui/Textarea.tsx` | `label: string`, `helperText?: string`, `errorText?: string`, `rows?: number` | Campo multilínea con la misma semántica de etiqueta, ayuda y error que `Input` (usado en Libro de Reclamaciones y notas de atención de alertas). |
| **`Select`** | `components/ui/Select.tsx` | `label: string`, `options: SelectOption[]`, `value: string \| null`, `onChange: (val: string) => void`, `locked?: boolean`, `icon?: ReactNode` | Combobox accesible (`role="combobox"`, `aria-expanded`, `aria-controls`, `aria-activedescendant`) con navegación completa por teclado (`ArrowUp`, `ArrowDown`, `Enter`, `Space`, `Escape`). |
| **`DatePicker`** | `components/ui/DatePicker.tsx` | `label: string`, `value: Date \| null`, `onChange: (date: Date) => void`, `minDate?: Date`, `maxDate?: Date`, `locked?: boolean` | Selector de fecha con grilla mensual alineada a días de la semana (`Do` a `Sá`), formato de disparo `DD/MM/YYYY`, navegación por flechas (`±1` día, `±7` días) y distinción visual entre hoy (anillo) y fecha elegida (relleno). |
| **`Checkbox`** | `components/ui/Checkbox.tsx` | `label: ReactNode`, `errorText?: string` | Casilla con área táctil mínima de `44px` (`min-h-11`), asociación `aria-labelledby` y mensaje de error vinculado por `aria-describedby`. |
| **`Card`** | `components/ui/Card.tsx` | `elevation?: "low" \| "medium" \| "high"`, `className?: string` | Contenedor blanco con radio `12px` (`rounded-md`), padding base de `16px` (`p-4`) y tres niveles de sombra navy. |
| **`Modal`** | `components/ui/Modal.tsx` | `open: boolean`, `onClose: () => void`, `title: string`, `footer?: ReactNode`, `preventDismiss?: boolean`, `returnFocusRef?: RefObject<HTMLElement \| null>` | Diálogo renderizado por portal (`createPortal`) con trampa de foco (`Tab` / `Shift+Tab`), cierre con `Escape` y clic fuera (bloqueables con `preventDismiss`), y restauración inteligente del foco al disparador o a `returnFocusRef` si el disparador fue eliminado del DOM (**H-004**). |
| **`ToastProvider` / `useToast`** | `components/ui/Toast.tsx` | `type: "success" \| "warning" \| "error" \| "info"`, `title: string`, `description: string`, `duration?: number \| null` | Cola de hasta 4 notificaciones simultáneas (`maxVisible = 4`). Pausa el temporizador en `hover` y `focus`. **Regla crítica**: `type="error"` fuerza `duration = null` incondicionalmente (nunca se autocierra). |
| **`Badge`** | `components/ui/Badge.tsx` | `status: "confirmado" \| "pendiente" \| "cancelado" \| "en-ruta" \| "completado"` | Placa semántica para estados de viajes, reservas y encomiendas. |
| **`UrgenciaPill`** | `components/ui/UrgenciaPill.tsx` | `urgencia: "info" \| "warning" \| "error" \| "vencido"` | Placa exclusiva para alertas de flota y documentos (`Por vencer`, `Atención`, `Urgente`, `Vencido`, **D-032**). |
| **`Skeleton` / `SkeletonShape`** | `components/ui/Skeleton.tsx` | `variant: "card" \| "text" \| "button"`, `lines?: number` | `Skeleton` envuelve una pieza suelta con `role="status" aria-label="Cargando"`. En listas, se usa `SkeletonShape` (`aria-hidden="true"`) colocando un único `role="status"` en el contenedor padre. |
| **`Stepper`** | `components/ui/Stepper.tsx` | `currentStep: 1 \| 2 \| 3 \| 4` | Indicador de progreso de los 4 pasos fijos del flujo de compra (`Búsqueda`, `Selección`, `Datos`, `Pago`) con `aria-current="step"`. |
| **`PillTabs`** | `components/ui/PillTabs.tsx` | `tabs: PillTabItem<Value>[]`, `value: Value`, `onChange`, `baseId: string`, `"aria-label": string` | Pestañas tipo píldora con roles ARIA (`tablist`, `tab`, `tabpanel`) e IDs sincronizados mediante el helper `pillTabPanelProps(baseId, value)`. |
| **`AccordionItem`** | `components/ui/Accordion.tsx` | `pregunta: string`, `defaultOpen?: boolean`, `children: ReactNode` | Acordeón accesible basado en `<button aria-expanded aria-controls>` dentro de `<h3>` (usado en `/ayuda`, **D-037**). |
| **`ScrollRegion`** | `components/ui/ScrollRegion.tsx` | `label: string`, `children: ReactNode` | Contenedor con `overflow-x-auto`, `role="region"`, `tabIndex={0}` e instrucciones para lectores de pantalla que permite desplazar tablas anchas con las flechas del teclado (**H-003**). |
| **`EmptyState`** | `components/ui/EmptyState.tsx` | `icon: ReactNode`, `title: string`, `description: string`, `actionLabel: string`, `onAction: () => void`, `footer?: ReactNode` | Estado vacío o de error recuperable con acción secundaria explícita y pie opcional (p. ej. enlace de contacto o inicio de sesión). |
| **`TripCard`** | `components/ui/TripCard.tsx` | `marca`, `terminalOrigen`, `destino`, `horaSalida`, `horaLlegada`, `duracionMinutos`, `asientosDisponibles`, `tipoAsiento`, `precio`, `selected?`, `onSeleccionar?`, `onContinuar?` | Tarjeta de resultado de viaje. Destaca disponibilidad baja (`<= 4` asientos) en ámbar (`"Sólo X asientos"`), eleva la sombra a `high` y despliega el botón `"Elegir asientos"` al seleccionarse. |
| **`EncomiendaTimeline`** | `components/ui/EncomiendaTimeline.tsx` | `estado: ParcelStatus`, `eventos: ParcelTrackingResponse["events"]` | Línea de tiempo ordenada (`<ol>`) de los **5 estados reales** de una encomienda (`registrada` → `alistando` → `en_camino` → `en_destino` → `entregada`, más corte por `cancelada`, **D-053**). |

---

## 5.3 Ejemplos de Uso Real en Código

### Ejemplo 1: `Button`, `Input` (con `locked`) y `Modal` (con `returnFocusRef`)

```tsx
import { useRef, useState } from "react";
import { Button } from "@/components/ui/Button";
import { Input } from "@/components/ui/Input";
import { Modal } from "@/components/ui/Modal";

export function EjemploAtencionAlerta() {
  const [abierto, setAbierto] = useState(false);
  const [guardando, setGuardando] = useState(false);
  const [responsable, setResponsable] = useState("");
  const [error, setError] = useState<string | undefined>();
  // Si el botón que abrió el modal desaparece al confirmar, el foco vuelve al H1 estable:
  const tituloRef = useRef<HTMLHeadingElement>(null);

  return (
    <section>
      <h1 ref={tituloRef} tabIndex={-1} className="text-xl font-bold text-navy focus:outline-none">
        Bandeja de Alertas
      </h1>

      <Button variant="secundario" onClick={() => setAbierto(true)}>
        Marcar como atendida
      </Button>

      <Modal
        open={abierto}
        onClose={() => setAbierto(false)}
        title="Registrar atención de alerta"
        preventDismiss={guardando}
        returnFocusRef={tituloRef}
        footer={
          <>
            <Button variant="terciario" onClick={() => setAbierto(false)} disabled={guardando}>
              Cancelar
            </Button>
            <Button
              variant="principal"
              isLoading={guardando}
              onClick={async () => {
                if (!responsable.trim()) {
                  setError("Este campo es obligatorio");
                  return;
                }
                setGuardando(true);
                // ... llamada a POST /v1/alertas/:id/atencion ...
                setGuardando(false);
                setAbierto(false);
              }}
            >
              Guardar atención
            </Button>
          </>
        }
      >
        <div className="flex flex-col gap-4">
          <Input label="Unidad afectada" value="W3T-951" locked />
          <Input
            label="Responsable de la atención"
            value={responsable}
            onChange={(e) => {
              setResponsable(e.target.value);
              setError(undefined);
            }}
            errorText={error}
            helperText="Nombre completo de quien verificó el documento o mantenimiento."
          />
        </div>
      </Modal>
    </section>
  );
}
```

### Ejemplo 2:Componentes de Dominio (`SeatMap`, `FleetCarousel` y `ScrollRegion`)

- **`SeatMap` (`components/pasajes/SeatMap.tsx`)**: Renderiza dinámicamente buses de 1 o 2 pisos a partir de `planoDesdeApi(seats)` (`lib/asientos.ts`). Usa botones de `44 × 44 px` (`size-11`) con `aria-pressed={seleccionado}` y `aria-label="Asiento 3A, libre"`, diferenciando los 4 estados (`libre`, `ocupado`, `seleccionado`, `reservado`) tanto por color como por cursor e interactividad.
- **`FleetCarousel` (`components/nosotros/FleetCarousel.tsx`)**: Carrusel tipo *Cover Flow* con cálculo de distancia circular (`offsetCircular`), región `aria-live="polite"` para lectores de pantalla, pausa automática en `hover`/`focus`, y respeto absoluto por la preferencia del sistema operativo `prefers-reduced-motion: reduce`.
- **`ScrollRegion` (`components/ui/ScrollRegion.tsx`)**: Envuelve tablas operativas anchas (tarifas de rutas, movimientos de caja, manifiesto de pasajeros) para que puedan recorrerse horizontalmente solo con teclado (`Tab` + flechas izquierda/derecha).

---

## 5.4 Accesibilidad (`a11y` — Estándar WCAG 2.1 Nivel AA)

La accesibilidad es un requisito de aceptación auditado con `@axe-core/playwright` en cada entrega (`docs/PLAN-DE-PRUEBAS.md` y `docs/QA-HALLAZGOS.md`):

```mermaid
flowchart TD
    A11Y["Estándares WCAG 2.1 AA en Ecosem H"]
    A11Y --> SEM["HTML5 Semántico y ARIA"]
    A11Y --> KEY["Navegación por Teclado y Foco"]
    A11Y --> VIS["Contraste y Área Táctil"]
    A11Y --> COMP["Comportamiento Adaptativo"]

    SEM --> S1["Inputs con label htmlFor, aria-invalid y errores con role='alert'"]
    SEM --> S2["Skeletons de lista con un único role='status' en el contenedor"]
    SEM --> S3["Campos predefinidos con readOnly (locked), nunca disabled (D-006)"]

    KEY --> K1["Anillo focus-visible:outline-2 outline-secondary en todo control"]
    KEY --> K2["Focus trap en Modal + retorno de foco garantizado con returnFocusRef"]
    KEY --> K3["ScrollRegion con tabIndex=0 y role='region' para tablas anchas"]

    VIS --> V1["Contraste >= 4.5:1 verificado en tokens text-secondary/muted/faint"]
    VIS --> V2["Área táctil mínima de 44x44px (size-11 / min-h-11 / h-12)"]

    COMP --> C1["Toasts de error (type='error') nunca se autocierran"]
    COMP --> C2["FleetCarousel detiene auto-avance con prefers-reduced-motion"]
```

1. **Contraste de Color Verificado Numéricamente**: Todos los pares texto/fondo cumplen el mínimo de **4.5:1** para texto normal (incluidos `text-text-secondary` con `5.87:1`, `text-text-muted` con `5.37:1` y `text-text-faint` con `4.84:1` sobre blanco).
2. **Objetivo Táctil Mínimo (`44 × 44 px`)**: Todo elemento interactivo (botones de asiento en `SeatMap`, días del `DatePicker`, puntos de paginación en `FleetCarousel`, botón de cierre de `Toast`, enlaces de `PanelLayout` y casillas `Checkbox`) tiene al menos `44 × 44 px` (`size-11` o `min-h-11`).
3. **Gestión del Foco y Teclado**:
   - Todo control interactivo muestra un contorno claro al navegar con `Tab`: `focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-secondary`.
   - `Modal` atrapa el ciclo de `Tab` / `Shift+Tab` dentro del diálogo y al cerrarse devuelve el foco al elemento disparador original (o a `returnFocusRef` cuando la acción eliminó el disparador del DOM).
   - `Select` y `DatePicker` implementan navegación completa con flechas direccionales y cierre con `Escape` devolviendo el foco al botón disparador.
4. **Anuncios No Intrusivos para Lectores de Pantalla**:
   - Los errores de `Input` y `Select` se anuncian inmediatamente mediante `role="alert" aria-atomic="true"` vinculados con `aria-describedby`.
   - En listas de carga (`ResultadosView`, `MisViajesTab`, `EscaneoView`), `role="status"` se coloca una sola vez en el contenedor padre y cada ítem usa `<SkeletonShape>` con `aria-hidden="true"` para evitar anunciar `"Cargando"` repetidamente.
