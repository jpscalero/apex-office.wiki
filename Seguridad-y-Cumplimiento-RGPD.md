# 🛡️ Seguridad Ofensiva/Defensiva y Cumplimiento RGPD

Apex Office Suite incorpora un subsistema de ciberseguridad defensiva en profundidad (`src/core/securitySanitizer.ts`) diseñado específicamente para neutralizar los vectores de ataque históricos más dañinos de Microsoft Office (CVEs y CWEs documentados).

---

## 🛑 1. Neutralización de Inyecciones DDE (CWE-1236)

### La Amenaza:
En suites ofimáticas tradicionales, atacantes remotos pueden embeber fórmulas que invocan el protocolo Dynamic Data Exchange (DDE) de Windows o Linux mediante celdas de cálculo o archivos CSV importados:
```excel
=cmd|'/C powershell -enc ...'!A0
+calc|'!A1'
@SUM(cmd|'/C calc'!A0)
```
Al abrir el documento o pulsar actualizar enlaces, el software anfitrión ejecuta comandos arbitrarios del sistema operativo con los privilegios del usuario (RCE).

### La Defensa de Apex Office:
`SecuritySanitizer.sanitizeFormulaInput()` inspecciona deterministamente cada entrada de fórmula contra el patrón de invocación a procesos del sistema operativo:
```typescript
const ddePattern = /[=+\-@]\s*(cmd|powershell|bash|sh|calc|mshta|wscript|cscript|regsvr32)\s*\|/i;
```
* Si la fórmula coincide con una llamada maliciosa a ejecutables del host, el delimitador de tubería (`|`) se neutraliza inmediatamente y se marca una amenaza crítica en la auditoría.
* **Cero Falsos Positivos:** Caracteres `|` aislados en textos legítimos (ej. `"Ventas | 2026"`) no se bloquean ni reportan como amenaza.

---

## 🔒 2. Blindaje de Exportación CSV/TSV contra Inyección de Fórmulas

Al exportar datos a formatos tabulares delimitados por comas o tabuladores (`.csv` / `.tsv`), los programas de hojas de cálculo ejecutan automáticamente celdas que comiencen por caracteres de control de fórmula: `=`, `+`, `-`, `@`, `|`, `\t`, `\r`, `\n`.

### Sanitización Quirúrgica (`sanitizeCsvExportCell`):
Para proteger al usuario receptor sin corromper datos legítimos:
* **Números Negativos Protegidos:** Celdas con números negativos legítimos (ej. `-145`, `-3.14`, `-0.50`) **NO** se escapan ni se alteran, garantizando que sigan siendo reconocidos como valores numéricos en los sistemas contables receptores.
* **Comandos Escapados:** Si un guión (`-`) va seguido de caracteres no numéricos o patrones de ejecución, o la celda comienza por `=`, `+`, `@`, `|`, tabulador o saltos de línea, se antepone una comilla defensiva (`'`), forzando al software receptor a interpretarlo estrictamente como cadena de texto plano.

---

## 🚫 3. Protección contra Entidades Externas XML (XXE)

Los formatos OOXML modernos (`.docx`, `.xlsx`, `.pptx`) son contenedores ZIP que albergan árboles XML. Si el analizador XML admite directivas DTD (`<!DOCTYPE ...>` o `<!ENTITY ... SYSTEM "...">`), un documento manipulado puede forzar al equipo local a:
* Leer archivos confidenciales del sistema de archivos local (`/etc/passwd`, `C:\Windows\win.ini`).
* Realizar peticiones internas falsificadas en el servidor o red corporativa (**SSRF**).

**Mitigación en Apex Office:** El motor aplica una política **Zero-DTD**: cualquier directiva `<!ENTITY` o `SYSTEM "` externa es interceptada y rechazada categóricamente antes de alcanzar el árbol de renderizado del documento.

---

## 🌐 4. Prevención de Fugas NetNTLMv2 por Rutas UNC

Los documentos maliciosos frecuentemente incluyen referencias a rutas de red UNC (`\\servidor-atacante\recurso.docx`). Al intentar resolver la ruta, el sistema operativo Windows envía automáticamente los hashes criptográficos NetNTLMv2 del usuario autenticado a través del puerto SMB (445), exponiendo sus credenciales de red.

`SecuritySanitizer.sanitizeExternalUrl()` intercepta cualquier ruta que comience por `\\` o `//`, así como esquemas de protocolo peligrosos (`file:`, `ms-msdt:`, `javascript:`, `vbscript:`, `data:`), neutralizándolos en un destino local inocuo.

---

## 📑 5. Purga Determinista de Metadatos Ocultos

Microsoft Office suele registrar de forma invisible en el archivo:
* Identificadores de sesión del autor (`w:rsid`)
* Nombres de host e impresoras locales
* Historial de revisiones y fragmentos de texto eliminados (`<w:del>`)

Apex Office cuenta con la función `stripDocumentMetadata()` que limpia exhaustivamente estos nodos y atributos antes de guardar o exportar cualquier documento, garantizando el anonimato y la confidencialidad de las organizaciones.

---

## ⚖️ 6. Cumplimiento Normativo RGPD (UE 2016/679) y Directrices AEPD

Apex Office Suite integra un **Centro de Cumplimiento de Privacidad y RGPD** accesible mediante la barra superior o el atajo global `Ctrl+Shift+P`:

```mermaid
flowchart TD
    RGPD[Centro de Cumplimiento RGPD]
    RGPD --> T1[Inventario de Almacenamiento Local]
    RGPD --> T2[Registro de Tratamiento Art. 30]
    RGPD --> T3[Derechos ARCOPOL: Acceso, Supresión, Oposición]
    RGPD --> T4[Gestión de Cookies y Consentimiento AEPD]
    RGPD --> T5[Configuración de Banners Publicitarios]
    RGPD --> T6[Purga Criptográfica NIST SP 800-88]
```

### Política de Cookies Locales:
* **Cookies Técnicas Esenciales:** Clave `apex-office-state-v1` en LocalStorage. Necesaria e imprescindible para recordar documentos y preferencias en el dispositivo. No requiere consentimiento previo según el Art. 22.2 LSSI.
* **Cookies de Preferencias y Analítica Local (Opcionales):** Únicamente procesan métricas on-device (tiempo de cálculo en tu propio navegador) sin transmisión a servidores externos. Requieren activación explícita.
* **Banner de Consentimiento Conforme a la Guía AEPD:** Permite aceptar todas, rechazar todas o configurar granularmente por categorías con la misma facilidad y en un solo clic.

### Marco de Banners Publicitarios No Invasivos:
Para proyectos que requieran modelos de sostenibilidad o patrocinio:
* Los banners son 100% contextuales y servidos en local (cero scripts de tracking, cero cookies de terceros).
* Los usuarios pueden alternar entre posiciones (Superior, Inferior o Flotante), cerrarlos temporalmente o eliminarlos de forma permanente activando una **Licencia Apex Pro**.
