# Sprint 1: Inicio Pipeline NLP y UI Texto

**Información del Sprint:**
* **Sprint:** 1
* **Nombre:** Inicio Pipeline NLP y UI Texto
* **Duración:** 2 Semanas
* **Fechas:** Lunes, 27 de octubre de 2025 – Domingo, 9 de noviembre de 2025
* **Épica Principal:** [EPIC-001] Implementar el módulo de detección de texto (NLP)

---

## 1. Objetivo del Sprint (Sprint Goal)

El objetivo de este Sprint es **implementar la funcionalidad "end-to-end" (de principio a fin) para el análisis de texto**:
1.  Preparar el dataset de NLP.
2.  Entrenar un modelo v0.1 y exportarlo a `.tflite`.
3.  Construir la UI en Android.
4.  Integrar el modelo `.tflite` en la app para que el usuario pueda analizar un texto real.

---

## 2. Sprint Backlog (Tareas Comprometidas)

Esta es la lista de tareas (Issues) seleccionadas del Product Backlog para completar en este Sprint:

### Pipeline de Machine Learning (Python)
- [ ] **[ML-003]** Investigar y Seleccionar Dataset para Clasificación de Texto
- [ ] **[ML-004]** Crear Script de Preprocesamiento de Texto Inicial
- [ ] **[ML-005]** Entrenar Modelo NLP Base y Exportar a TFLite (v0.1)

### Aplicación (Android)
- [ ] **[APP-002]** Crear UI Básica para Entrada y Salida de Texto
- [ ] **[APP-003]** Conectar UI de Texto con Placeholder de Caso de Uso
- [ ] **[APP-004]** Integrar Carga y Ejecución de Modelo TFLite (NLP)

---

## 3. Definición de "Hecho" (Definition of Done - DoD)

El Sprint se considerará exitoso si al finalizar, un usuario puede abrir la app, escribir un texto, pulsar "Analizar", y ver un resultado (ej. "SENSIBLE" / "NO SENSIBLE") generado por el modelo TFLite real.