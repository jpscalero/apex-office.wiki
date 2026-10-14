# 📦 Módulos Integrados de Apex Office Suite

Apex Office Suite integra 11 módulos de productividad en una arquitectura cohesionada, eliminando la fragmentación visual y los elevados consumos de memoria de las suites tradicionales.

---

## 1. Apex Writer (Procesamiento Editorial)
*Reemplazo soberano para Microsoft Word / LibreOffice Writer.*
* **Lienzo Editorial A4:** Renderizado WYSIWYG fiel a la página impresa con cálculo de márgenes, conteo de palabras, caracteres y tiempo estimado de lectura en tiempo real.
* **Integración Matemática KaTeX:** Editor modal con previsualización LaTeX en vivo (`KaTeXMathModal`), facilitando la inserción de integrales, matrices, sumatorios, fracciones y letras griegas directamente en el texto.
* **Tabla de Contenidos Automática:** Extractor jerárquico (`TableOfContentsDrawer`) que indexa encabezados H1–H4 con sangrías numeradas y navegación interactiva suave.
* **Seguridad Documental:** Exportación con saneamiento automático de metadatos de autor, rutas UNC y marcas de agua de impresora.

---

## 2. Apex Calc (Hojas de Cálculo Analíticas)
*Reemplazo soberano para Microsoft Excel / LibreOffice Calc.*
* **Cuadrícula de Celdas Reactiva:** Soporte completo para coordenadas tradicionales (A1:Z100) y columnas multiletra (`AA1:ZZ200`), con motor de cálculo recursivo-descendente sin `eval()`.
* **Biblioteca de Fórmulas:** Evaluación de funciones clave como `SUM`, `AVERAGE`, `COUNT`, `MAX`, `MIN`, `VLOOKUP`, `IF` (con soporte numérico y de texto), `ROUND`, `ABS` y `CONCAT`.
* **Tablas Dinámicas (Pivot Tables):** Agrupación multidimensional por filas, columnas y valores con agregaciones estadísticas en tiempo real y segmentadores de datos (Slicers).
* **Simulador de Riesgos Monte Carlo:** Motor de simulación estocástica (1.000 a 50.000 iteraciones) con cálculo de percentiles P10, P50, P90 e histogramas gaussianos SVG.
* **Defensa Anti-DDE:** Detección y bloqueo activo de llamadas maliciosas a subprocesos del sistema operativo (`cmd|`, `powershell|`).

---

## 3. Apex Slides (Presentaciones Vectoriales)
*Reemplazo soberano para Microsoft PowerPoint / LibreOffice Impress.*
* **Coordenadas Relativas Normalizadas:** Elementos posicionados en porcentajes (0% a 100%), permitiendo escalado fluido en relaciones de aspecto 16:9 y 4:3 sin distorsión.
* **Capas de Objetos Multimedia:** Títulos, cajas de texto enriquecido, formas geométricas vectoriales, tarjetas de métricas KPI y bloques de código con sintaxis coloreada.
* **Modo Presentador de Pantalla Completa (`PresentationMode`):** Navegación fluida por teclado (flechas / barra espaciadora), cronómetro de ponencia y vista previa de notas de orador.

---

## 4. Apex Vault (Base de Datos Relacional)
*Reemplazo soberano para Microsoft Access.*
* **Almacén Relacional Embebido:** Gestión local de esquemas y tablas con campos tipados (texto, numérico, fecha, booleano, divisa y etiquetas categorizadas).
* **Constructor Visual de Consultas (Query Builder):** Filtrado condicional (igual, contiene, mayor, menor) y ordenación multidimensional sin necesidad de escribir código.
* **Esquema DDL e Inspector SQL:** Visualización de esquemas relacionales y preparación para motor SQLite WASM local.

---

## 5. Apex Agenda & Mail (Productividad Personal)
*Reemplazo soberano para Microsoft Outlook / Thunderbird.*
* **Calendario de Eventos Corporativo:** Vistas por mes, semana y día con categorización por colores (reuniones, revisiones, hitos críticos, operaciones y personal).
* **Bandeja de Correo Local Soberana:** Gestión de mensajes organizados en carpetas (Recibidos, Enviados, Borradores, Archivo), visualización de hilos y marcado de favoritos sin conexión a servidores externos.

---

