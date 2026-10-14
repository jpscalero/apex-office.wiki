# 🏛️ Arquitectura y Soberanía Tecnológica

Apex Office Suite ha sido concebida bajo el paradigma **Zero-Cloud / Local-First**. A diferencia de las soluciones SaaS contemporáneas (Microsoft 365, Google Workspace) que centralizan los datos en infraestructuras ajenas, Apex Office garantiza que la totalidad del ciclo de vida del dato tiene lugar en el dispositivo físico del usuario.

---

## 🛡️ Principios Fundamentales del Modelo Soberano

### 1. Inexistencia de Infraestructura Remota
Apex Office no dispone de servidores backend propietarios, bases de datos remotas ni endpoints de telemetría o análisis de comportamiento. La aplicación puede ejecutarse indefinidamente en entornos sin conexión a internet (**Air-Gap**) sin degradación de funcionalidad alguna.

### 2. Aislamiento Estricto de Procesos en Electron
El proceso principal de Electron (`electron/main.cjs`) aplica las directrices de máxima seguridad recomendadas por el equipo de Chromium:
* `contextIsolation: true`: Impide que el código del navegador acceda directamente a los módulos nativos de Node.js.
* `nodeIntegration: false`: Deshabilita la inyección de `require` o variables de entorno en el contexto web.
* `sandbox: true`: Ejecuta los procesos de renderizado dentro del sandbox del sistema operativo.
* `webSecurity: true`: Enforza la política de mismo origen (Same-Origin Policy).
* `setWindowOpenHandler` y `will-navigate`: Cualquier intento de navegar o abrir enlaces externos HTTP/HTTPS se redirige de manera segura al navegador web por defecto del sistema operativo anfitrión, impidiendo que el motor interno de la suite cargue contenido web no verificado.

### 3. Modelo de Persistencia Local (`apex-office-state-v1`)

Todo el estado operativo de la suite se gestiona a través de **Zustand** con el middleware oficial `persist`:

```mermaid
flowchart LR
    State[Estado en Memoria Zustand] -->|partialize: Filtrado de UI| FilteredState[Datos Persistentes]
    FilteredState -->|Serialización JSON + Límite 4.5 MB| LocalStorage[(LocalStorage del Navegador)]
    LocalStorage -->|Clave Oficial| Key["apex-office-state-v1"]
```

#### Propiedades Persistidas (Datos de Usuario y Preferencias):
* Documentos de texto (`docs`, `activeDocId`)
* Hojas de cálculo y celdas (`spreadsheets`, `activeSpreadsheetId`)
* Presentaciones y diapositivas (`slideDecks`, `activeSlideDeckId`)
* Tablas y registros relacionales del Vault (`vaultTables`)
* Eventos de calendario y correos locales (`agendaEvents`, `mailMessages`)
* Tableros y tareas de proyectos (`kanbanTasks`)
* Preferencias de entorno (`theme`, `zenMode`, `cookieConsent`, `hasAcceptedCookies`, `dismissCookieBanner`, `adBannersConfig`, `proLicense`)

#### Propiedades Excluidas (Estado Efímero de Interfaz):
* Modales y overlays abiertos (`isCommandPaletteOpen`, `isExportModalOpen`, `isSecurityModalOpen`, `isPrivacyCenterOpen`, `isPresentationMode`, etc.)
* Celda activa seleccionada (`activeCellCoord`)
* Conteo de overlays en la pila de escape

#### Control de Cuota de Almacenamiento:
LocalStorage cuenta habitualmente con un límite de ~5 MB según el motor web. Apex Office evalúa activamente el tamaño del estado serializado: si supera los 4.5 MB, la suite emite una advertencia formal tanto en la consola de depuración como en el Centro de Cumplimiento RGPD (`persistenceWarning: true`), sugiriendo al usuario archivar o exportar documentos antiguos para evitar desbordamientos de cuota.

---

## 🧹 Purga de Memoria y Destrucción Segura de Datos (NIST SP 800-88)

Para cumplir con el **Derecho de Supresión (Derecho al Olvido)** establecido en el Artículo 17 del RGPD, Apex Office incluye un mecanismo de saneamiento de almacenamiento inspirado en la especificación **NIST SP 800-88 Rev. 1 (Guidelines for Media Sanitization)**:

1. **Sobreescritura Criptográfica:** El contenido de la clave de almacenamiento se sobreescribe sucesivamente en 3 pasadas utilizando cadenas de bytes aleatorios generadas localmente.
2. **Eliminación Definitiva:** Se invoca `localStorage.removeItem('apex-office-state-v1')`, purgando las referencias del motor de renderizado.
3. **Reinicio Limpio:** El estado de la suite se reinicializa instantáneamente con las plantillas de fábrica, sin dejar rastros de documentos confidenciales previos en disco ni memoria.

---

## 🗺️ Hoja de Ruta Tecnológica hacia OPFS y SQLite WASM

Actualmente, Apex Office utiliza **LocalStorage optimizado** para la persistencia inmediata garantizada en cualquier entorno web y de escritorio. La arquitectura está desacoplada mediante abstracciones en `useOfficeStore` para permitir una transición limpia hacia:
* **Origin Private File System (OPFS):** Acceso al sistema de archivos privado nativo del navegador con Streams de alta velocidad para volúmenes de datos superiores a 100 MB.
* **SQLite / DuckDB en WebAssembly (WASM):** Motores relacionales y columnares compilados en código nativo para procesar millones de registros analíticos completamente en local.
