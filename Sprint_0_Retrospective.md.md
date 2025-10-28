# Sprint 0: Retrospectiva (Retrospective)

**Información del Sprint:**
* **Sprint:** 0 (Sprint Cero)
* **Nombre:** Fundación y Configuración
* **Duración:** 2 Semanas
* **Fechas:** Lunes, 13 de octubre de 2025 – Domingo, 26 de octubre de 2025
* **Planning:** [Sprint 0 - Planning](Sprint_0_Planning.md)

---

## 1. Participantes

* Bryan Xavier Quilumba Farinango (Equipo de Desarrollo y Scrum Master)

---

## 2. ¿Qué fue Bien? 👍

* **Configuración del Entorno WSL+GPU:** Aunque costó, finalmente se logró configurar el entorno Python en WSL con acceso a la GPU NVIDIA, lo cual será crucial para el entrenamiento. La validación con `tensorflow[and-cuda]` y PyTorch fue exitosa.
* **Estructura del Proyecto y GitFlow:** La definición de la estructura de carpetas (`android-app`, `ml-pipeline`) y la adopción del GitFlow simplificado (con Pull Requests y merges) desde el inicio sientan una buena base organizativa.
* **Documentación Inicial (Wiki):** Se ha creado documentación clave (Home, Planning, Arquitectura, Ética, Guía Desarrollo) que servirá como referencia durante todo el TFG.
* **Spikes Exitosos:** Las pruebas de concepto (spikes) para TFLite (CPU) y las dependencias de infraestructura (Firebase, Room, Retrofit) validaron los componentes tecnológicos clave y su compatibilidad inicial.
* **Uso de Scrum:** Seguir la metodología (planning, issues, DoD, review/retro) ayudó a estructurar el trabajo inicial y a tener claros los objetivos. Así como para tener una guía visual del avance del proyecto. 

---

## 3. ¿Qué se Podría Mejorar? 🤔

* **Complejidad Inesperada en Configuración:** La configuración del entorno de ML (WSL, drivers, CUDA, compatibilidad TF/PyTorch) y las dependencias de Android (Kotlin/KSP/AGP) consumieron más tiempo del previsto debido a problemas de compatibilidad y debugging.
* **Errores de Versión:** Varios errores surgieron por usar versiones incompatibles (Kotlin/KSP, AGP). Se perdió tiempo probando diferentes combinaciones hasta encontrar una estable.
* **Ambigüedad Inicial en Arquitectura:** Se pensó en una terminología inicial de "Clean Architecture" ("Dominio", "Negocio"), pero no se adaptaba bien a las entidades de este proyecto, por lo que por ahora se usa una simplificación ("Capa Central", "Reglas").

---

## 4. Acciones a Tomar (Para el Sprint 1) 🚀

* **Investigar Versiones *Antes* de Añadir:** Antes de añadir una nueva dependencia importante en Android o Python, dedicar tiempo a verificar su compatibilidad con el stack actual (Kotlin, AGP, Python, TF/PyTorch) leyendo la documentación oficial o buscando issues recientes.
* **Estimar con Margen:** Al planificar tareas de configuración o integración de nuevas librerías, añadir un pequeño "buffer" de tiempo para posibles problemas de compatibilidad o debugging.
* **Revisión de la arquitectura:** Establecer una arquitectura clara y funcional, documentarla e implementar la estructura de carpetas del proyecto..
* **Revisitar GPU TFLite:** Recordar la Issue creada en el backlog para investigar y habilitar el delegado GPU de TFLite en Android en un futuro Sprint.

## 5. Conclusión General 🎉

A pesar de los desafíos técnicos encontrados durante la configuración inicial, **el Sprint 0 ha sido un éxito**. Se han cumplido todos los objetivos propuestos, sentando una base técnica y organizativa sólida para el resto del proyecto. Superar estos obstáculos iniciales y ver los componentes clave funcionando (entorno de ML con GPU, estructura de la app, spikes tecnológicos) me resulta **muy motivador** para afrontar el desarrollo de las funcionalidades principales en los próximos Sprints.