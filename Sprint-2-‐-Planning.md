# Sprint 2: Consolidación de Arquitectura NLP

**Información del Sprint:**
* **Sprint:** 2
* **Nombre:** Consolidación de Arquitectura NLP (Fix & Integration)
* **Duración:** 2 Semanas
* **Fechas:** Lunes, 10 de noviembre de 2025 – Domingo, 23 de noviembre de 2025
* **Épica Principal:** [EPIC-001] Implementar el módulo de detección de texto (NLP)

---

## 1. Objetivo del Sprint (Sprint Goal)

El objetivo de este Sprint es **superar el bloqueo técnico de la tokenización** encontrado en el Sprint 1 y lograr, finalmente, la **primera inferencia NLP funcional "end-to-end" en el dispositivo Android**.

Se migrará la lógica de preprocesamiento de texto desde la capa de aplicación (Android) hacia el propio modelo (Python/TFLite) para simplificar la integración y asegurar la compatibilidad.

---

## 2. Sprint Backlog (Tareas Comprometidas)

Este Sprint se centra exclusivamente en desbloquear y completar la funcionalidad de texto.

### Pipeline de Machine Learning (Python)
- [ ] **[ML-006] Re-exportar modelo TFLite con Tokenizador TF-Text incorporado**
    * **Prioridad:** ALTA (Bloqueante).
    * **Descripción:** Modificar el script de exportación para incluir la capa de tokenización (`tensorflow_text.BertTokenizer`) dentro del grafo del modelo TFLite.
    * **DoD:**
        * Instalar `tensorflow-text` en el entorno WSL.
        * Crear un modelo Keras "E2E" que acepte un tensor de tipo `String` como entrada.
        * Exportar el modelo usando la opción `SELECT_TF_OPS` (Select TensorFlow Operators).
        * Validar en Python que el modelo `.tflite` acepta texto crudo y devuelve logits correctos.

### Aplicación (Android)
- [ ] **[APP-004] Integrar Carga y Ejecución de Modelo TFLite (NLP) - REINTENTO**
    * **Prioridad:** ALTA.
    * **Descripción:** Integrar el nuevo modelo "E2E" en la app, eliminando la necesidad de gestionar vocabulario o tokenizadores en Kotlin.
    * **DoD:**
        * Copiar el nuevo modelo `nlp_model_e2e_v0.1.tflite` a `assets`.
        * Actualizar `build.gradle.kts` para incluir la dependencia `tensorflow-lite-select-tf-ops`.
        * Refactorizar `LocalMLDataSource` para eliminar `BertTokenizer` y el manejo de `vocab.txt`.
        * Implementar la inferencia pasando el `String` directo al intérprete.
        * Verificar que la UI muestra el resultado "SENSIBLE/NO SENSIBLE" correctamente al analizar un texto.

---

## 3. Definición de "Hecho" (Definition of Done - DoD)

El Sprint se considerará exitoso si:
1.  La aplicación Android compila sin errores de dependencias.
2.  El usuario puede escribir una frase en la app, pulsar "Analizar", y obtener una predicción correcta **sin que la app se cierre**.
3.  El código de tokenización ha sido eliminado completamente del proyecto Android, simplificando la arquitectura.