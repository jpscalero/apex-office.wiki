# 🛠️ Guía de Desarrollo, Compilación y Empaquetado

Esta guía documenta los flujos de trabajo técnicos para desarrolladores y contribuidores de Apex Office Suite.

---

## 💻 Requisitos del Entorno de Desarrollo

* **Node.js:** Versión 20.x o superior LTS recomendada (mínimo 18.x).
* **Gestor de Paquetes:** `pnpm` versión 10 o 11 (recomendado para gestión eficiente de symlinks y caché de paquetes).
* **Sistema Operativo:** Windows 10/11 x64 para soporte completo de Electron nativo y empaquetador NSIS (también ejecutable en Linux y macOS en modo web).

---

## 📂 Arquitectura del Repositorio

```
apex-office/
├── electron/
│   ├── main.cjs            # Proceso principal de Electron (seguridad, IPC nativo, single-instance)
│   └── preload.cjs         # Puente seguro contextBridge (expone window.apexNative)
├── src/
│   ├── components/         # 22 componentes modulares (Writer, Calc, Slides, etc.)
│   │   ├── ads/            # Banners publicitarios soberanos y modal Pro
│   │   ├── ai/             # Copiloto de redacción local
│   │   ├── automation/     # IDE de macros y scripts
│   │   ├── bi/             # Cuadro de mando BI y Data Warehouse
│   │   ├── calc/           # Grid Calc, Tablas Dinámicas y Monte Carlo
│   │   ├── calendar/       # Agenda y correo local
│   │   ├── canvas/         # Pizarra infinita y visor 3D
│   │   ├── diagram/        # Estudio de diagramación vectorial
│   │   ├── history/        # Máquina del tiempo Merkle
│   │   ├── layout/         # TopNavBar, OfficeMenuBar, Sidebar, CommandPalette
│   │   ├── modals/         # ExportModal, SecurityAuditModal, PrivacyComplianceCenterModal
│   │   ├── pdf/            # Visor forense y redacción de PDF
│   │   ├── project/        # Diagrama de Gantt y Ruta Crítica
│   │   ├── science/        # Cuaderno científico CAS y superficies 3D
│   │   ├── slides/         # Diapositivas vectoriales y modo presentador
│   │   └── writer/         # Procesador A4, KaTeXMathModal, TableOfContentsDrawer
│   ├── core/
│   │   ├── formulaEngine.ts    # Evaluador de fórmulas recursivo-descendente sin eval()
│   │   ├── securitySanitizer.ts # Sanitizador defensivo anti-DDE, XXE y metadatos
│   │   └── timeFormat.ts       # Formateador de tiempos relativos en español
│   ├── hooks/
│   │   └── useGlobalShortcuts.ts # Escuchador centralizado de atajos de teclado
│   ├── store/
│   │   └── useOfficeStore.ts   # Estado global Zustand con middleware persist
│   ├── types/
│   │   ├── electron.d.ts       # Tipado estricto para window.apexNative
│   │   └── index.ts            # Definiciones TypeScript de todos los dominios
│   ├── App.tsx             # Orquestador principal de vistas y overlays
│   └── main.tsx            # Punto de entrada ReactDOM
├── LICENSE                 # Mozilla Public License Version 2.0 (MPL-2.0)
├── package.json            # Metadatos, scripts y dependencias
├── tailwind.config.js      # Configuración de diseño y paleta de colores
├── tsconfig.json           # Reglas del compilador TypeScript estricto
└── vite.config.ts          # Configuración de empaquetado y code-splitting
```

---

## ⚡ Scripts Disponibles en `package.json`

| Comando | Acción |
| :--- | :--- |
| `pnpm dev` | Inicia el servidor de desarrollo Vite con Hot Module Replacement (HMR) en `http://localhost:5175`. |
| `pnpm build` | Ejecuta la verificación estricta de tipos (`tsc --noEmit`) y compila los activos de producción con Vite en `dist/`. |
| `pnpm preview` | Levanta un servidor web local para inspeccionar la carpeta compilada `dist/`. |
| `pnpm app:dev` | Lanza simultáneamente Vite y el proceso de escritorio Electron en caliente mediante `concurrently` y `cross-env`. |
| `pnpm app:start` | Arranca Electron directamente contra los archivos compilados en `dist/`. |
| `pnpm app:build:win` | Genera los binarios ejecutables para Windows (instalador `.exe` NSIS y versión portable) en la carpeta `dist-electron/`. |
| `pnpm app:dist` | Empaquetado alternativo desatendido mediante `electron-packager` en `dist-win/`. |

---

## 📦 Estrategia de Code-Splitting y Optimización de Bundles

Apex Office integra 11 módulos completos en una única aplicación. Para evitar descargas monolíticas lentas y mantener el arranque en frío ultrarrápido:

1. **Carga Diferida (`React.lazy` + `Suspense`):** Los módulos más pesados (`ScienceNotebookView`, `DataWarehouseBIView`, `SpatialCanvasView`, `VectorDiagramStudioView`, `PDFViewerEditor`, `GanttProjectView`) se importan dinámicamente según la navegación del usuario.
2. **Fragmentación Manual (`manualChunks` en Vite):**
   * `vendor-react`: Agrupa el runtime central (`react`, `react-dom`, `zustand`, `clsx`, `tailwind-merge`).
   * `katex`: Aísla la librería matemática KaTeX y sus fuentes tipográficas WOFF2.
   * `index`: Mantiene el chunk principal por debajo del umbral de rendimiento (< 600 KB).
