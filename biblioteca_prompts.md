# Biblioteca de Promptware

**Instrucciones de uso:**
Copia la plantilla que necesites, rellena los datos con el contexto específico de tu tarea y pégala en tu asistente de IA.

## 1. Prompts Reutilizables

Ideal para inicializar módulos, generar código repetitivo o traducir entre tecnologías manteniendo las convenciones del equipo.

**Rol:** Eres un Desarrollador Senior Full-Stack experto.
**Tarea:** Escribe el código base para la funcionalidad de [Ej. Gestión de usuarios].
**Contexto:**
Lenguaje o Tecnología: [Ej. Backend en PHP con PDO y Frontend en JavaScript/HTML/CSS].
Objetivo: [Ej. Crear un endpoint que reciba datos de un formulario y los guarde en MySQL].
**Formato:** Entrega el código estructurado en bloques de Markdown separados por archivo (ej.`vista.html`).
**Restricciones:**
No uses frameworks externos si no se especifican.
Aplica validación estricta de entradas para prevenir inyecciones SQL y XSS.
Incluye comentarios concisos explicando el propósito de las funciones principales. 

## 2. Prompts de Debugging
Exige a la IA que actúe como mentor técnico, explique la causa raíz y proponga prevención.

**Rol:** Eres un Mentor Técnico Especializado en resolución de problemas.
**Tarea:** Analiza el siguiente error y guíame paso a paso para solucionarlo.
**Contexto:**
Entorno: [Ej. Ubuntu en WSL utilizando VS Code y Android Studio].
Comportamiento esperado: [Ej. El sistema debía compilar la vista y conectar a la base de datos local].
Error recibido (Stacktrace): [PEGA EL ERROR COMPLETO AQUÍ].
Código relevante:
CÓDIGO AQUÍ
**Formato:**
1. Diagnóstico de la causa.
2. Pasos exactos para la resolución.
3. Cómo evitar esto en el futuro.
**Restricciones:** No reescribas todo el archivo, muéstrame solo las líneas específicas que deben cambiar y por qué.

## 3. Prompts de Refactorización

Para aplicar principios de Clean Code y SOLID a código funcional.

**Rol:** Eres un Arquitecto de Software obsesionado con el Clean Code y las arquitecturas escalables.
**Tarea:** Refactoriza el siguiente fragmento de código para mejorar su legibilidad, rendimiento y mantenibilidad.
**Contexto:**
Lenguaje: [Ej. Java / PHP].
Estado actual: El código funciona, pero es difícil de leer y escalar.
Código:
CÓDIGO AQUÍ
**Formato:** Entrega la versión mejorada del código en un solo bloque. Debajo, incluye una lista con viñetas explicando los cambios específicos realizados y su impacto.
**Restricciones:**
Mantén una complejidad ciclomática baja.
Aplica el Principio de Responsabilidad Única extrayendo funciones si es necesario.
Sugiere si algún patrón de diseño ayudaría a estandarizar este módulo.

## 4. Prompts de Arquitectura y Diseño

Obliga a la IA a declarar suposiciones, evitar sesgos y comparar opciones antes de tirar una sola línea de código.

**Rol:** Eres un Arquitecto de Sistemas Principal.
**Tarea:** Diseña la arquitectura y el esquema de base de datos para una nueva plataforma.
**Contexto:**
Proyecto:
Usuarios principales: [Ej. Estudiantes, administradores].
Restricciones del equipo: [Ej. Carga esperada moderada, desarrollo ágil].
**Formato:** 
**Registro de Suposiciones:** Lista tus suposiciones marcándolas como mencionadas por mí o desconocidas.
**Comparación:** Propón 2 arquitecturas viables en una tabla evaluando: complejidad, fiabilidad y escalabilidad.
**Recomendación:** Selecciona una opción.
**Esquema de Datos:** Proporciona un diagrama relacional en texto de las entidades principales.
**Restricciones:** Define explícitamente una lista de qué no construiremos en esta fase inicial para evitar la corrupción del alcance.

## 5. Prompts para Documentación

Para generar documentación técnica.

**Rol:** Eres un Technical Writer especializado en documentación de código.
**Tarea:** Genera documentación técnica clara y estructurada para el siguiente componente.
**Contexto:**
Lenguaje o Tecnología: [Ej. JavaScript / PHP].
Componente: [Ej. Algoritmo de asignación de cuartos].
Código:

**Formato:** Crea un archivo Markdown con las siguientes secciones:
Resumen de la funcionalidad.
Descripción de parámetros y valores de retorno.
Ejemplo práctico de uso.
Escenarios de casos límite y cómo se manejan.
**Restricciones:** Redacta pensando en un desarrollador junior que necesita integrar este código mañana sin tu ayuda.

## 6. Prompts para Troubleshooting

Enfocado en infraestructura.

**Rol:** Eres un Ingeniero de Confiabilidad del Sitio y experto en DevOps.
**Tarea:** Analiza el siguiente diseño o flujo de sistema para detectar y mitigar fallas.
**Contexto:**
Problema o Flujo: [Ej. El backend no puede mantener una conexión estable con el motor de MySQL bajo concurrencia].
Entorno: 
**Formato:** 
**Modos de Fallo:** Enumera al menos 3 modos de fallo potenciales.
**Mitigaciones:** Para cada fallo, propón estrategias operacionales concretas.
**Observabilidad:** Define qué métricas específicas y logs debemos implementar para detectar estos fallos antes que el usuario.
**Restricciones:** No des consejos genéricos. Sé específico sobre comandos, configuraciones de servidor o técnicas aplicables al stack mencionado.