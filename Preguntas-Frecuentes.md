# ❓ Preguntas Frecuentes (FAQ)

Respuestas a las dudas más comunes sobre la arquitectura, privacidad, licenciamiento y funcionamiento de Apex Office Suite.

---

### 1. ¿Es Apex Office Suite realmente 100% gratuita y de código abierto?
**Sí.** Apex Office Suite se distribuye bajo los términos de la **Mozilla Public License Version 2.0 (MPL-2.0)**. El código fuente completo es auditable, modificable y reutilizable libremente. No existen suscripciones mensuales obligatorias ni bloqueos artificiales de tus propios documentos.

### 2. ¿Dónde se guardan mis documentos, hojas de cálculo y proyectos?
Todos los datos se guardan estrictamente en el almacenamiento local de tu propio navegador o aplicación de escritorio (`LocalStorage` bajo la clave oficial `apex-office-state-v1`). Nada se transmite a servidores remotos ni a la nube. Además, puedes exportar tus archivos en cualquier momento a formatos universales como Markdown, HTML, CSV, JSON o PDF.

### 3. ¿Puedo utilizar la suite sin conexión a internet (modo avión / Air-Gap)?
**Completamente.** Toda la suite —incluyendo la evaluación de fórmulas en Calc, el renderizado de fórmulas KaTeX en Writer, los diagramas vectoriales y los cálculos analíticos— se ejecuta en el procesador local de tu dispositivo. No requiere conexión activa para arrancar ni para trabajar con tus documentos.

### 4. ¿Por qué el motor de cálculo no utiliza `eval()` o `new Function()`?
Por principios innegociables de ciberseguridad. En navegadores y aplicaciones Electron, `eval()` representa un vector crítico de inyección de código arbitrario y rompe las directivas de seguridad CSP (Content Security Policy). Apex Calc utiliza un **analizador sintáctico recursivo-descendente determinista**, capaz de calcular matemáticas complejas de forma matemática pura y sin riesgos de escape de sandbox.

### 5. ¿Qué son los banners publicitarios y cómo se desactivan?
Apex Office incluye un marco de banners contextuales locales para permitir la sostenibilidad de despliegues comunitarios. Estos anuncios no rastrean al usuario, no ejecutan scripts externos y no utilizan cookies de terceros. Puedes cambiar su posición (superior, inferior o flotante), minimizarlos o **eliminarlos definitivamente activando una Licencia Pro**.

### 6. ¿Cómo funciona la activación de la Licencia Pro?
La activación de la Licencia Pro no requiere llamadas a servidores de validación DRM. La suite verifica la autenticidad de las claves localmente mediante funciones criptográficas unidireccionales (Web Crypto SHA-256) contra firmas precalculadas.

### 7. ¿En qué se diferencia de LibreOffice y Microsoft 365?
* **Frente a Microsoft 365:** Cero costes recurrentes, cero telemetría oculta, soberanía absoluta del dato y funcionamiento en local sin depender de servidores de Microsoft.
* **Frente a LibreOffice:** Arquitectura web y Electron moderna basada en React 19 y TypeScript 5, interfaz visual contemporánea sin menús anidados saturados (soporte para paleta `Ctrl+K` y modo Zen), arranque en frío instantáneo y módulos avanzados integrados (Diagramas BPMN/Mermaid, Cuadernos Científicos CAS, Pizarra Espacial 3D y Data Warehouse local).

### 8. ¿Cómo puedo reportar un fallo o sugerir una mejora?
Puedes abrir un ticket directamente en el repositorio oficial:
👉 [Reportar Issue en GitHub](https://github.com/jpscalero/apex-office/issues)
