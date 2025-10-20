# Sprint 0: Fundación y Configuración

**Información del Sprint:**
* **Sprint:** 0 (Sprint Cero)
* **Nombre:** Fundación y Configuración
* **Duración:** 2 Semanas
* **Fechas:** Lunes, 13 de octubre de 2025 – Domingo, 26 de octubre de 2025

---

## Objetivo del Sprint (Sprint Goal)

El objetivo de este Sprint es **establecer todos los entornos de desarrollo (Python y Android), la estructura técnica del proyecto y el backlog inicial de producto**. Al finalizar el Sprint 0, el repositorio estará configurado, el proyecto Android base será funcional (pudiendo cargar un modelo de TFLite) y se tendrá un plan de trabajo (Product Backlog) claro para los siguientes Sprints.

---

## Sprint Backlog

Esta es la lista de tareas (Issues) que se deben completar durante este Sprint de dos semanas.

### Gestión de Proyecto (Scrum y GitHub)
- [ ] **Configurar Repositorio:** Crear el repositorio en GitHub (`TFG-DeepIris`).
- [ ] **Configurar GitHub Projects:** Crear el panel (Kanban) con las columnas: `Product Backlog`, `Sprint Backlog`, `In Progress`, `Done`.
- [ ] **Configurar Wiki:**
    - [ ] Subir la página `Home.md` (¡Hecho!).
    - [ ] Subir esta página como `Sprint_0_Planning.md`.
- [ ] **Definir Hitos (Milestones):** Crear un Hito para el "Sprint 0".
- [ ] **Poblar el Product Backlog:**
    - [ ] Crear "Epics" (Épicas) basadas en los objetivos (ej. `EPIC: Detección NLP`, `EPIC: Detección CV (Imagen)`, `EPIC: Detección CV (Video)`, `EPIC: UI/UX`, `EPIC: Integración API`).
    - [ ] Desglosar la propuesta en Tareas (Issues) iniciales y añadirlas al `Product Backlog`.

### Entorno de Desarrollo (Android Stack)
- [ ] **Configurar IDE:** Instalar y configurar la última versión de Android Studio.
- [ ] **Crear Proyecto Base:** Crear un nuevo proyecto "esqueleto" en Android Studio seleccionando **Kotlin**.
- [ ] **Configurar Git:**
    - [ ] Inicializar Git en el proyecto.
    - [ ] Crear un archivo `.gitignore` apropiado para Android/Kotlin.
    - [ ] Realizar el *commit* y *push* inicial a la rama `main` (o `develop`).
- [ ] **Definir Ramas:** Establecer la estrategia de ramas (ej. *GitFlow* simple: `main`, `develop`, y `feature/...`).
- [ ] **(Spike) "Hello World" TFLite:**
    - [ ] Integrar la dependencia de **TensorFlow Lite (TFLite)** en el `build.gradle`.
    - [ ] Crear una rama de prueba (`feature/hello-tflite`).
    - [ ] Cargar un modelo `.tflite` pre-entrenado y ejecutar una inferencia simple para validar el pipeline.

### Entorno de Desarrollo (Python Stack)
- [ ] **Configurar Entorno de ML:**
    - [ ] Crear una carpeta (`/model_training`) en el repositorio.
    - [ ] Configurar un entorno virtual de Python.
    - [ ] Crear un `requirements.txt` con las librerías base: `tensorflow`, `keras`, `pandas`, `numpy`, `scikit-learn`, `opencv-python` y `transformers`.
- [ ] **Crear Notebook de Prueba:** Crear un "Hello World" en un Jupyter Notebook para verificar que las librerías de ML (especialmente TensorFlow y Hugging Face) se importan correctamente.

---

