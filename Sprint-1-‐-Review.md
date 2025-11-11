# Sprint 1: Revisión (Review)

**Información del Sprint:**
* **Sprint:** 1
* **Nombre:** Inicio Pipeline NLP y UI Texto
* **Fechas:** Lunes, 27 de octubre de 2025 – Domingo, 9 de noviembre de 2025
* **Planning:** [Sprint 1 - Planning](https://github.com/bryanX02/DeepIris/wiki/Sprint_1_Planning)

---

## 1. Objetivo del Sprint (Sprint Goal)

**Objetivo Original:** Implementar la funcionalidad "end-to-end" (de principio a fin) para el análisis de texto.

**Resultado:** **Parcialmente Alcanzado.** ⚠️

Se completó con éxito todo el pipeline de Machine Learning (Python) y la construcción de la UI (Android). Sin embargo, la integración final del modelo en la app (`[APP-004]`) está **bloqueada** debido a una incompatibilidad técnica fundamental.

---

## 2. Trabajo Completado (Items "Done")

* **[ML-003] Investigar y Seleccionar Dataset:** ✅ Completado.
    * Se seleccionó el dataset "Jigsaw Toxic Comment Classification Challenge" de Kaggle.
* **[ML-004] Crear Script de Preprocesamiento:** ✅ Completado.
    * Script `preprocess_nlp.py` creado. Limpia, unifica etiquetas y guarda los datos en formato `.parquet`.
* **[ML-005] Entrenar Modelo NLP Base y Exportar a TFLite (v0.1):** ✅ Completado.
    * Se entrenó un modelo DistilBERT (con Keras/TF) con éxito (`val_accuracy: 0.9707`).
    * Se implementó Git LFS para manejar los archivos de modelo de gran tamaño (>100MB).
    * Se exportó `nlp_model_v0.1.tflite` y `vocab.txt` tras resolver problemas de exportación (`KeyError: 0`).
* **[APP-002] Crear UI Básica para Entrada y Salida de Texto:** ✅ Completado.
    * `activity_main.xml` implementado con `EditText`, `Button` y `TextView`.
* **[APP-003] Conectar UI de Texto con Placeholder de Caso de Uso:** ✅ Completado.
    * Se implementó la arquitectura de capas (`:core`, `:data`, `:presentation`) con paquetes.
    * La `MainActivity` llama correctamente al `AnalyzeTextUseCase` (versión *placeholder*) y muestra un resultado *dummy* en la UI.

---

## 3. Trabajo No Completado (Bloqueado)

* **[APP-004] Integrar Carga y Ejecución de Modelo TFLite (NLP):** ❌ **Bloqueado.**
    * **Problema:** Se descubrió que la implementación de la tokenización (conversión de texto a números) en el lado de Android es inviable.
    * **Investigación:**
        1.  El `BertTokenizer` de la librería `tensorflow-lite-support` está obsoleto o es incompatible.
        2.  La librería `tensorflow-lite-task-text` (la solución moderna) falló porque espera un modelo BERT (con 3 inputs), pero entrenamos un DistilBERT (con 2 inputs).

## 4. Incremento y Descubrimiento

El avance de este Sprint fue:
* Un pipeline de ML completo y validado en Python.
* Una app Android con la UI y la arquitectura de capas lista.
* Un modelo `.tflite` entrenado y funcional *en Python*.

El **descubrimiento clave** es que la tokenización no debe hacerse en Android. La solución es **mover la tokenización *dentro* del modelo TFLite** usando `tensorflow-text` en Python.

---

## 5. Próximos Pasos (Sprint 2)

* **[APP-004]** permanece en el Product Backlog (bloqueada).
* Se debe crear y priorizar una nueva tarea bloqueante: **`[ML-006] Re-exportar modelo TFLite con Tokenizador TF-Text incorporado`**.
* El Sprint 2 se centrará en `[ML-006]` y luego re-intentará `[APP-004]` con el nuevo modelo.
* Si esta tarea de soluciona con facilidad se expandirán las tareas del Sprint.