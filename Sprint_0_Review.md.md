# Sprint 0: Revisión (Review)

**Información del Sprint:**
* **Sprint:** 0 (Sprint Cero)
* **Nombre:** Fundación y Configuración
* **Duración:** 2 Semanas
* **Fechas:** Lunes, 13 de octubre de 2025 – Domingo, 26 de octubre de 2025
* **Planning:** [Sprint 0 - Planning](Sprint_0_Planning.md)

---

## 1. Objetivo del Sprint (Sprint Goal)

**Objetivo:** Establecer todos los entornos de desarrollo (Python y Android), la estructura técnica del proyecto y el backlog inicial de producto.

**Resultado:** **Alcanzado.** ✅

---

## 2. Trabajo Completado (Items "Done")

Durante este Sprint, se completaron las siguientes tareas (Issues) del Sprint Backlog:

* **Gestión y Planificación:**
    * `[PLAN-001]` Configurar Repositorio GitHub y Panel Kanban: *Repositorio creado, panel Kanban funcional.*
    * `[PLAN-002]` Inicializar la Wiki del Proyecto: *Páginas Home y Planning creadas y enlazadas.*
    * `[PLAN-003]` Poblar el Product Backlog Inicial: *Épicas y tareas iniciales añadidas al backlog.*
    * `[PLAN-004]` Definir Hito (Milestone) para el Sprint 0: *Hito creado y todas las issues del sprint asociadas.*
* **Git:**
    * `[REPO-001]` Establecer Estrategia de Ramas (GitFlow): *Ramas `main` y `develop` creadas, estrategia documentada.*
* **Entorno ML (Python):**
    * `[ML-001]` Configurar Entorno de Entrenamiento (WSL): *Entorno virtual creado en WSL, `requirements.txt` populado, soporte GPU confirmado.*
    * `[ML-002]` Validar Librerías de ML (Notebook): *Notebook `test_environment.ipynb` creado, TensorFlow (GPU), Transformers (PyTorch/GPU) y OpenCV validados.*
* **Entorno App (Android):**
    * `[APP-001]` Crear Proyecto Base (Kotlin): *Proyecto esqueleto creado, compila y ejecuta "Hola Mundo", subido a `develop`.*
    * `[R&D-001]` Spike: Integrar TFLite "Hello World": *Dependencias añadidas, modelo cargado desde assets, inferencia ejecutada con éxito en **CPU**. (GPU pendiente).*
    * `[R&D-002]` Spike: Configurar Dependencias Infraestructura: *Dependencias de Firebase (Auth, Firestore), Room y Retrofit añadidas. Proyecto compila y llamada de prueba a API externa (JSONPlaceholder) exitosa.*

---

## 3. Demostración del Avance

Al finalizar el Sprint 0, el avance consiste en:

* Un repositorio GitHub estructurado (`android-app`, `ml-pipeline`) con GitFlow configurado.
* Una Wiki con la documentación inicial (Home, Planning, Arquitectura, Ética, Guía Desarrollo).
* Un entorno de desarrollo Python funcional en WSL con aceleración GPU para TensorFlow y PyTorch.
* Un proyecto Android base (API 26+) que compila, ejecuta, y ha demostrado poder:
    * Cargar y ejecutar un modelo TFLite (en CPU).
    * Conectarse a Firebase.
    * Compilar con dependencias de Room y Retrofit.
    * Realizar una llamada a una API externa.

---

## 4. Próximos Pasos (Vistazo Sprint 1)

El estado actual del proyecto permite comenzar con el desarrollo de las primeras funcionalidades en el Sprint 1. A falta de consulta con los tutores, la idea principal es comenzar con la épica de NLP. 