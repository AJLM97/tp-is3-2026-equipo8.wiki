# 📊 Módulo Estadístico y Visualizaciones

El archivo `backend/app/analytics.py` extrae las métricas del negocio y modela las estructuras nativas de datos necesarias para alimentar los componentes gráficos del cliente (`Recharts` y `Chart.js`).

## 🧹 Filtro de Texto y Exclusión Multimedia (WBS 2.2.1)

Para limpiar el ruido del chat antes de procesar las métricas de palabras, se ejecuta tres etapas de filtrado secuencial:

* **Multimedia:** Detecta y descarta las líneas con marcas de control `<multimedia omitido>` o `<media omitted>`.
* **URLs:** Remueve hipervínculos utilizando la expresión regular `re.sub(r'http\S+|www\S+', '', texto)`.
* **Stop Words:** Tokeniza el string en palabras y las contrasta contra un set hash de `STOP_WORDS` de alta velocidad de búsqueda $O(1)$ para eliminar artículos, preposiciones y pronombres. Excluye palabras menores a 3 caracteres.

## 🔣 Unificación Unicode de Emojis (WBS 2.2.2)
Debido a que consideramos que podrían provocar desvíos estadísticos, se tuvo en cuenta los modificadores de tono de piel en Unicode (escala Fitzpatrick, rangos `\U0001f3fb` a `\U0001f3ff`) para realizar una unificación.
* La función `obtener_top_emojis` usa `emoji.emoji_list(texto)` para extraer todos los caracteres gráficos.
*  y se aplica `re.sub(r'[\U0001f3fb-\U0001f3ff]', '', e["emoji"])` para remover los modificadores de piel, unificando todas las variantes a su emoji base con tono neutro (amarillo) antes del conteo con `Counter`.

## 📈 Optimización de Distribución por Horas (WBS 2.2.3)
Para la funcionalidad del gráfico de densidad horaria del frontend sin que el rendimiento del servidor se vea afectado, la función `hour_buckets` evita agrupamientos pesados usando un **vector estático indexado**:
```python
buckets = [0] * 24
```

El algoritmo recorre la lista de mensajes de forma lineal $O(N)$. Durante la iteración, extrae la porción entera de la hora del mensaje y realiza un incremento directo sobre el índice correspondiente del vector: `(buckets[h] += 1)`. Esto despacha una lista nativa optimizada que el frontend renderiza de forma directa.

[Regresar al 🏠 [[Home]]]