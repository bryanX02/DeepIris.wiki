# Sprint 1: Retrospectiva (Retrospective)

**Información del Sprint:**
* **Sprint:** 1
* **Nombre:** Inicio Pipeline NLP y UI Texto
* **Fechas:** Lunes, 27 de octubre de 2025 – Domingo, 9 de noviembre de 2025
* **Planning:** [Sprint 1 - Planning](https://github.com/bryanX02/DeepIris/wiki/Sprint_1_Planning)

---

## 1. Participantes

* Bryan Xavier Quilumba Farinango (Equipo de Desarrollo y Scrum Master)

---

## 2. ¿Qué fue Bien? 👍

* **Éxito Rotundo del Pipeline de ML:** El flujo de trabajo en WSL (`[ML-003]` a `[ML-005]`) fue excelente. La configuración de la GPU, el entrenamiento con Keras/Hugging Face y la depuración de la exportación a TFLite (errores `KeyError: 0`, `use_safetensors=False`) funcionaron muy bien.
* **Implementación de Git LFS:** Se reaccionó rápidamente al error de archivos grandes y se implementó Git LFS, una herramienta crucial para el proyecto.
* **Arquitectura de Android (`APP-003`):** La implementación de la arquitectura de capas (paquetes `core`, `data`, `presentation`) y la conexión de la UI al Caso de Uso *placeholder* fue limpia y exitosa.
* **Depuración Metódica:** A pesar de los errores, se siguieron los pasos lógicos (verificar mensajes de error, buscar soluciones, probar alternativas) que llevaron a identificar los problemas de raíz.

---

## 3. ¿Qué se Podría Mejorar? 🤔

* **El Bloqueo (`[APP-004]`):** El Sprint falló en su objetivo principal (integración E2E) debido a un bloqueo técnico. Se dedicó demasiado tiempo (varios intentos) a tratar de hacer funcionar las librerías obsoletas/incompatibles de TFLite en Android (`support-text`, `task-text`).
* **Suposición Errónea:** Se asumió que si podíamos *exportar* un `.tflite`, podríamos *consumirlo* fácilmente en Android. No se investigó lo suficiente sobre la **tokenización de BERT en Android** antes de planificar el Sprint.
* **Subestimación de Tareas:** La tarea `[APP-004]` era mucho más compleja de lo que parecía, ya que ocultaba un problema de arquitectura (tokenización en-dispositivo vs. en-modelo).

---

## 4. Acciones a Tomar (Para el Sprint 2) 🚀

* **Prioridad al Bloqueo:** La nueva tarea `[ML-006] Re-exportar modelo TFLite con Tokenizador TF-Text incorporado` será la **primera y más importante** tarea del Sprint 2.
* **Validación Cruzada:** Antes de dar por "terminada" una tarea de ML (como `[ML-005]`), la "definición de hecho" (DoD) debería incluir una validación de que el modelo es *consumible* por la plataforma de destino (Android).
* **Investigar *Ambos* Lados:** Al integrar Android y ML, investigar *primero* las librerías de Android (ej. `tensorflow-lite-select-tf-ops`) para entender qué formato de modelo esperan *antes* de finalizar el script de exportación de Python.

---

## 5. Conclusión General 💡

Este Sprint ha sido **agridulce, pero increíblemente valioso**.

Aunque el objetivo principal de la integración E2E no se logró, el trabajo en el pipeline de ML fue un éxito y la arquitectura de Android está lista. El bloqueo en `[APP-004]`, aunque frustrante, representa un **descubrimiento técnico crucial**.

Saber que la tokenización en Android es un callejón sin salida nos ahorra semanas de trabajo futuro y nos da un camino claro y moderno (TF-Text). Este "fracaso" es, en realidad, un **gran avance en la investigación** que define la arquitectura correcta. La motivación sigue alta, ya que la solución está claramente identificada.