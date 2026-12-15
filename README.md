# Patricio Figueroa Gallardo

![Machine learning e ingeniería de software. Ilustración de series temporales.](assets/profile-banner.png)

**Machine learning · IA aplicada · Desarrollo full stack**  
Quinto año de Ingeniería Civil Informática, PUCV · Región de Valparaíso, Chile

Desarrollo modelos y aplicaciones para problemas de educación, series temporales y teledetección. Mi trabajo abarca la preparación de datos, el entrenamiento y la evaluación de modelos, y el desarrollo de interfaces para usar los resultados.

La PUCV me reconoció como **mejor estudiante de Ingeniería Civil Informática de la cohorte 2022**.  
Estoy disponible para práctica **de enero a inicios de marzo de 2027**.

[LinkedIn](https://www.linkedin.com/in/patricio-figueroa-gallardo-6a866133a) · [Proyectos públicos recientes](#proyectos-públicos-recientes) · [Demo de Mapa de errores](https://patriciofigueroa.github.io/mapa-errores-m1/) · [Demo de pronóstico](https://patriciofigueroa.github.io/aconcagua-caudal/)

## Áreas de trabajo

| Área | Experiencia aplicada |
| --- | --- |
| **Deep learning y series temporales** | He trabajado con **RNN, LSTM, transformers convolucionales (ConvTransformer)** y modelos preentrenados como TimesFM. Entreno modelos con **PyTorch y CUDA** y los comparo con métodos de referencia usando particiones acordes al problema. |
| **Modelos de lenguaje y ajuste fino** | He trabajado en el **ajuste fino y la ejecución local de Qwen**, y afiné **multilingual-e5-small** para recuperación semántica. Trabajo con **Ollama** para inferencia local y con **sentence-transformers** para entrenamiento y evaluación de embeddings. |
| **RAG y flujos agénticos** | Construyo flujos con **LangChain, LangGraph y ChromaDB** que recuperan información, enrutan consultas y verifican que la respuesta tenga respaldo en las fuentes. He usado **Ragas** en evaluación de sistemas RAG. |
| **Teledetección e IA explicable** | Preparo series **Sentinel-2** con **Google Earth Engine** y trabajo en la interpretación de relaciones entre variables en modelos temporales. Registro experimentos con **Weights & Biases**. |
| **Ingeniería de software** | Desarrollo APIs REST, interfaces web y pruebas automatizadas. Mis principales herramientas son **Python, TypeScript, FastAPI, Express, React, Angular e Ionic**. |

## Experiencia profesional e investigación

### [matematicas.cl](https://matematicas.cl/) · Asesor tecnológico y desarrollador de software · 2023–actualidad

- **Asesoría tecnológica (desde 2023).** Automaticé la corrección de evaluaciones y el cálculo de indicadores de desempeño individuales y grupales, desarrollé herramientas en **Python** alineadas con los Objetivos de Aprendizaje y apoyé la gestión con **Google Workspace**, el SEO del sitio y artículos sobre IA. También impartí clases de física.
- **Desarrollo de software (desde 2026).** Diseñé y desarrollé **Empleo Docente**, una bolsa de trabajo con API REST en **PHP** sobre **WordPress** (detalle en [repositorios privados](#repositorios-privados-y-colaboraciones-sin-enlace)), y un prototipo de registro docente con **Angular, Ionic y Express**.

### Inria Chile · Práctica profesional de verano · 2025

- Implementé un flujo de trabajo para preparar datos satelitales, entrenar modelos y comparar arquitecturas de aprendizaje automático en un caso de agricultura de precisión con series **Sentinel-2**. Trabajé con **Python**, **Google Earth Engine** y Scrum. La práctica dio origen a mi tesis.

### PUCV · Tesis de IA explicable para series temporales · 2026–2027

- Desarrollo un sistema para extraer relaciones candidatas entre variables a partir de lo que aprende un **transformer**, con el fin de acotar las hipótesis que se evalúan después.
- Uso series **Sentinel-2** de un viñedo como caso de estudio. Trabajo con **Google Earth Engine, PyTorch y CUDA**, registro los experimentos en **Weights & Biases** y documento el proceso en **Obsidian**.

## Proyectos públicos recientes

### Mapa de errores M1

Demo técnica que estima qué error conceptual puede explicar una alternativa incorrecta en matemática PAES M1. Afiné el modelo de embeddings `multilingual-e5-small` con los datos de la competencia Eedi, que incluyen un catálogo de 2.587 errores conceptuales. En validación cruzada de cinco particiones por pregunta, el **MAP@25 pasó de 0,061 a 0,208** frente al modelo sin afinar.

En una evaluación pre-registrada con 375 preguntas no usadas para entrenar, el primer candidato del buscador coincidió con la etiqueta en **9,3 %** de los casos. Cuando un modelo de lenguaje eligió entre los 25 primeros candidatos, la coincidencia llegó a **23,2 %** (+13,9 puntos; IC95 % de +9,7 a +18,0). Un flujo con router y agente especialista obtuvo 5,6 puntos menos que la llamada única. En español, con un catálogo borrador de 74 errores generado con IA, el buscador coincidió en 23 % con el consenso de etiquetadores automáticos; esas etiquetas no tienen revisión docente.

La app ejecuta el modelo en el navegador (ONNX cuantizado con transformers.js), funciona sin conexión y genera las preguntas de práctica con plantillas aleatorias. No tiene validación con estudiantes ni docentes, y los pesos son de uso no comercial (CC BY-NC). El repositorio incluye además un verificador con **SymPy** para detectar alternativas equivalentes y un servicio **Express** opcional con modelos de lenguaje.

**Python, PyTorch, sentence-transformers, ONNX, Angular, Ionic y TypeScript.** [Probar la demo](https://patriciofigueroa.github.io/mapa-errores-m1/) · [Ver código y resultados](https://github.com/PatricioFigueroa/mapa-errores-m1) · [Evaluación pre-registrada](https://github.com/PatricioFigueroa/mapa-errores-m1/blob/main/docs/results/eedi-e2e.md)

### Agente de cobranza

Desarrollé un asistente conversacional para cobranza de créditos de consumo en Chile, con datos ficticios. Desde el chat puede consultar saldos, generar enlaces de pago de prueba, registrar compromisos de pago y derivar casos a un ejecutivo. La interfaz muestra las gestiones realizadas en cada conversación.

El servidor limita las herramientas a la cuenta del titular. Antes de mostrar una respuesta, valida los montos y enlaces contra los registros y las acciones del agente. Las gestiones de contacto se revisan con reglas configurables. El modo guionado pasó **32 conversaciones simuladas** que cubren el manejo de montos, la privacidad entre cuentas, la derivación y las acciones esperadas.

**Claude, FastAPI, PostgreSQL, Vue 3 y TypeScript.** [Ver código y evaluación](https://github.com/PatricioFigueroa/agente-cobranza)

### Aula Matemática

Buscador de actividades para docentes de 7.º básico, con un piloto de proporcionalidad directa. La API recupera actividades con embeddings **E5 y ChromaDB**. Un flujo con **LangChain, LangGraph y Groq** selecciona una actividad y verifica que la evidencia provenga de la ficha original. Construí la API con **FastAPI** y la interfaz con **React y TypeScript**.

En la evaluación local del recuperador, una actividad aceptada apareció entre los tres primeros resultados en **23 de 24 consultas evaluables**. [Ver código y metodología](https://github.com/PatricioFigueroa/aula-matematica)

### Caudal del Aconcagua

Tablero para comparar pronósticos de **7 a 360 días** con el caudal observado en Chacabuquito. Evalué **TimesFM 2.5**, un modelo local de **gradient boosting** y referencias como persistencia y mediana estacional. En los cortes evaluados, el modelo local obtuvo un MAE de **4,53 m³/s** en el día 7 y **5,02 m³/s** en el día 14. A 360 días, la mediana estacional obtuvo el menor MAE para la trayectoria completa.

**Python, pandas, scikit-learn, Streamlit, Plotly y GitHub Pages.** [Probar el tablero](https://patriciofigueroa.github.io/aconcagua-caudal/) · [Ver código y resultados](https://github.com/PatricioFigueroa/aconcagua-caudal)

### Optimizador de horarios escolares

Proyecto basado en un trabajo de optimización del que [Gabriel Sanzana](https://github.com/GabrielSanzana) y yo somos coautores. A partir de ese informe y su notebook de búsqueda local, la versión actual incorpora una demo que asigna sesiones a bloques y salas con disponibilidad, incompatibilidades y preferencias. Compara un constructivo, primera mejora, recocido simulado y una búsqueda híbrida con propagación, retroceso acotado y reparación. En la validación con instancias saturadas, el recocido original encontró horarios factibles en **3 de 24** casos y el híbrido en **24 de 24**. El híbrido también igualó los cuatro óptimos certificados con CP-SAT.

**Python, Pyodide, Web Worker y GitHub Pages.** [Probar la demo](https://patriciofigueroa.github.io/optimizador-horarios/) · [Ver código y evaluación](https://github.com/PatricioFigueroa/optimizador-horarios)

## Repositorios privados y colaboraciones sin enlace

- **Empleo Docente · bolsa de trabajo para colegios y docentes · matematicas.cl, 2026.** Plugin de **WordPress** con API REST en **PHP 8** para que los colegios publiquen ofertas y los docentes las encuentren desde el teléfono.
  - **Cuentas y roles.** Cuentas de docente y de colegio con registro verificado por código. Los colegios requieren aprobación administrativa y cada oferta pasa por moderación antes de publicarse; editar una oferta la devuelve a revisión.
  - **Autenticación.** JWT en cookie `HttpOnly` y `SameSite=Strict` con protección CSRF, revocación de sesiones al cambiar contraseña o correo, contraseñas con bcrypt y rechazo de contraseñas filtradas mediante consulta con k-anonimato.
  - **Protección contra abuso.** Límites de intentos por IP y por cuenta, respuestas que no revelan si un correo existe, tope global de correos salientes y alertas automáticas ante patrones anómalos.
  - **Seguridad web.** Content Security Policy con nonce, cabeceras de seguridad y registro de auditoría con correos seudonimizados e IP truncadas.
  - **Integridad de datos.** Escrituras atómicas por lote con control de concurrencia optimista: si los datos cambiaron entre la lectura y la escritura, la operación se rechaza (HTTP 409) en lugar de sobrescribir.
  - **Privacidad.** Consentimientos versionados, exportación de datos de la cuenta, eliminación con anonimización y purga programada según plazos de retención. Los datos de contacto nunca se exponen en las páginas públicas.
  - **SEO.** Página pública por oferta con datos estructurados `JobPosting` para Google for Jobs, sitemap nativo y respuestas 404/410 para ofertas no vigentes.
  - **Interfaz.** Pensada primero para móvil, con filtros por área, ubicación, contrato, renta y jornada, contraste AA y controles táctiles de 44 px.
  - **Calidad.** Pruebas automatizadas con PHPUnit y Node, ESLint y un empaquetado de despliegue que verifica que no se incluyan archivos de desarrollo ni secretos.
- **Estación de Monitoreo Ambiental (EMA) · PUCV, 2026.** Trabajé en una app móvil para configurar y monitorear una estación basada en **ESP32**. Usé **React Native y Expo**, con **Android Studio y Xcode** como entornos de desarrollo. La app se comunica por **Bluetooth de baja energía (BLE)** y **Wi‑Fi**.
- **ChileAtiende RAG.** Proyecto grupal para consultar fichas de trámites chilenos. Trabajé en un flujo que combina búsqueda semántica, enrutamiento con **LangGraph** y respuestas respaldadas por las fichas recuperadas.
- **Chatbot tutor de ciberseguridad.** Colaboré en un prototipo educativo con **Python, FastAPI, React y Vite**. Mi aporte se centró en el componente **RAG** para recuperar material de apoyo durante la conversación.
- **Registro de docentes.** Prototipo web con **Angular, Ionic, TypeScript y Express**.
- **Arquitectura y automatización.** Colaboré en documentación de arquitectura, revisión de requisitos y automatización de flujos de trabajo para proyectos académicos, con **Python, PowerShell, Git, LaTeX y Obsidian**.
- **Prototipos de machine learning.** Experimenté con recuperación semántica y evaluación de modelos para tareas educativas, usando **Python, PyTorch y sentence-transformers**.

## Formación complementaria y reconocimientos

- **Inglés B2.** Diagnóstico PUCV/Cambridge (2022) y exención de las asignaturas de inglés de la PUCV.
- **Cursos y talleres.** Segunda Escuela de Invierno de Ingeniería Matemática, Universidad de Valparaíso (2021). Taller de Razonamiento Matemático, Pontificia Universidad Católica de Chile (2019–2020).
- **Reconocimientos.** PUCV, mejor rendimiento académico entre los ingresados en 2022 (2023). Medalla de cobre en el XVIII Campeonato Escolar de Matemáticas (CMAT, 2020).

## Tecnologías complementarias

- **Lenguajes y plataformas.** Python, JavaScript, PHP, Java, C, C++, SQL, React Native y WordPress.
- **Análisis y experimentación.** pandas, NumPy, scikit-learn, SHAP, Plotly, ggplot2 y Jupyter.
- **Colaboración y documentación.** Git, GitHub, Scrum, Kanban, Jira, ClickUp, Slack y LaTeX.
