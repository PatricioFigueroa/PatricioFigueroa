# Patricio Figueroa Gallardo

![Machine learning e ingeniería de software. Ilustración de series temporales.](assets/profile-banner.png)

**Machine learning · IA aplicada · Desarrollo full stack**  
Quinto año de Ingeniería Civil Informática, PUCV · Región de Valparaíso, Chile

Desarrollo modelos y aplicaciones para problemas de educación, series temporales y teledetección. Mi trabajo abarca la preparación de datos, el entrenamiento y la evaluación de modelos, y el desarrollo de interfaces para usar los resultados.

La PUCV me reconoció como **mejor estudiante de Ingeniería Civil Informática de la cohorte 2022**.  
Estoy disponible para práctica **de enero a inicios de marzo de 2027**.

[LinkedIn](https://www.linkedin.com/in/patricio-figueroa-gallardo-6a866133a) · [Repositorios públicos](https://github.com/PatricioFigueroa?tab=repositories) · [Demo de pronóstico](https://patriciofigueroa.github.io/aconcagua-caudal/)

## Áreas de trabajo

| Área | Experiencia aplicada |
| --- | --- |
| **Deep learning y series temporales** | He trabajado con **RNN, LSTM, transformers convolucionales (ConvTransformer)** y modelos preentrenados como TimesFM. Entreno modelos con **PyTorch y CUDA** y los comparo con métodos de referencia usando particiones acordes al problema. |
| **Modelos de lenguaje y ajuste fino** | He trabajado en el **ajuste fino y la ejecución local de Qwen**, y afiné **multilingual-e5-small** para recuperación semántica. Trabajo con **Ollama** para inferencia local y con **sentence-transformers** para entrenamiento y evaluación de embeddings. |
| **RAG y flujos agénticos** | Construyo flujos con **LangChain, LangGraph y ChromaDB** que recuperan información, enrutan consultas y verifican que la respuesta tenga respaldo en las fuentes. He usado **Ragas** en evaluación de sistemas RAG. |
| **Teledetección e IA explicable** | Preparo series **Sentinel-2** con **Google Earth Engine** y trabajo en la interpretación de relaciones entre variables en modelos temporales. Registro experimentos con **Weights & Biases**. |
| **Ingeniería de software** | Desarrollo APIs REST, interfaces web y pruebas automatizadas. Mis principales herramientas son **Python, TypeScript, FastAPI, Express, React, Angular e Ionic**. |

## Proyectos destacados

### Mapa de errores M1

**En desarrollo.**

Herramienta para identificar qué confusión conceptual puede explicar una respuesta incorrecta en matemática. Afiné el modelo de embeddings `multilingual-e5-small` y lo evalué contra BM25 y el modelo base usando cinco particiones por pregunta. En ese conjunto, el **MAP@25 pasó de 0,061 a 0,208** frente a la referencia zero-shot.

También desarrollé una interfaz con **Angular, Ionic y TypeScript** y un servicio con **Express y LLM** para estructurar preguntas y generar ejercicios de refuerzo. [Ver código y evaluación](https://github.com/PatricioFigueroa/mapa-errores-m1)

### Aula Matemática

Buscador de actividades para docentes de 7.º básico, con un piloto de proporcionalidad directa. La API recupera actividades con embeddings **E5 y ChromaDB**. Un flujo con **LangChain, LangGraph y Groq** selecciona una actividad y verifica que la evidencia provenga de la ficha original. Construí la API con **FastAPI** y la interfaz con **React y TypeScript**.

En la evaluación local del recuperador, una actividad aceptada apareció entre los tres primeros resultados en **23 de 24 consultas evaluables**. [Ver código y metodología](https://github.com/PatricioFigueroa/aula-matematica)

### Caudal del Aconcagua

Tablero para comparar pronósticos de **7 a 360 días** con el caudal observado en Chacabuquito. Evalué **TimesFM 2.5**, un modelo local de **gradient boosting** y referencias como persistencia y mediana estacional. En los cortes evaluados, el modelo local obtuvo un MAE de **4,53 m³/s** en el día 7 y **5,02 m³/s** en el día 14. A 360 días, la mediana estacional obtuvo el menor MAE para la trayectoria completa.

**Python, pandas, scikit-learn, Streamlit, Plotly y GitHub Pages.** [Probar el tablero](https://patriciofigueroa.github.io/aconcagua-caudal/) · [Ver código y resultados](https://github.com/PatricioFigueroa/aconcagua-caudal)

### Optimizador de horarios escolares

Demo que asigna sesiones a bloques y salas con disponibilidad, incompatibilidades y preferencias. Compara un constructivo, primera mejora, recocido simulado y una búsqueda híbrida con propagación, retroceso acotado y reparación. En la validación con instancias saturadas, el recocido original encontró horarios factibles en **3 de 24** casos y el híbrido en **24 de 24**. El híbrido también igualó los cuatro óptimos certificados con CP-SAT.

**Python, Pyodide, Web Worker y GitHub Pages.** [Probar la demo](https://patriciofigueroa.github.io/optimizador-horarios/) · [Ver código y evaluación](https://github.com/PatricioFigueroa/optimizador-horarios)

## Experiencia e investigación

- **Inria Chile · Práctica profesional, 2025.** Construí pipelines de datos para agricultura de precisión, desde la preparación de series satelitales hasta la comparación de arquitecturas de machine learning. Trabajé con **Python, Sentinel-2 y Google Earth Engine**, en un equipo con Scrum. El trabajo dio origen a mi tesis.
- **Tesis de IA explicable para series temporales · PUCV.** Desarrollo un framework para interpretar relaciones entre variables que aprende un transformer. Entreno con series satelitales para un caso agrícola usando **PyTorch, CUDA y Google Earth Engine**, y registro experimentos en **Weights & Biases**.
- **matematicas.cl · Desarrollo de software educativo y docencia, desde 2023.** Desarrollo herramientas para docentes y automaticé la corrección de evaluaciones y el cálculo de indicadores individuales y grupales. He trabajado con **Python, PHP, WordPress y Google Workspace**. [matematicas.cl](https://matematicas.cl/)

## Otros repositorios públicos

| Proyecto | Qué desarrollé o exploré |
| --- | --- |
| [ChileAtiende RAG](https://github.com/PatricioFigueroa/Chile-Atiende-RAG) | Proyecto grupal de búsqueda semántica y respuestas con fuentes sobre trámites chilenos, con enrutamiento en LangGraph. Este repositorio contiene solo el corpus: fichas de trámites de ChileAtiende en PDF. |
| [BlockBreaker](https://github.com/PatricioFigueroa/Proyecto-juego-grupo-11-BlockBreaker) | Videojuego grupal de ruptura de bloques en **Java y LibGDX**, con niveles, colisiones, poderes y pantallas de juego. |
| [Gestor de inventario](https://github.com/PatricioFigueroa/Proyecto-v0.1) | Proyecto grupal en **C** para gestionar productos, ventas y existencias, con tablas hash, listas, heaps y archivos CSV. |
| [Gestor de perfiles de jugadores](https://github.com/PatricioFigueroa/Tarea-de-estructura-parte-2) | Ejercicio en **C** para administrar jugadores e ítems con tablas hash, listas y pilas. |
| [Métodos numéricos](https://github.com/PatricioFigueroa/Informe-metodo-numerico) | Cuaderno de **Jupyter/Colab** con implementación de regresión lineal y cálculo de métricas de ajuste en **Python, NumPy y Matplotlib**. |

## Trabajo en repositorios privados

- **Software para docentes.** Desarrollé una bolsa de empleo con moderación, API REST, autenticación JWT y pruebas en **PHP, WordPress y Google Sheets**. También trabajé en un prototipo de registro web con **Angular, Ionic, TypeScript y Express**.
- **Arquitectura y automatización.** Colaboré en documentación de arquitectura, revisión de requisitos y automatización de flujos de trabajo para proyectos académicos, con **Python, PowerShell, Git, LaTeX y Obsidian**.
- **Prototipos de machine learning.** Experimenté con recuperación semántica y evaluación de modelos para tareas educativas, usando **Python, PyTorch y sentence-transformers**.

## Tecnologías complementarias

- **Lenguajes y plataformas.** Python, JavaScript, PHP, Java, C, C++, SQL, React Native y WordPress.
- **Análisis y experimentación.** pandas, NumPy, scikit-learn, SHAP, Plotly, ggplot2 y Jupyter.
- **Colaboración y documentación.** Git, GitHub, Scrum, Kanban, Jira, ClickUp, Slack y LaTeX. Inglés B2.
