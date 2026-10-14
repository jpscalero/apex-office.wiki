# 🧮 Motor de Fórmulas y Evaluación Reactiva (Apex Calc)

El motor de cálculo de Apex Calc (`src/core/formulaEngine.ts`) está diseñado desde cero como un **evaluador sintáctico determinista y recursivo-descendente**, eliminando por completo cualquier uso de `eval()` o `new Function()`. Esto garantiza compatibilidad absoluta con políticas de seguridad CSP estrictas y previene cualquier riesgo de inyección o fuga de contexto.

---

## 📐 Sistema de Coordenadas y Columnas Multiletra

A diferencia de implementaciones elementales que limitan las columnas a las 26 letras del alfabeto inglés (A–Z), Apex Calc implementa una base biyectiva completa equivalente a Microsoft Excel y LibreOffice:

$$\text{Columna}(n) \iff \text{Índice Biyectivo en base 26}$$

* **`colToIndex(col: string): number`**: Transforma literales alfabéticos en índices numéricos 1-based:
  * `A` $\to$ `1`
  * `Z` $\to$ `26`
  * `AA` $\to$ `27`
  * `AB` $\to$ `28`
  * `AZ` $\to$ `52`
  * `BA` $\to$ `53`
* **`indexToCol(index: number): string`**: Transforma índices numéricos en etiquetas de columna:
  * `1` $\to$ `A`
  * `27` $\to$ `AA`
  * `53` $\to$ `BA`

### Expansión de Rangos (`expandRange`)
Permite expresar rangos continuos multidimensionales como `A1:B3` o `AA10:AC15`:
```
expandRange("AA1:AB2") ➔ ["AA1", "AA2", "AB1", "AB2"]
```
* **Límite de Seguridad DoS:** Para evitar el bloqueo del hilo de interfaz ante peticiones desmedidas (ej. `A1:ZZ99999`), el motor limita la expansión a un máximo de **10.000 celdas**. Si un rango sobrepasa este límite, el motor emite una advertencia preventiva en consola y devuelve `#RANGE!`.

---

## 📚 Catálogo Oficial de Funciones Soportadas

| Función | Sintaxis | Descripción | Ejemplo |
| :--- | :--- | :--- | :--- |
| **SUM** | `SUM(rango o celdas)` | Suma aritmética de todos los valores numéricos válidos. | `=SUM(A1:A10)` o `=SUM(A1, B2, C3)` |
| **AVERAGE** / **AVG** | `AVERAGE(rango)` | Media aritmética sin truncamiento forzado de decimales. | `=AVERAGE(B2:B20)` |
| **COUNT** | `COUNT(rango)` | Cuenta el número de celdas que contienen valores numéricos. | `=COUNT(C1:C50)` |
| **MAX** | `MAX(rango)` | Devuelve el valor numérico más alto del conjunto. | `=MAX(D1:D100)` |
| **MIN** | `MIN(rango)` | Devuelve el valor numérico más bajo del conjunto. | `=MIN(D1:D100)` |
| **IF** | `IF(condición, valor_si_verdadero, [valor_si_falso])` | Evaluación lógica condicional. Admite operadores `>=`, `<=`, `!=`, `<>`, `=`, `==`, `>`, `<` tanto para números como cadenas de texto. | `=IF(A1 > 100, "Superávit", "Déficit")` |
| **VLOOKUP** | `VLOOKUP(valor_buscado, rango, indice_col, [aprox])` | Búsqueda vertical. Localiza el valor en la primera columna del rango y extrae el dato de la columna indicada. | `=VLOOKUP(102, A2:C20, 2)` |
| **ROUND** | `ROUND(numero, decimales)` | Redondeo aritmético estándar a $N$ posiciones decimales. | `=ROUND(A1 * 1.21, 2)` |
| **ABS** | `ABS(numero)` | Valor absoluto (magnitud sin signo). | `=ABS(B5 - C5)` |
| **CONCAT** | `CONCAT(texto1, texto2, ...)` | Concatenación de cadenas y referencias. | `=CONCAT("Factura #", A1)` |

---

## 🛡️ Evaluación de Textos con Referencias Entrecomilladas

En versiones iniciales o motores simplificados, una expresión como:
```excel
=IF(B2 > 5, "La celda B2 es alta", "baja")
```
podía sufrir sustituciones indeseadas, convirtiendo erróneamente el texto `"La celda B2 es alta"` en `"La celda 10 es alta"`.

Apex Calc implementa un **tokenizador defensivo** que aísla las cadenas literales entrecomilladas (`"..."` y `'...'`) antes de sustituir referencias a celdas. De este modo, únicamente las referencias sintácticas libres son resueltas contra el libro activo, preservando intactos los mensajes y etiquetas del usuario.

---

## ⚡ Evaluador Aritmético Recursivo-Descendente

Para expresiones matemáticas directas (ej. `=A1 + B2 * 1.21 - (C3 / 2)^2`), el motor procesa la cadena mediante una gramática formal con la siguiente precedencia de operadores:

1. **Paréntesis:** Subexpresiones agrupadas `(...)`
2. **Operadores Unarios:** Signos positivo `+x` y negativo `-x`
3. **Potenciación:** Operador `^` con asociatividad por la derecha ($2^3 = 8$)
4. **Multiplicación, División y Módulo:** Operadores `*`, `/`, `%`
5. **Suma y Resta:** Operadores binarios `+`, `-`

### Tratamiento de Errores Numéricos:
* **División por Cero:** Cualquier división entre 0 devuelve formalmente `#DIV/0!`.
* **Desbordamiento o Indeterminación:** Valores no finitos (`Infinity`, `NaN`) o sintaxis defectuosa devuelven `#ERROR!` o `#VALUE!`.
* **Referencias Circulares:** Si una celda depende directa o indirectamente de sí misma (ej. `A1 = A2 + 1` y `A2 = A1 * 2`), el detector de grafos de visita interrumpe la recursión y asigna `#CIRCULAR!` a la celda afectada.
