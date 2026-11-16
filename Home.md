# 🚌 Ecosem H (`ecosem-h`) — Wiki Técnica Oficial

Bienvenido a la documentación técnica oficial del repositorio **Frontend (`ecosem-h`)** de **Ecosem H (EMPCOSEM S.A. — RUC 20573328168)**, la plataforma transaccional y operativa para el transporte interprovincial de pasajeros y encomiendas en el corredor **Lima – Cerro de Pasco – Huancayo**.

---

## 📋 Resumen Ejecutivo

**Ecosem H** es una aplicación web moderna construida desde cero (decisión arquitectónica **D-001**: reconstruir en lugar de evolucionar el antiguo sitio en WordPress) sobre **Next.js 16 (App Router)**, **React 19**, **TypeScript 5** y **Tailwind CSS v4**. La plataforma unifica en un único repositorio tres experiencias críticas del negocio bajo un **inventario único y transaccional de asientos (D-002)**:

1. **Portal Público y Autoservicio de Pasajeros (`/`, `/pasajes/*`, `/encomiendas/*`, `/mi-perfil`, `/nosotros`, `/ayuda`, `/libro-de-reclamaciones`)**:
   - Búsqueda de viajes en tiempo real conectada al catálogo activo, selección interactiva en plano de bus de dos pisos (`SeatMap`), bloqueo temporal de asientos por 10 minutos (`SELECT ... FOR UPDATE`), registro de pasajeros con validación de menores de edad, redirección a pasarela de pagos (Culqi / Izipay con Yape, Plin y tarjetas) confirmada exclusivamente por webhook, emisión de **Boleto de Viaje Electrónico en PDF** (RS 156-2003/SUNAT) con código QR firmado criptográficamente (**ECDSA P-256**), y cotizador/rastreo público de encomiendas con línea de tiempo de 5 estados.
2. **Panel Operativo y Administrativo Interno (`/panel/*`)**:
   - Herramienta para personal de mostrador (`counter`) y supervisión (`supervisor`): venta presencial en efectivo en un solo paso (`/panel/venta`), arqueo y cierre de turno de caja (`/panel/caja`), gestión integral de encomiendas y entrega con validación de documento (`/panel/encomiendas`), auditoría y reimpresión de boletos (`/panel/impresiones`), preparación operativa de salidas y generación del **Manifiesto de Pasajeros SUTRAN en PDF A4 horizontal** (`/panel/viajes/[id]`), motor de precios por reglas explícitas (`/panel/precios`), tarifario de encomiendas y exceso de equipaje (`/panel/tarifario`), control de flota, documentos vehiculares y conductores (`/panel/flota`, `/panel/conductores`, `/panel/alertas`), gestión de personal (`/panel/personal`) y configuración de ventana de embarque (`/panel/embarque`).
3. **PWA de Embarque Offline-First (`/embarque`, `/embarque/[viajeId]`)**:
   - Aplicación web progresiva instalable en dispositivos móviles de andén con **Service Worker propio (`public/embarque-sw.js`)**, almacenamiento local aislado por operador en **IndexedDB (`lib/embarque/db.ts`)**, lectura de QR por cámara (`BarcodeDetector` nativo con fallback automático a `jsQR`) y verificación criptográfica **100% sin conexión** mediante **WebCrypto (`ECDSA P-256` + `SHA-256`)** contra el paquete de embarque descargado, con sincronización diferida e idempotente por lotes (`scanId` único).

---

## 🏗️ Arquitectura Visual Rápida

```mermaid
flowchart TB
    subgraph Clientes["Canales de Usuario (Next.js 16 App Router)"]
        PUB["Portal Público (Pasajeros) — / · /pasajes/* · /encomiendas/* · /mi-perfil"]
        PAN["Panel Interno (Counter / Supervisor) — /panel/venta · /panel/caja · /panel/viajes"]
        PWA["PWA Embarque Offline-First — /embarque · /embarque/[viajeId]"]
    end

    subgraph Seguridad["Frontera de Servidor y Seguridad (Next.js Runtime)"]
        PROXY["proxy.ts — CSP Nonce por Request + Renovación Cookies SSR"]
        AUTH["lib/auth/sesion.ts — Verificación JWT ES256 (getClaims) + Guardias de Rol"]
        ACTIONS["lib/auth/acciones.ts — Server Actions de Autenticación"]
    end

    subgraph CapaCliente["Capa de Servicios y Almacenamiento Local (Navegador)"]
        API["lib/api/cliente.ts (pedirJson) — Timeout 15s · Backoff 503 · Reloj Servidor"]
        IDB[("IndexedDB por Usuario — ecosem-embarque:usuario:{id}")]
        WEBCRYPTO["WebCrypto API + pdf-lib + qrcode — Verificación ECDSA P-256 y Generación PDF"]
    end

    subgraph Backend["Backend Ecosem H (Supabase Cloud)"]
        SUPAAUTH["Supabase Auth — JWT con Custom Claims (app_rol, app_terminal_id)"]
        EF_VENTAS["Edge Function: ventas — /functions/v1/ventas/v1/*"]
        EF_ENC["Edge Function: encomiendas — /functions/v1/encomiendas/v1/*"]
        EF_FLOTA["Edge Function: flota — /functions/v1/flota/v1/*"]
        PG[("PostgreSQL Gestionado + RLS — SELECT ... FOR UPDATE")]
    end

    PUB --> PROXY
    PAN --> PROXY
    PWA --> PROXY
    PROXY --> AUTH
    PUB --> ACTIONS
    ACTIONS --> SUPAAUTH

    PUB --> API
    PAN --> API
    PWA --> API
    PWA <--> IDB
    PWA --> WEBCRYPTO
    PUB --> WEBCRYPTO
    PAN --> WEBCRYPTO

    API --> EF_VENTAS
    API --> EF_ENC
    API --> EF_FLOTA
    EF_VENTAS --> PG
    EF_ENC --> PG
    EF_FLOTA --> PG
```

