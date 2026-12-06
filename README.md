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

## Experiencia profesional e investigación

### [matematicas.cl](https://matematicas.cl/) · Desarrollo de software educativo y clases de física · 2023–2026

- Trabajo en una bolsa de empleo docente como plugin de **WordPress**. Implementé una API REST en **PHP**, autenticación JWT para colegios, moderación de avisos y datos estructurados para Google for Jobs. El proyecto incluye límites de solicitudes, cabeceras de seguridad y pruebas automatizadas en PHP y JavaScript.
- Automaticé la corrección de evaluaciones y el cálculo de indicadores de desempeño individuales y grupales. También desarrollé herramientas en **Python** alineadas con los Objetivos de Aprendizaje de matemáticas y trabajé con **Google Workspace**.
- Impartí clases de física y participé en el trabajo de SEO y en la redacción de artículos sobre IA.

### Inria Chile · Práctica profesional de verano · 2025

- Implementé un flujo de trabajo para preparar datos satelitales, entrenar modelos y comparar arquitecturas de aprendizaje automático en un caso de agricultura de precisión con series **Sentinel-2**. Trabajé con **Python**, **Google Earth Engine** y Scrum. La práctica dio origen a mi tesis.

### PUCV · Tesis de IA explicable para series temporales · 2026–2027

- Desarrollo un sistema para extraer relaciones candidatas entre variables a partir de lo que aprende un **transformer**, con el fin de acotar las hipótesis que se evalúan después.
- Uso series **Sentinel-2** de un viñedo como caso de estudio. Trabajo con **Google Earth Engine, PyTorch y CUDA**, registro los experimentos en **Weights & Biases** y documento el proceso en **Obsidian**.

## Proyectos destacados

### Mapa de errores M1

**En desarrollo.**

Herramienta para identificar qué confusión conceptual puede explicar una respuesta incorrecta en matemática. Afiné el modelo de embeddings `multilingual-e5-small` y lo evalué contra BM25 y el modelo base usando cinco particiones por pregunta. En ese conjunto, el **MAP@25 pasó de 0,061 a 0,208** frente a la referencia zero-shot.

El prototipo tiene una interfaz para estudiantes y docentes con **Angular, Ionic y TypeScript**, y un servicio **Express** con modelos de lenguaje para estructurar preguntas y redactar ejercicios de refuerzo. También implementé un verificador con **SymPy** para detectar alternativas duplicadas o equivalentes y comprobar la consistencia de las claves.

