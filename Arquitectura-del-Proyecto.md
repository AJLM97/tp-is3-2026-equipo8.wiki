# 🏗️ Arquitectura del Proyecto

Dado que los chats contienen datos sensibles, se garantiza la confidencialidad mediante la estrategia de **procesamiento efímero en memoria RAM** (*Privacy by Design*). No existe una capa de base de datos persistente, que almacene archivos subidos.

### 🔒 Flujo del archivo en Memoria (WBS 1.1.2)
1. El archivo (`.txt` o `.zip`) ingresa vía HTTP POST multipart al endpoint `/upload` de `routes.py`.
2. Se procesa directamente en la memoria RAM utilizando streams de bytes de Python (`io.BytesIO`).
3. Si es un `.zip`, `zipfile.ZipFile` lee el archivo binario en memoria, extrae el primer `.txt` interno y lo decodifica en `utf-8` ignorando caracteres corruptos (`errors="ignore"`).
4. El texto plano se envía al parser, se calculan las analíticas, se despacha el JSON de respuesta al frontend y el recolector de basura de Python **libera inmediatamente la memoria RAM**.

### 🧩 Capas del Backend
* **`routes.py`**: Controla el flujo del endpoint, la descompresión y el despacho de respuestas.
* **`schemas.py`**: Define los contratos de datos tipados mediante Pydantic v2 (con metadatos `Field` y ejemplos para Swagger).
* **`parser.py`**: Aísla la lógica de expresiones regulares (`re`).
* **`analytics.py`**: Ejecuta los algoritmos estadísticos optimizados.


[Regresar a 🏠 **[[Home]]**]