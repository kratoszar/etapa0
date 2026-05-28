3. Uso estratégico de modelos

**Cuándo utilizar modelos rápidos**
Los modelos rápidos, como Claude Haiku 4.5, Gemini 3 Flash, y GPT-5 mini, están estrictamente optimizados para priorizar la velocidad y la capacidad de respuesta. 
Casos de uso ideales: Utilízalos para autocompletado de código mientras escribes, ayuda de sintaxis, creación de prototipos ligeros y edición de funciones pequeñas. 
En VS Code Con la extensión nativa y gratuita de GitHub Copilot (Copilot Free) se tiene acceso a modelos rápidos como GPT-4o mini y Claude Haiku. Dado que tienen un límite de 2.000 autocompletados y 50 mensajes de chat al mes, debes reservar estos modelos para el trabajo continuo de escritura. Como colapsarán si les pides cadenas largas de razonamiento o refactorizaciones complejas, usarlos para tareas pesadas solo desperdiciará tu cuota gratuita generando alucinaciones.

**Cuándo utilizar modelos avanzados**
Los modelos avanzados, como Claude Opus 4.7, GPT-5.5 y Gemini 3.1 Pro, están calibrados para el razonamiento profundo, la depuración compleja y la resolución multietapa.
Casos de uso ideales: Úsados cuando se necesite planificar características a través de diferentes capas, analizar código a nivel de arquitectura o realizar refactorizaciones masivas en múltiples archivos.
En VS Code Aunque estos modelos suelen estar en planes de pago (como Copilot Pro+), puedes acceder a ellos gratis. Puedes instalar la extensión Roo Code en VS Code y conectarla a la API gratuita de Google Gemini (obtenida desde Google AI Studio) para usar Gemini 2.5 Pro sin costo resérvalos exclusivamente para cuando tu proyecto exija tomar decisiones estructurales, ya que el uso de estas APIs gratuitas tiene límites diarios.

**Cuándo resumir contexto**
En VS Code, el Coding Harness gestiona y comprime automáticamente el historial de interacciones pasadas en un resumen compacto cuando el prompt amenaza con alcanzar el límite de la ventana de contexto para evitar que la IA colapse.
En VS Code Para no desperdiciar los recursos limitados de tus herramientas gratuitas, debes hacer un filtrado manual. En lugar de enviar todo tu repositorio, usa comandos como `@workspace` para que el sistema escanee el índice local y seleccione quirúrgicamente solo los fragmentos y archivos más relevantes. Además, el arnés de VS Code empaqueta automáticamente los "editores abiertos". Cierra las pestañas de los archivos que no estés usando de lo contrario, enviarás código basura, agotarás tu cuota gratuita más rápido y podrías romper la experiencia de modelos locales que requieren configuraciones de memoria más ajustadas, como el mínimo de 64.000 tokens en Ollama.

**Cuándo iniciar nuevas conversaciones**
Debes iniciar un nuevo chat cada vez que cambies de tarea, resuelvas un problema específico o cambies de módulo en tu proyecto.
En VS Code El bucle agéntico pensar → actuar → observar reensambla y reenvía todo el historial en cada ronda. Mantener una sola conversación para todo tu día de trabajo acumula tokens innecesarios, lo que fulminará rápidamente tus 50 mensajes de Copilot Free o los límites de tu API de Gemini. Además, modelos muy potentes como Gemini son extremadamente sensibles al historial y pueden "romperse" si leen llamadas a herramientas huérfanas de tareas pasadas. Limpiar el chat reinicia el entorno y protege tu cuota.

**Cómo optimizar el consumo de uso disponible**
Para tener una experiencia profesional en VS Code con coste cero, la mejor estrategia es adoptar un stack Híbrido de extensiones, diversificando el consumo para no depender de un solo límite gratuito:
1.Copilot Free para lo esencial: Usa los 2.000 autocompletados mensuales para tareas que se benefician de la integración profunda del ecosistema GitHub.
2.Codeium como tu caballo de batalla: Instala la extensión Codeium es ideal para absorber todo el peso del autocompletado diario sin preocuparte por cuotas.
3.Gemini Code Assist para volumen: Si necesitas chatear constantemente con la IA, instala esta extensión oficial de Google. Te ofrece un límite masivo de 6.000 operaciones de código y 240 chats diarios a coste cero dentro de VS Code.
4.Ollama + Cline/Continue para uso ilimitado: Si tienes hardware decente, instala la extensión Cline o Continue y conéctalas a Ollama esto permite descargar modelos de código abierto y ejecutarlos en tu propia máquina no tiene límites de tokens, facturación ni cuotas mensuales.