## 6. Apex Gantt Project (Gestión de Proyectos CPM)
*Reemplazo soberano para Microsoft Project / Primavera P6.*
* **Estructura de Desglose de Trabajo (EDT / WBS):** Lista jerárquica de tareas con duraciones estimadas, fechas de inicio/fin, porcentaje de avance y asignación de recursos.
* **Algoritmo de Ruta Crítica (CPM - Critical Path Method):** Cálculo automático de fechas tempranas, tardías y holgura total (`Total Float`), resaltando en rojo las tareas críticas cuya demora retrasa el proyecto.
* **Diagrama de Gantt Vectorial SVG:** Barras de progreso, dependencias predecesoras conectadas ortogonalmente y rombos de hitos temporales.

---

## 7. Apex PDF Forensic Editor (Documentos Seguros)
*Reemplazo soberano para Adobe Acrobat Pro.*
* **Lienzo de Inspección Forense:** Visualización precisa de documentos multi-página, zoom interactivo (50% a 200%) y rotación de páginas.
* **Formularios Interactivos (AcroForms):** Relleno de campos de texto, casillas de verificación y firma digital en recuadro especializado.
* **Tachado Forense Irreversible (Sanitized Redaction):** Ocultación y purga definitiva de datos confidenciales (DNI, tarjetas, nombres) certificando la eliminación del texto subyacente.
* **Simulador de Capa OCR:** Detección de texto vectorial extraído para inspección de autenticidad documental.

---

## 8. Apex Vector Diagram Studio (Arquitectura y Procesos)
*Reemplazo soberano para Microsoft Visio / Lucidchart.*
* **Lienzo Vectorial Infinito:** Cuadrícula de precisión con zoom interactivo (25% a 200%), paneo y alineación magnética.
* **Paleta de Nodos Estandarizada:**
  * **BPMN 2.0:** Eventos de inicio, tareas de servicio, compuertas lógicas exclusivas y eventos de fin.
  * **UML 2.5:** Clases orientadas a objetos con atributos y métodos, e interfaces de componentes.
  * **Arquitectura Cloud:** Componentes AWS EC2, S3, pods de Kubernetes y bases de datos PostgreSQL.
* **Diagram-as-Code Mermaid:** Sincronización bidireccional en tiempo real entre el lienzo gráfico y la especificación de código Mermaid.

---

## 9. Apex Science Notebook (Computación Científica y CAS)
*Reemplazo soberano para Jupyter Notebooks / Mathematica.*
* **Celdas de Cálculo Reactivas:** Ejecución de código TypeScript y expresiones matemáticas en entornos controlados sin llamadas a la nube.
* **Motor CAS (Álgebra Simbólica):** Derivadas analíticas exactas, integración simbólica, diagonalización matricial por algoritmo de Jacobi y análisis espectral FFT.
* **Visualizador de Superficies Paramétricas 3D:** Lienzo Canvas interactivo con proyección isométrica sombreada para superficies matemáticas (Sombrero Mexicano, Silla de Montar, Toroide) con rotación orbital e iluminación.

---

## 10. Apex Spatial Canvas (Pizarra Espacial Infinita)
*Reemplazo soberano para Miro / Figma Jam.*
* **Lienzo Colaborativo 2D/3D:** Navegación espacial fluida con zoom continuo (10% a 400%) y desplazamiento por arrastre.
* **Notas Adhesivas Inteligentes:** Agrupación semántica automatizada por temáticas mediante algoritmos de clusterización locales.
* **Plantillas Estructuradas (Frames):** Marcos predefinidos para Retrospectivas Ágiles, Lean Canvas y Matriz de Priorización de Eisenhower.
* **Dibujo a Mano Alzada y Modelos 3D:** Reconocimiento de figuras geométricas y visor interactivo de modelos tridimensionales tipo gemelo digital.

---

## 11. Apex BI & Data Warehouse (Analítica Local)
*Reemplazo soberano para Microsoft Power BI / Tableau.*
* **Cuadros de Mando Ejecutivos:** Tarjetas de indicadores KPI, gráficos de barras con filtrado cruzado a 60 FPS, gráficos de dona y análisis de series temporales.
* **Consola SQL Local (DuckDB Emulado):** Ejecución de consultas analíticas sobre conjuntos de datos tabulares con métricas de latencia de microsegundos en cliente.
* **Diseñador Visual de Pipelines ETL:** Canalizaciones No-Code paso a paso (Extracción de archivos CSV/Parquet -> Limpieza de nulos -> Agregación -> Almacenamiento local seguro).
