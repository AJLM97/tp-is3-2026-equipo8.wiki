# 📋 Módulo Parser

El componente `backend/app/parser.py` cubre el paquete de trabajo **WBS 1.1.3**. Transforma strings masivos de texto desestructurado en una lista uniforme de diccionarios de Python (`parsed_messages`) con campos `date`, `hour`, `user` y `message`.

## 🔬 Soporte Multiformato (Las 4 Expresiones Regulares)

El sistema evalúa secuencialmente cada línea del chat utilizando cuatro patrones lógicos independientes para mitigar las variaciones entre sistemas operativos (Android/iOS) y regiones temporales:

1. **`REGEX_VIEJO`**: Formato Android clásico (`31/3/2026 18:11 - Usuario:`).
2. **`REGEX_NUEVO`**: Formato moderno de iOS con corchetes y segundos (`[31/3/26, 18:11:22] Usuario:`).
3. **`REGEX_NUEVO_COMA`**: Formato Android de 12 horas (`31/3/2026, 6:11 p. m. - Usuario:`). Soporta el espacio de no ruptura `\u202f`.
4. **`REGEX_NUEVO_24H`**: Formato Android moderno de 24 horas (`9/6/2026, 04:21 - Usuario:`).

## ↩️ Gestión de Mensajes Multilínea

Para procesar textos largos con saltos de línea (`\n`) sin romper la estructura de datos, la función `process_chat` implementa una máquina de estados:
* Si la línea **coincide** con una expresión regular, guarda el mensaje anterior e inicializa uno nuevo dividiendo el string por el token `: `. Si no encuentra el token, asigna el usuario `"Sistema"`.
* Si la línea **no coincide**, el algoritmo detecta que es la continuación de un texto largo y concatena el string de forma limpia al campo `"message"` del mensaje actual (`current_message["message"] += " " + line.strip()`).

[Regresar a 🏠 **[[Home]]**]