# Sprint 2: Consolidación de Arquitectura NLP e Investigación

**Información del Sprint:**
* **Sprint:** 2
* **Nombre:** Consolidación de Arquitectura NLP (Fix & Integration)
* **Duración:** 2 Semanas
* **Fechas:** Lunes, 10 de noviembre de 2025 – Domingo, 23 de noviembre de 2025
* **Épica Principal:** [EPIC-001] Implementar el módulo de detección de texto (NLP)

---

## 1. Objetivos del Sprint (Sprint Goals)

1.  **Técnico:** Superar el bloqueo de la tokenización migrando la lógica a un modelo "end-to-end" (Python -> TFLite) y lograr la primera inferencia funcional en Android.
2.  **Académico:** Formalizar la investigación bibliográfica sobre NLP en dispositivos móviles y redactar el capítulo de "Estado del Arte" de la memoria, justificando las decisiones arquitectónicas tomadas.

---

## 2. Sprint Backlog (Tareas Comprometidas)

### Pipeline de Machine Learning (Python)
- [ ] **[ML-006] Re-exportar modelo TFLite con Tokenizador TF-Text incorporado**
    * **Prioridad:** ALTA (Bloqueante).
    * **Descripción:** Modificar el script de exportación para incluir la capa de tokenización (`tensorflow_text.BertTokenizer`) dentro del grafo del modelo TFLite.
    * **DoD:**
        * Instalar `tensorflow-text` en el entorno WSL.
        * Crear un modelo Keras "E2E" que acepte un tensor de tipo `String`.
        * Exportar el modelo usando `SELECT_TF_OPS`.
        * Validar en Python que el modelo `.tflite` acepta texto crudo.

### Aplicación (Android)
- [ ] **[APP-004] Integrar Carga y Ejecución de Modelo TFLite (NLP) - REINTENTO**
    * **Prioridad:** ALTA.
    * **Descripción:** Integrar el nuevo modelo "E2E" en la app, eliminando la gestión manual del vocabulario.
    * **DoD:**
        * Actualizar `build.gradle.kts` con `tensorflow-lite-select-tf-ops`.
        * Refactorizar `LocalMLDataSource` para eliminar `BertTokenizer`.
        * Implementar la inferencia pasando el `String` directo al intérprete.
        * Verificar que la UI muestra el resultado correctamente sin errores.

### Documentación y Memoria (Académico)
- [ ] **[DOC-001] Investigación Bibliográfica: NLP en Edge AI**
    * **Descripción:** Realizar una búsqueda sistemática en fuentes académicas (**Google Scholar**, **Web of Science**, **IEEE Xplore**) sobre el estado del arte en procesamiento de lenguaje natural en dispositivos móviles.
    * **Temas Clave:**
        * Compresión de modelos (Distillation, Quantization).
        * Comparativa BERT vs. DistilBERT vs. MobileBERT.
        * Desafíos de la tokenización "On-Device".
    * **DoD:**
        * Selección de al menos 5 *papers* o artículos relevantes y recientes (2020-2025).
        * Ficha resumen de cada artículo (Problema, Solución, Relevancia para DeepIris).

- [ ] **[DOC-002] Redacción: Capítulo "Estado del Arte" y "Selección Tecnológica"**
    * **Descripción:** Redactar el borrador de los capítulos correspondientes en la memoria del TFG, utilizando las referencias encontradas y la experiencia del Sprint 1.
    * **Puntos a Redactar:**
        * Justificación del uso de DistilBERT (basado en la investigación).
        * Justificación de la arquitectura "End-to-End" con TF-Text (basado en el problema técnico encontrado en el Sprint 1).
        * Análisis de por qué se descartó la tokenización nativa en Android.
    * **DoD:**
        * Borrador del capítulo subido a la carpeta `/docs/reports/` (en Markdown o PDF).
        * Citas bibliográficas correctamente formateadas.

---

## 3. Definición de "Hecho" (Definition of Done - DoD)

El Sprint se considerará exitoso si:
1.  La aplicación Android analiza texto correctamente sin crashear.
2.  El código de tokenización manual ha sido eliminado de la app.
3.  Existe un primer borrador fundamentado del capítulo de investigación en el repositorio.