En un piloto con Eedi comparé una llamada directa, un agente que carga fichas por tema y un flujo con router y especialista. Revisé las trazas para identificar en qué casos el router dejaba la etiqueta correcta fuera del alcance del especialista. [Código y evaluación](https://github.com/PatricioFigueroa/mapa-errores-m1) · [Informe del piloto](https://github.com/PatricioFigueroa/mapa-errores-m1/blob/main/docs/results/bench-piloto.md)

### Aula Matemática

Buscador de actividades para docentes de 7.º básico, con un piloto de proporcionalidad directa. La API recupera actividades con embeddings **E5 y ChromaDB**. Un flujo con **LangChain, LangGraph y Groq** selecciona una actividad y verifica que la evidencia provenga de la ficha original. Construí la API con **FastAPI** y la interfaz con **React y TypeScript**.

En la evaluación local del recuperador, una actividad aceptada apareció entre los tres primeros resultados en **23 de 24 consultas evaluables**. [Ver código y metodología](https://github.com/PatricioFigueroa/aula-matematica)

### Caudal del Aconcagua

Tablero para comparar pronósticos de **7 a 360 días** con el caudal observado en Chacabuquito. Evalué **TimesFM 2.5**, un modelo local de **gradient boosting** y referencias como persistencia y mediana estacional. En los cortes evaluados, el modelo local obtuvo un MAE de **4,53 m³/s** en el día 7 y **5,02 m³/s** en el día 14. A 360 días, la mediana estacional obtuvo el menor MAE para la trayectoria completa.

**Python, pandas, scikit-learn, Streamlit, Plotly y GitHub Pages.** [Probar el tablero](https://patriciofigueroa.github.io/aconcagua-caudal/) · [Ver código y resultados](https://github.com/PatricioFigueroa/aconcagua-caudal)

### Optimizador de horarios escolares

Demo que asigna sesiones a bloques y salas con disponibilidad, incompatibilidades y preferencias. Compara un constructivo, primera mejora, recocido simulado y una búsqueda híbrida con propagación, retroceso acotado y reparación. En la validación con instancias saturadas, el recocido original encontró horarios factibles en **3 de 24** casos y el híbrido en **24 de 24**. El híbrido también igualó los cuatro óptimos certificados con CP-SAT.

**Python, Pyodide, Web Worker y GitHub Pages.** [Probar la demo](https://patriciofigueroa.github.io/optimizador-horarios/) · [Ver código y evaluación](https://github.com/PatricioFigueroa/optimizador-horarios)

## Otros repositorios públicos

| Proyecto | Qué desarrollé o exploré |
| --- | --- |
| [Agente de cobranza](https://github.com/PatricioFigueroa/agente-cobranza) | Prototipo con datos ficticios para consultar saldos y derivar casos a un ejecutivo. Valida que los montos de la respuesta provengan de los registros o de las herramientas usadas. **FastAPI, PostgreSQL, Vue y TypeScript**. |
| [BlockBreaker](https://github.com/PatricioFigueroa/Proyecto-juego-grupo-11-BlockBreaker) | Videojuego grupal de ruptura de bloques en **Java y LibGDX**, con niveles, colisiones, poderes y pantallas de juego. |
| [Gestor de inventario](https://github.com/PatricioFigueroa/Proyecto-v0.1) | Proyecto grupal en **C** para gestionar productos, ventas y existencias, con tablas hash, listas, heaps y archivos CSV. |
| [Gestor de perfiles de jugadores](https://github.com/PatricioFigueroa/Tarea-de-estructura-parte-2) | Ejercicio en **C** para administrar jugadores e ítems con tablas hash, listas y pilas. |
| [Métodos numéricos](https://github.com/PatricioFigueroa/Informe-metodo-numerico) | Cuaderno de **Jupyter/Colab** con implementación de regresión lineal y cálculo de métricas de ajuste en **Python, NumPy y Matplotlib**. |

## Repositorios privados y colaboraciones sin enlace

- **Estación de Monitoreo Ambiental (EMA) · PUCV, 2026.** Trabajé en una app móvil para configurar y monitorear una estación basada en **ESP32**. Usé **React Native y Expo**, con **Android Studio y Xcode** como entornos de desarrollo. La app se comunica por **Bluetooth de baja energía (BLE)** y **Wi‑Fi**.
- **ChileAtiende RAG.** Proyecto grupal para consultar fichas de trámites chilenos. Trabajé en un flujo que combina búsqueda semántica, enrutamiento con **LangGraph** y respuestas respaldadas por las fichas recuperadas.
- **Chatbot tutor de ciberseguridad.** Colaboré en un prototipo educativo con **Python, FastAPI, React y Vite**. Mi aporte se centró en el componente **RAG** para recuperar material de apoyo durante la conversación.
- **Software para docentes.** Además de la bolsa de empleo, trabajé en un prototipo de registro web con **Angular, Ionic, TypeScript y Express**.
- **Arquitectura y automatización.** Colaboré en documentación de arquitectura, revisión de requisitos y automatización de flujos de trabajo para proyectos académicos, con **Python, PowerShell, Git, LaTeX y Obsidian**.
- **Prototipos de machine learning.** Experimenté con recuperación semántica y evaluación de modelos para tareas educativas, usando **Python, PyTorch y sentence-transformers**.

## Formación complementaria y reconocimientos

- **Inglés B2.** Diagnóstico PUCV/Cambridge (2022) y exención de las asignaturas de inglés de la PUCV.
- **Cursos y talleres.** Segunda Escuela de Invierno de Ingeniería Matemática, Universidad de Valparaíso (2021). Taller de Razonamiento Matemático, Pontificia Universidad Católica de Chile (2019–2020).
- **Reconocimientos.** PUCV, mejor rendimiento académico entre los ingresados en 2022 (2023). Medalla de bronce en el XVIII Campeonato Escolar de Matemáticas (CMAT, 2020).

## Tecnologías complementarias

- **Lenguajes y plataformas.** Python, JavaScript, PHP, Java, C, C++, SQL, React Native y WordPress.
- **Análisis y experimentación.** pandas, NumPy, scikit-learn, SHAP, Plotly, ggplot2 y Jupyter.
- **Colaboración y documentación.** Git, GitHub, Scrum, Kanban, Jira, ClickUp, Slack y LaTeX.
