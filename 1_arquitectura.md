Investigación

1. Arquitectura y funcionamiento de asistentes IA

*   **Cómo funciona el contexto de conversación**
    El contexto no es un simple envío estático de texto, sino un ecosistema dinámico gestionado por el Coding Harness (arnés de codificación). Antes de que tu petición llegue a la IA, el arnés realiza un ensamblaje del prompt que integra las instrucciones del sistema, el historial de conversación, la estructura del espacio de trabajo y los resultados de herramientas previamente ejecutadas. Este contexto se actualiza mediante un bucle agéntico iterativo "pensar → actuar → observar → pensar de nuevo" en cada ronda o interacción, el contexto se reconstruye por completo para garantizar que el modelo siempre evalúe el estado más reciente de tu código.

*   **Límites de memoria/contexto**
    Los modelos operan bajo un límite estricto de información que pueden procesar simultáneamente, conocido como ventana de contexto. Por diseño, estos sistemas son sin estado y no tienen memoria a largo plazo la información se procesa mediante tokens (donde 1 token equivale aproximadamente a 4 caracteres).
    Las capacidades varían drásticamente según la arquitectura: Claude 3.5 Sonnet lidera con una capacidad masiva de 200.000 tokens permitiéndo ingerir repositorios enteros mientras que GPT-4o maneja 128.000 tokens para herramientas locales como Copilot CLI usando Ollama el límite operativo suele estar entre 8.000 y 64.000 tokens debido a las restricciones físicas de la memoria VRAM del hardware si se excede este tope, la memoria colapsa.
    Además, trabajar con grandes volúmenes de datos introduce el fenómeno Perdido en el Medio los modelos recuerdan casi a la perfección las instrucciones ubicadas al principio y al final del prompt pero la información central tiende a ser ignorada o recuperada con muy baja precisión.
    Para evitar que la memoria colapse y gestionar los altos costos de latencia el arnés emplea técnicas estrictas de gestión para enviar solo los datos más relevantes a la IA:
    RAG (Generación Aumentada por Recuperación): Busca e inyecta únicamente los fragmentos de código semánticamente relevantes al problema actual.
    Filtrado quirúrgico: Elimina espacios en blanco, comentarios innecesarios o archivos obsoletos para ahorrar tokens.
    Compresión de historial: Comprime las interacciones previas de la conversación en resúmenes compactos para mantener el contexto limpio y eficiente.

*   **Diferencias entre modelos**
    Las arquitecturas actuales presentan especializaciones muy marcadas para interactuar con tu código:
    Claude (ej. 3.5 Sonnet/Opus): Se especializa en el manejo de contextos masivos y el razonamiento lógico profundo siendo el favorito para trabajos agénticos y refactorizaciones de múltiples archivos utiliza la herramienta `replace_string_in_file` para editar tu código.
    Familia GPT (ej. GPT-4o): Sacrifica volumen de contexto por la velocidad de generación pura 100 tokens por segundo y posee un entendimiento multimodal superior útil para depurar interfaces visuales modifica archivos utilizando la herramienta `apply_patch`.
    Gemini (ej. 3.1 Pro): Actúa como un investigador técnico excepcional para bucles de edición y prueba pero tiene la peculiaridad de narrar lo que piensa hacer esto obliga al arnés a inyectarle instrucciones estrictas para forzarlo a usar herramientas reales en lugar de solo generar texto.

*   **Precisión variable de respuestas**
    La exactitud de la IA fluctúa fuertemente dependiendo de la complejidad de la tarea y el conocimiento global del proyecto por ejemplo, Claude 3.5 exhibe una precisión superior en desafíos de razonamiento espacial o acertijos de código, mientras que GPT-4o suele ser más certero en generar funciones completas para interfaces de usuario además la precisión depende críticamente de la capacidad de indexación del editor: las herramientas que logran escanear semánticamente todo el repositorio proveen respuestas mucho más precisas en arquitecturas complejas como TypeScript modular que aquellas que solo se basan en el archivo abierto actual.

*   **Alucinaciones técnicas**
    Las alucinaciones técnicas suceden cuando la IA inventa soluciones, sugiere fragmentos de código inexistentes o proporciona comandos que no son válidos dentro de la arquitectura específica de tu proyecto surgen principalmente por la falta de un entendimiento arquitectónico global la frecuencia de estos errores varía drásticamente según el modelo intentar resolver problemas arquitectónicos con un modelo básico disparará la probabilidad de alucinaciones por lo que la principal estrategia de mitigación es seleccionar proactivamente Modelos Avanzados diseñados para minimizar este fenómeno en tareas complejas.

*   **Limitaciones de generación de código**
    La inteligencia artificial enfrenta varias barreras críticas:
    Incapacidad de ejecución directa: Los modelos solo pueden generar texto dependen de manera absoluta de que el arnés del editor traduzca y ejecute físicamente sus intenciones como modificar archivos o correr tests.
    Vulnerabilidades y código obsoleto: La IA puede sugerir soluciones ineficientes o que ignoran las mejores prácticas de seguridad actualizadas introduciendo brechas en tu sistema.
    Falta de originalidad: Al estar basados en patrones sus sugerencias carecen de innovación real para resolver lógicas de negocio complejas lo que hace que la revisión humana exhaustiva sea un imperativo ineludible antes de llevar código a producción.

*   **Comportamiento de modelos rápidos vs modelos avanzados**
    La industria segmenta a los asistentes en dos grupos funcionales:
    Modelos Rápidos (ej. Haiku 4.5, Gemini Flash, GPT-5 mini): Optimizados para la velocidad y la agilidad son perfectos para autocompletado en línea prototipado ligero y preguntas de sintaxis sin embargo colapsarán y alucinarán si se les exige resolver problemas que requieren largas cadenas lógicas paso a paso.
    Modelos Avanzados (ej. Claude Opus 4.7, GPT-5.5, Gemini 3.1 Pro): Diseñados explícitamente para el razonamiento profundo la resolución multietapa y el análisis a nivel de arquitectura son más lentos pero indispensables para refactorizar bases de código grandes e interconectadas de manera segura.