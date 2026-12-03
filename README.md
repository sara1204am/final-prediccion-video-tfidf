# Predicción a partir de video con TF-IDF

Adaptación de la Tarea Práctica 2: video → audio → transcripción (Whisper) → TF-IDF → regresión logística (sentimiento y aspecto). Además se lee el texto en pantalla con OCR.

## Ejecución

1. Instalar FFmpeg y añadirlo al PATH (Google Colab ya lo incluye).
2. Abrir `practica_video.ipynb` en Jupyter, VS Code o Google Colab.
3. Ejecutar todas las celdas. En Colab, subir `comentarios_cursos.txt` cuando se solicite.
4. La generación de voces (edge-tts) y la descarga de los modelos de Whisper y EasyOCR requieren internet.

MySQL es opcional: se configura con las variables `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, `MYSQL_PASSWORD` y `MYSQL_DATABASE` en un archivo `.env` (no se versiona). Sin servidor, el notebook trabaja en memoria.

Para probar videos propios, colocarlos en `videos_propios/`.
