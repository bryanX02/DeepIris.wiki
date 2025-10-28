# Bienvenido a la Wiki de DeepIris

En este espacio se centralizará la documentación y seguimiento de mi Trabajo de Fin de Grado (TFG), para el [Grado en Ingeniería de Datos e Inteligencia Artificial](https://www.ucm.es/estudios/grado-Ingenieriadedatoseinteligenciartificial), impartido en la [Facultad de Informática](https://informatica.ucm.es/), de la [Universidad Complutense de Madrid](https://www.ucm.es/).

## 1. Sobre mí

Al finalizar bachillerato, las dudas sobre mi futuro profesional hicieron que me dacantara por una formación profesional de grado superior. Específicamente, me titulé en Desarrollo de Aplicaciones Multiplataforma. Y gracias a esta formación nació y creció en mí la pasión que el desarrollo de software mueve a tantos profesionales de este sector, del que quiero formar parte. Por lo que decidí continuar mis estudios con un grado universitario. 

Fue entonces cuando, en la Universidad Complutense, se ofertó por primera vez un grado innovador y con gran demanda. Logré ser admitido en este grado, siendo parte de la primera promoción. Actualmente me encuentro en el último de los 4 años de formación, donde la satisfacción y admiración por lo aprendido me hacen muy afortunado.

## 1. Sobre la titulación (Grado en Ingeniería de Datos e Inteligencia Artificial)

El objetivo del grado es formar profesionales capaces de gestionar el **ciclo de vida completo de los datos** (desde la adquisición hasta el procesamiento y análisis) y de **diseñar e implementar sistemas inteligentes** para resolver problemas complejos.

En vista del TFG, el plan de estudios proporciona competencias clave que son su núcleo, incluyendo:
* **Procesamiento de Lenguaje Natural (PLN)**
* **Redes Neuronales y Deep Learning**
* **Visión por Computador**
* Técnicas de **Aprendizaje Automático** para clasificación y predicción
* Manejo de **Datos Masivos (Big Data)** y aspectos de **Ética y Seguridad**

Entre muchas otras competencias, detalladas en el portal de la titulación.


## 3. Sobre el Proyecto

**Título:** DeepIris: Desarrollo de una aplicación Android con IA, para la detección de contenido específico en medios digitales. 

**Tutores:** Luis Javier García Villalba y Ana Lucila Sandoval Orozco.


### Resumen
El objetivo de este proyecto es el desarrollo de una aplicación móvil Android que utiliza algoritmos de *machine learning* para detectar contenido sensible, potencialmente ilegal, o contenido especificado por el usuario.

La solución se centrará en aplicar técnicas avanzadas de:
* Procesamiento de Lenguaje Natural (NLP) para texto.
* Visión por Computador para imágenes y vídeos.

Adicionalmente, se investigará la viabilidad de integrar la herramienta con aplicaciones de mensajería como Telegram o Signal.

### Tecnologías (plan provisional)

El proyecto se dividirá en dos grandes áreas tecnológicas: el entrenamiento de los modelos y el desarrollo de la aplicación móvil.

1. Entrenamiento de modelos (Python Stack): El desarrollo, entrenamiento y evaluación de los modelos de machine learning se realizará en Python. El stack tecnológico principal incluirá:

* TensorFlow y Keras: Para construir y entrenar las redes neuronales profundas (CNNs, Transformers).
* Hugging Face Transformers: Para implementar modelos NLP de última generación como BERT o RoBERTa.
* OpenCV: Para el preprocesamiento de imágenes y la extracción de fotogramas de vídeo.
* Scikit-learn: Para las métricas de evaluación de los modelos y tareas de machine learning clásicas.
* Pandas y NumPy: Para la manipulación y preprocesamiento de los datasets.

2. Aplicación móvil (Android Stack): La aplicación se desarrollará de forma nativa para Android utilizando Android Studio.

* Lenguaje: Kotlin, por ser el lenguaje moderno y preferido para el desarrollo en Android.
* Inferencia en dispositivo: TensorFlow Lite (TFLite), para cargar y ejecutar los modelos entrenados (.tflite) de forma eficiente y local en el dispositivo móvil.
* Base de datos local y externa: SQLite, para persistir las configuraciones del usuario o los resultados de los análisis. Y Firebase para el mantenimiento de usuarios.
* APIs externas: Se explorará el uso de Retrofit para la comunicación con APIs de mensajería (Telegram) si la integración resulta viable.

**[Arquitectura simple provisional](https://github.com/bryanX02/DeepIris/wiki/Arquitectura_simple)**

## 4. Metodología de desarrollo: Scrum

Este TFG se gestionará utilizando la metodología ágil **Scrum** para fomentar un desarrollo iterativo, adaptable y centrado en la entrega de valor continua.

### ¿Cómo funciona este Scrum?

1.  **Sprints:** El trabajo se divide en iteraciones de duración fija.
    * **Duración:** 2 semanas.

2.  **Roles:**
    * **Product Owner:** El tutor del TFG, responsable de definir los requisitos y priorizar el trabajo.
    * **Equipo de Desarrollo y Scrum Master:** El alumno (Bryan Xavier Quilumba Farinango), responsable de ejecutar las tareas y mantener el proceso Scrum.

3.  **Artefactos (Documentos):**
    * **Product Backlog:** La lista completa de todas las funcionalidades, requisitos y tareas del proyecto. Se gestiona en **GitHub Projects**.
    * **Sprint Backlog:** El conjunto de tareas seleccionadas del *Product Backlog* que el equipo se compromete a completar en el Sprint actual.

4.  **Ceremonias (Reuniones):**
    * **Sprint Planning:** Al inicio de cada Sprint, se define el objetivo del Sprint y se seleccionan las tareas del *Product Backlog*.
    * **Sprint Review:** Al final del Sprint, se presenta el trabajo completado ("Incremento") al Product Owner (tutor).
    * **Sprint Retrospective:** Una reflexión interna sobre qué salió bien, qué salió mal y cómo mejorar el proceso en el siguiente Sprint.

---

## 5. Navegación de Sprints

A continuación, se encuentran los enlaces a la documentación de cada Sprint.

### Sprint 0: Fundación y Configuración
* **Fechas:** 13/10/2025 - 26/10/2025
* **Objetivo:** Establecer el entorno de desarrollo, la estructura técnica del proyecto y el backlog inicial.
* **Documentos:**
    * [Sprint 0 - Planning](https://github.com/bryanX02/DeepIris/wiki/Sprint_0_Planning.md)
    * [Sprint 0 - Review](https://github.com/bryanX02/DeepIris/wiki/Sprint_0_Review.md)
    * [Sprint 0 - Retrospective](https://github.com/bryanX02/DeepIris/wiki/Sprint_0_Retrospective.md)



---
*(Esta sección se actualizará al inicio y final de cada Sprint)*