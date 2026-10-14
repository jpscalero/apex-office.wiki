# 🏢 Bienvenido a la Wiki Oficial de Apex Office Suite

> **Apex Office Suite** es una suite ofimática profesional, moderna, de código abierto y 100% soberana (**Zero-Cloud / Local-First**), diseñada para superar las deficiencias de rendimiento, privacidad y usabilidad de suites propietarias tradicionales como Microsoft Office y alternativas existentes.

---

## 🎯 Declaración de Principios y Misión

1. **Soberanía Absoluta del Dato:** Tus documentos, hojas de cálculo, presentaciones y bases de datos pertenecen exclusivamente a tu equipo local. Cero peticiones a servidores remotos, cero telemetría oculta y cero dependencias de la nube para el funcionamiento de la suite.
2. **Defensa Criptográfica en Profundidad:** Sanitización activa contra inyecciones DDE (CWE-1236), neutralización de entidades externas XML (XXE), purga determinista de metadatos de usuario (RSID, nombres de host, GUIDs) y protocolo de destrucción segura de memoria (NIST SP 800-88).
3. **Alto Rendimiento en Escritorio y Web:** Construido sobre Electron nativo para Windows y empaquetado web ultraligero con React 19, TypeScript 5, Vite 6 y Zustand 5, garantizando tiempos de arranque rápidos y fluidez constante a 60 FPS.
4. **Cumplimiento Normativo Riguroso:** Implementación transparente del Reglamento General de Protección de Datos (RGPD UE 2016/679) y directrices de la Agencia Española de Protección de Datos (AEPD), con registro auditable de almacenamiento y control granular de cookies locales y banners publicitarios no invasivos.

---

## 🗺️ Mapa de Contenidos de la Wiki

| Sección | Descripción |
| :--- | :--- |
| [🏛️ Arquitectura y Soberanía](Arquitectura-y-Soberania) | Principios de diseño local-first, modelo de persistencia `apex-office-state-v1`, modelo de amenazas y aislamiento de procesos. |
| [📦 Módulos de la Suite](Modulos-de-la-Suite) | Guía exhaustiva de los 11 módulos integrados: Writer, Calc, Slides, Vault, Agenda & Mail, Project, PDF, Diagram, Science, Canvas y BI. |
| [🧮 Motor de Fórmulas Calc](Motor-de-Formulas-y-Calculo) | Especificación del motor sintáctico recursivo-descendente, evaluación matemática sin `eval`, soporte de columnas multiletra (`AA...ZZ`), `VLOOKUP`, `IF` y detección de ciclos circulares. |
| [🛡️ Seguridad y Cumplimiento RGPD](Seguridad-y-Cumplimiento-RGPD) | Sanitizador DDE, blindaje contra fugas de red NetNTLMv2, purga de metadatos, gestión de cookies locales y configuración de banners publicitarios. |
| [⌨️ Atajos de Teclado y Productividad](Atajos-de-Teclado-y-Productividad) | Paleta de comandos (`Ctrl+K`), centro de privacidad (`Ctrl+Shift+P`), modo Zen (`Shift+F`), creación rápida (`Ctrl+N`) y pila de cierre seguro con `Escape`. |
| [🛠️ Guía de Desarrollo y Compilación](Guia-de-Desarrollo-y-Compilacion) | Configuración del entorno, scripts `pnpm`, compilación con Vite, verificación TypeScript estricta y empaquetado para Windows con Electron. |
| [❓ Preguntas Frecuentes (FAQ)](Preguntas-Frecuentes) | Respuestas directas sobre compatibilidad, almacenamiento, modelos freemium y licencias. |

---

## 🏗️ Diagrama de Arquitectura de la Suite

```mermaid
flowchart TD
    subgraph HostProcess ["🖥️ Proceso Nativo Electron (Main Process)"]
        A[electron/main.cjs] --> B[Single Instance Lock]
        A --> C[Native Window Controls & Menus]
        A --> D[Native Dialogs Save/Open File]
        A --> E[Safe IPC Bridge preload.cjs]
    end

    subgraph RendererLayer ["⚡ Capa de Renderizado Web (Renderer Process)"]
        F[App.tsx • TopNavBar • OfficeMenuBar]
        F --> G[Hook de Atajos Globales useGlobalShortcuts]
        F --> H[Zustand Store useOfficeStore]
        H --> I[(LocalStorage: apex-office-state-v1)]
    end

    subgraph CoreEngines ["⚙️ Motores de Cálculo y Seguridad"]
        H --> J[FormulaEngine: Parser Recursivo Descendente]
        H --> K[SecuritySanitizer: DDE, XXE, UNC, Metadatos]
        H --> L[TimeFormat: Tiempos Relativos Epoch ms]
    end

    subgraph SuiteModules ["📦 11 Módulos de Oficina"]
        M1[Writer: Textos y LaTeX KaTeX]
        M2[Calc: Hojas de Cálculo y Pivot]
        M3[Slides: Presentaciones 16:9 / 4:3]
        M4[Vault: Base de Datos Relacional]
        M5[Agenda & Mail: Calendario y Correos]
        M6[Project: Gantt y Ruta Crítica CPM]
        M7[PDF: Visor y Redacción Forense]
        M8[Diagram: BPMN, UML y Mermaid]
        M9[Science: CAS y Superficies 3D]
        M10[Canvas: Pizarra Infinita y CAD]
        M11[BI: Data Warehouse y Pipelines]
    end

    E <--> F
    F --> SuiteModules
```

---

## 🚀 Inicio Rápido

Para poner en marcha la suite en tu máquina de desarrollo local:

```bash
# 1. Clonar el repositorio
git clone https://github.com/jpscalero/apex-office.git
cd apex-office

# 2. Instalar dependencias con pnpm
pnpm install

# 3. Iniciar entorno web en vivo
pnpm dev

# 4. Iniciar aplicación nativa de escritorio (Electron)
pnpm app:dev

# 5. Compilar para producción
pnpm build
```

---
*Para reportar incidencias o sugerencias de diseño, visita el [Rastreador de Issues en GitHub](https://github.com/jpscalero/apex-office/issues).*