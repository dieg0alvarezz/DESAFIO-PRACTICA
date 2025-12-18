# DESAFIO-PRACTICA
📖 Asistente-de-Lectura-IA — DESAFÍO TÉCNICO
📝 Resumen del Proyecto
Este sistema de Inteligencia Artificial permite "conversar" con archivos PDF. A diferencia de una búsqueda de palabras común, este algoritmo entiende el significado de tus preguntas y extrae las respuestas exactas del libro, garantizando que la IA no invente información y se mantenga fiel al texto original.

🚀 ¿Cómo funciona el algoritmo? (Las 3 Fases)
El proceso sigue la arquitectura RAG (Generación Aumentada por Recuperación), dividida en tres etapas:

Fase 1: Fragmentación (Chunking) ✂️

El PDF se procesa y se divide en bloques pequeños de texto. Esto permite que la IA maneje la información de forma más eficiente sin saturar su memoria.

Fase 2: Búsqueda Semántica (Embeddings) 🔍

Cada fragmento se convierte en un vector (un código numérico que representa su significado). Mediante la Similitud de Coseno, el sistema encuentra los 2 fragmentos que mejor responden a la pregunta del usuario.

Fase 3: Generación de Respuesta (IA) 🤖

Los fragmentos seleccionados se envían al modelo Llama-3.3-70b mediante Groq. La IA lee esos pedazos y redacta una respuesta clara y técnica.

🛠️ Tecnologías
Python: El cerebro detrás de todo el procesamiento de datos.

Groq API: Proporciona la velocidad necesaria para que la IA responda en milisegundos.

Sentence-Transformers: Permite que la computadora "entienda" el significado del lenguaje humano.

Google Colab: Plataforma donde se aloja y ejecuta el código.

📋 Pasos para ocuparlo

Configurar Colab: Abre el archivo .ipynb en Google Colab.

Instalar Librerías: Ejecuta la celda inicial con pip install requests sentence-transformers PyPDF2.

Cargar PDF: Sube el archivo que deseas analizar a la carpeta de archivos de Colab.

Preguntar: Escribe tu duda en la variable query_usuario y ejecuta las celdas para recibir la respuesta.
