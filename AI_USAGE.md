# AI_USAGE.md — Lab 1: Pipeline de preprocesamiento de texto
**Curso:** Minería de Datos · Unidad 2 · UPCh 2026A

## Herramientas de IA utilizadas
**Claude (Anthropic)** — Uso como asistentes de programación, consulta de sintaxis y debugging.

---

## Detalle de uso por sección

### 1. Exploración y Regex (Celdas 1.a y 1.b)
* **IA:** Se consultó la sintaxis correcta para armar expresiones regulares avanzadas en Python, específicamente cómo capturar el rango de caracteres Unicode para los emojis (`[\U00010000-\U0010ffff]`) usando la librería `re`.
* **Aporte propio:** Se analizó el resultado del corpus y se redactó la justificación teórica de por qué los emojis representan una señal valiosa para tareas específicas como el análisis de sentimientos.

### 2. Normalización y spaCy (Celda 2.b)
* **IA:** Se usó como herramienta de consulta para entender la implementación técnica de `unicodedata`, específicamente la diferencia entre `NFC` y `NFD`, y cómo iterar sobre los caracteres filtrando la categoría `Mn` para remover diacríticos.
* **Aporte propio:** Se evaluaron los pros y contras de la remoción de acentos en el contexto de un motor de búsqueda. Se tomó la decisión documentada de conservar los acentos en esta etapa, con la estrategia de replicar el mismo tratamiento en las consultas del Lab 2.

### 3 y 4. Stopwords y Stemming vs Lematización
* **IA:** Se utilizó para agilizar la escritura del código repetitivo en la generación de los vocabularios y como "sparring" para rebotar conceptos sobre cómo `spaCy` maneja la lematización en español frente a `SnowballStemmer`.
* **Aporte propio:** La selección de las palabras en `CONSERVAR` (`no`, `sin`, `más`) se hizo de forma manual basándose en la naturaleza de las noticias chiapanecas. La decisión final de usar lematización se justificó analizando los números reales generados por la ejecución del script.

---

## Problemas técnicos y Debugging (Troubleshooting)
Durante el desarrollo del laboratorio, se presentó un bloqueo con el entorno local en Visual Studio Code. Al intentar ejecutar el notebook, el entorno arrojó un fallo de dependencias: `Running cells with 'Python 3.11.3' requires the ipykernel package`.

Se utilizó la IA para diagnosticar el problema. Se intentó resolver forzando la actualización del entorno mediante consola (`pip install ipykernel -U --user --force-reinstall`) y reubicando los archivos del proyecto. Debido a que el error de sincronización de VSCode persistió y para no comprometer los tiempos de entrega, se tomó la decisión técnica de migrar la ejecución del pipeline a la nube (Google Colab) para garantizar la generación correcta y a tiempo de los archivos `corpus_procesado.json`.