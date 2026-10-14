# ⌨️ Atajos de Teclado y Flujo de Productividad

Apex Office Suite implementa un sistema unificado de atajos de teclado globales gestionado a través del hook centralizado `useGlobalShortcuts()`. Todos los atajos están diseñados para operar de forma no invasiva, respetando los campos de entrada de texto (`input`, `textarea`, `contenteditable`) para no interrumpir la redacción.

---

## 🚀 Catálogo de Atajos Globales

| Atajo | Acción | Contexto | Descripción |
| :--- | :--- | :--- | :--- |
| **`Ctrl + K`** | **Paleta de Comandos Universal** | Global | Abre el buscador flotante para saltar a cualquier módulo, ejecutar auditorías o cambiar de tema al instante. |
| **`Ctrl + Shift + P`** | **Centro de Cumplimiento y Privacidad** | Global | Despliega el panel de cumplimiento RGPD, inventario de almacenamiento y configuración de cookies. |
| **`Ctrl + N`** | **Nuevo Elemento Contextual** | Por Módulo | Crea un nuevo documento en Writer, una nueva hoja en Calc o una nueva presentación en Slides según el módulo activo. |
| **`Ctrl + S`** | **Guardado y Persistencia Inmediata** | Global | Fuerza la sincronización y persistencia del estado en `apex-office-state-v1`, mostrando confirmación visual. |
| **`Ctrl + Shift + E`** | **Exportación Universal** | Global | Despliega el modal de exportación (Markdown, HTML, CSV, JSON o exportación limpia con saneamiento de metadatos). |
| **`Shift + F`** | **Modo Zen / Enfoque Máximo** | Global | Oculta la barra lateral y los menús superiores para escribir o analizar datos sin distracciones. |
| **`F5`** | **Modo Presentación Pantalla Completa** | Slides | Inicia la presentación a pantalla completa con navegación por teclado y cronómetro de orador. |
| **`F11`** | **Pantalla Completa Nativa** | Electron | Alterna el modo de ventana completa en la aplicación de escritorio Windows. |
| **`Escape`** | **Cierre Jerárquico de Overlays (Pila)** | Global | Cierra estrictamente el overlay superior activo sin cerrar capas subyacentes simultáneamente. |

---

## 🥞 Arquitectura de la Pila de Cierre con `Escape`

En interfaces complejas con múltiples modales y cajones laterales superpuestos, presionar la tecla `Escape` a menudo provocaba que todos los diálogos se cerraran a la vez debido a escuchadores no coordinados.

Apex Office soluciona esto mediante una **pila ordenada de capas activas (Overlay Stack)**:
```
[ Capa 1: Centro de Privacidad ]
       └── [ Capa 2: Modal de Configuración de Cookies ]  <-- `Escape` cierra SOLO este diálogo
```
1. Si un modal secundario (ej. selector KaTeX o configuración de cookies) está abierto, la pulsación de `Escape` cierra únicamente dicho modal, manteniendo abierto el diálogo padre.
2. Solo cuando no hay ningún submodal secundario activo, `Escape` cerrará la paleta de comandos o el diálogo principal.

---

## 🎯 Navegación en Modo Presentación (Apex Slides)

Cuando se activa el modo presentación (`F5` o botón *Presentar*):
* **Flecha Derecha / Espacio / AvPág:** Avanzar a la siguiente diapositiva.
* **Flecha Izquierda / RePág:** Retroceder a la diapositiva anterior.
* **Inicio (Home):** Saltar a la primera diapositiva.
* **Fin (End):** Saltar a la última diapositiva.
* **Escape:** Salir inmediatamente del modo presentación y regresar al editor.