---

## 📚 Índice de la Wiki Técnica

Navega por las **7 secciones principales** de la arquitectura y operación del repositorio:

| Sección | Documento | Contenido Principal |
| :--- | :--- | :--- |
| **1** | [[1-Inicio-y-Arquitectura\|1. Inicio y Arquitectura]] | Visión general del negocio, perfiles de usuario, stack tecnológico exacto (`package.json`), árbol de directorios comentado y patrones de arquitectura (App Router, `proxy.ts`, separación Server/Client). |
| **2** | [[2-Instalacion-y-Configuracion\|2. Instalación y Configuración]] | Requisitos del entorno (Node.js, `npm`), extensiones recomendadas, diccionario completo de variables de entorno (`.env.local` y scripts de QA) y comandos del ciclo de desarrollo. |
| **3** | [[3-Estandares-y-Convenciones\|3. Estándares y Convenciones]] | Reglas de nombrado bilingües del proyecto, arquitectura de estilos con **Tailwind CSS v4** (`@theme` en `app/globals.css`), diseño responsivo y configuración de **ESLint 9** y **TypeScript 5**. |
| **4** | [[4-Estado-y-Consumo-de-APIs\|4. Estado y Consumo de APIs]] | Gestión de estado (`PurchaseProvider`, `useVigenciaReserva`, `IndexedDB`), cliente HTTP (`pedirJson` con reintentos 503), contratos generados y flujo de autenticación/autorización con **Supabase SSR**. |
| **5** | [[5-Sistema-de-Diseno-y-Componentes\|5. Sistema de Diseño y Componentes]] | Tokens v2 (IBM Plex Sans, paleta semántica AA), catálogo detallado de los 16 componentes base (`components/ui/*`) y compuestos con sus `props` reales, y estándares de accesibilidad (**WCAG 2.1 AA**). |
| **6** | [[6-Testing-y-Calidad-QA\|6. Testing y Calidad QA]] | Pruebas unitarias nativas con `node:test` (`tests/*.test.mjs`), script de verificación post-despliegue, auditoría visual/accesibilidad en 3 viewports con Playwright + `axe-core`, y compuerta de calidad pre-commit. |
| **7** | [[7-Flujo-Git-y-Despliegue-CICD\|7. Flujo Git y Despliegue CI/CD]] | Estrategia de ramas (`main`, `develop`, `feature/*`, `fix/*`), *Conventional Commits*, técnica de reparto de árboles con `GIT_INDEX_FILE`, checklist de Pull Request y despliegue hacia **Cloudflare Pages / Workers**. |

---

## 🛡️ Reglas de Negocio Innegociables

1. **Cero sobreventa**: Ningún asiento se vende ni bloquea fuera de una transacción con `SELECT ... FOR UPDATE` en el servidor. El precio se congela al crear la reserva temporal de 10 minutos (`ReservationResponse.totalAmount`).
2. **Prohibido `localStorage` para el estado de reserva**: La reserva y los datos personales jamás se guardan en `localStorage`. Solo el token anónimo de sesión (`ecosemh.sesionCompra`) y el UUID (`ecosemh.reservaId`) residen en `sessionStorage` para sobrevivir al retorno de la pasarela (**D-044**). La única persistencia estructurada en navegador es **IndexedDB** para la PWA de embarque (**D-024**).
3. **Protección de Datos Personales (Ley N.° 29733 y DS 016-2024-JUS)**: El número de documento de identidad se enmascara siempre en pantalla (`maskDocumento`: `"74812213"` → `"******13"`), nunca viaja en URLs ni se registra en logs, y solo se imprime completo en documentos legales/fiscales que lo exigen por norma (Boleto de Viaje PDF individual y Manifiesto SUTRAN PDF).
4. **Confirmación de pagos exclusiva por Webhook**: El navegador jamás confirma una compra al volver de la pasarela; únicamente consulta el estado real al backend (`GET /v1/reservas/:id/pasajeros`).
5. **Verificación de embarque 100% offline**: El QR del boleto (`EH1.<kid>.<tripId>.<purchaseCode>.<seat>.<firma>`) se valida localmente en el dispositivo del operador usando la clave pública ECDSA P-256 del paquete descargado y la ventana operativa autorizada.
