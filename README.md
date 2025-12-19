# LangChain

## Qué es LangChain?

- Framework para construir aplicaciones avanzadas de LLM.
- Permite integrar memoria, herramientas y agentes en una estructura modular.
- Facilita la creación de asistentes inteligentes personalizados y escalables.

## Qué es una LLM App?

- Software que utiliza LLM para realizar tareas específicas.
- Combina capacidades de IA con interfaces de usuario y lógicas de negocio

## Principales componentes de LangChain

### LLM Wrappers

Los "LLM Wrappers" son abstracciones que encapsulan la interacción con modelos de lenguaje de gran escala (LLMs), facilitando su integración y manejo dentro de aplicaciones más amplias.

Para modelos que usan texto plano como entrada y salida.

### Chat models (modelos de chat)

Un modelo de chat es un tipo especializado de modelo de lenguaje que procesa y responde a entradas en formato de mensajes de chat, en lugar de texto plano.

Para modelos que usan mensajes de chat como entrada y salida.

### Prompt Templates (Plantillas de Prompt)

Son recetas predefinidas que facilitan la generación de prompts para modelos de lenguaje.

Asegura que los prompts puedan ser utilizados de manera flexible y eficiente a través de diferentes modelos de lenguaje, maximizando la reusabilidad y minimizando la necesidad de rediseño constante.

### Retrieval comp. (componentes de recuperación)

Los componentes de recuperación en LangChain facilitan la interacción con datos específicos de la aplicación, permitiendo procesar y acceder a la información de manera eficiente y relevante.

Algunos ejemplos:
- Document loaders
- Text splitters
- Vectir stores

## Componentes clave

### Chains (cadenas)

Permiten secuenciar tareas y procesos en flujos de trabajo definidos.

Facilitan la interacción entre diferentes componentes y herramientas.

Optimizan el manejo de tareas complejas y multifacéticas. 

### Memory (memoria)

Mejora la capacidad del sistema para recordar interacciones previas.

Soporta la generación de respuestas más precisas y contextuales.

Crucial para aplicaciones con interacciones a largo plazo.

### Tools (herramientas)

Extiende las capacidades de los LLM con funciones específicas.

Incluye herramientas para búsqueda, análisis y más.

Integra APIs y servicios externos para funciones adicionales.

### Agents (agentes)

Los agentes son entidades de software autónomas que interactúan y responden dinámicamente con los usuarios y el entorno.

Capaces de realizar acciones independientes para alcanzar objetivos específicos basados en la observación del entorno y el análisis de datos.

Utilizan y orquestan "cadenas" para ejecutar lógicas de acción dirigidas a cumplir metas concretas.

Mantienen un contexto y memoria a lo largo de interacciones, permitiendo respuesta adaptativas a los cambios del entorno.

## Ecosistema LangChain

### LangGraph

Es una biblioteca diseñada para construir aplicaciones multi-actor y con estado utilizando modelos de lenguaje grandes (LLMs), basada en LangChain.

Extiende el LangChain Expression Language (LCEL) con la capacidad de coordinar múltiples cadenas o actores a través de múltiples etapas de computación de manera cíclica.

Orientado a facilitar el manejo de ciclos y tareas repetitivas dentro de las aplicaciones.

Ideal para implementar comportamientos de agentes inteligentes que requieren decisiones y acciones iterativas basadas en el análisis continuo y la entrada de datos en tiempo real.

### LangSmith

Es una plataforma unificada para depurar, probar y monitorear aplicaciones de modelos de lenguaje y agentes inteligentes.

Funciona en conjunto con LangChain, pero también puede operar de manera independiente.

Acelera el proceso de desarrollo y despliegue de aplicaciones LLM permitiendo pruebas y correcciones en tiempo real.



















## Limitaciones de los LLM

- Conocimiento desactualizado
- Incapacidad de realizar acciones interactivas
- Falta de contexto
- Alucinaciones
- Sesgo y discriminación
- Falta de transparencia

## Cómo mitigamos estas limitaciones?

### Retreival Augmentation (Aumento por recuperación)

Esta técnica accede a bases de conocimientos externas para complementar los datos de entrenamiento desactualizados de un LLM, o bien datos privados, proporcionando contexto externo y reduciendo el riesgo a alucinaciones.

### Chaining (Encadenamiento)

Esta técnica integra acciones como búsquedas y cálculos dentro del flujo de trabajo del LLM para permitir respuestas más dinámicas y basadas en datos reales.

### Prompt Engineering (Ingeniería de Prompts)

Involucra la creación cuidadosa de prompts, proporcionando contexto crítico que guía a respuestas apropiadas y relevantes.

### Monitoreo, filtrado y revisiones

Incluye la supervisión continua y efectiva fd elos problemas emergentes relacionados con los inputs y outputs de la aplicación para detectar y corregir problemas.

- **Filtros:** listas de bloqueos, clasificadores de sensibilidad y filtros de palabras prohibidas, para identificar automáticamente problemas.
- **Revisiones humanas:** proporcionan perspectivas sobre el comportamiento del modelo y la calidad de las respuestas.

### Memoria

Retiene el contexto de la conversación al persistir los datos y el contexto de la interacción a lo largo del tiempo, lo que mejora la coherencia y relevancia de las interacciones sucesivas.

### Fine-tuning (Ajuste fino)

Entrenamiento y ajuste del LLM con datos más apropiados para el dominio y principios de la aplicación, adaptando el comportamiento del modelo para su propósito específico.


