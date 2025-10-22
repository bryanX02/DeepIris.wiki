# 🏛️ Arquitectura simple del Proyecto: DeepIris

Podemos dividir la arquitectura del proyecto en **tres bloques funcionales principales**, cada uno con una responsabilidad clara. El objetivo es separar el **entrenamiento de los modelos** (que se hace en Python), la **aplicación del usuario** (que corre en el móvil) y los **servicios en la nube** (que gestionan los datos).

Esta separación nos permite:
* **Independencia:** Desarrollar el modelo de IA sin necesidad de tocar la app, y viceversa.
* **Rendimiento:** Asegurar que el análisis de IA más intensivo se ejecute localmente en el móvil para mayor velocidad y privacidad.
* **Escalabilidad:** Usar servicios en la nube (como Firebase) para gestionar usuarios o configuraciones sin sobrecargar la app.

---

## Bloque 1: Pipeline de Entrenamiento (Python) 🐍

Este es el "laboratorio" donde se crean los modelos de Inteligencia Artificial. No forma parte de la app final, sino que es el proceso previo.

* **Propósito:** Experimentar, entrenar y evaluar los modelos de IA hasta que tengan la precisión necesaria.
* **Tecnologías:**
    * **Python:** Lenguaje principal.
    * **TensorFlow / Keras:** Para construir las redes neuronales (CNNs).
    * **Hugging Face (Transformers):** Para los modelos de texto (NLP).
    * **OpenCV:** Para el preprocesamiento de imágenes y vídeos.
* **Salida (Output):** 📦 Un único archivo de modelo optimizado: **`model.tflite`**.

---

## Bloque 2: Aplicación Android (On-Device) 📱

Este es el producto final que el usuario instala. Es el "cerebro" de la operación, ya que contiene la lógica de la app y los modelos de IA ya entrenados.

* **Propósito:** Permitir al usuario seleccionar su contenido (texto, imagen), procesarlo localmente usando el modelo de IA y mostrar el resultado.
* **Componentes Internos:**
    * **UI (XML Layouts):** 🎨 Las pantallas que ve el usuario, definidas en XML.
    * **Lógica (Activities/Fragments):** 🧠 El código Kotlin que reacciona a los clics del usuario y coordina las tareas.
    * **Inferencia Local (TensorFlow Lite):** 🤖 El motor de IA que carga el archivo `.tflite` (del Bloque 1) para realizar las predicciones. **Esto es clave para la privacidad (RGPD), ya que los datos del usuario no salen del móvil.**
    * **Base de Datos Local (Room/SQLite):** 🗄️ Para guardar el historial de análisis o las preferencias del usuario de forma rápida.

---

## Bloque 3: Cloud Services (Backend) ☁️

Este bloque agrupa todos los servicios externos que la aplicación necesita para funcionar, principalmente para la gestión de usuarios y la sincronización de datos.

* **Propósito:** Gestionar la identidad de los usuarios y almacenar datos que deban persistir entre sesiones o dispositivos.
* **Componentes:**
    * **Firebase Authentication:** 👤 Para el registro y login de usuarios (Google, email, etc.).
    * **Cloud Firestore:** ☁️ Base de datos en la nube para guardar configuraciones de la cuenta o los resultados del análisis.
    * **APIs Externas (Retrofit):** 📞 El conector para investigar la integración con APIs de terceros, como la de Telegram.

---

## Diagrama de Arquitectura 📊

Este diagrama muestra los tres bloques en un flujo.

```mermaid
graph TD
    %% --- Definición de Estilos (Alto Contraste) ---
    classDef blockPipeline fill:#FFF8E1,stroke:#D84315,stroke-width:2px,color:#333
    classDef blockApp fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#333
    classDef blockCloud fill:#E8F5E9,stroke:#388E3C,stroke-width:2px,color:#333
    classDef io fill:#f0f0f0,stroke:#555,stroke-width:2px,color:#000
    
    %% --- Sub-elementos con Estilos ---
    classDef ml fill:#FFEB3B,stroke:#FBC02D,stroke-width:2px,color:#333
    classDef db fill:#B3E5FC,stroke:#0288D1,stroke-width:2px,color:#333
    classDef cloudDB fill:#FFCC80,stroke:#F57C00,stroke-width:2px,color:#333
    classDef cloudAuth fill:#FFCDD2,stroke:#D32F2F,stroke-width:2px,color:#333
    classDef cloudAPI fill:#D1C4E9,stroke:#512DA8,stroke-width:2px,color:#333
    classDef keras fill:#FFA726,stroke:#FB8C00,stroke-width:2px,color:#fff
    classDef huggingface fill:#A5D6A7,stroke:#388E3C,stroke-width:2px,color:#fff
    classDef opencv fill:#64B5F6,stroke:#1976D2,stroke-width:2px,color:#fff

    %% --- 1. Inputs Externos ---
    UserInput["INPUT <br> Usuario"]
    OutputDisplay["OUTPUT <br> Resultados en Pantalla"]

    %% --- Bloque 1: Pipeline de Entrenamiento (Python) ---
    subgraph B1 ["Bloque de Entrenamiento"]
        direction TB
        TF_Keras["TensorFlow / Keras <br> (CNNs)"]
        HF_Transformers["Hugging Face / Transformers <br> (NLP)"]
        OpenCV_Node["OpenCV <br> (Preprocesamiento de Imágenes y Vídeos)"]
        TF_Keras <--> HF_Transformers <--> OpenCV_Node
    end

    %% --- Bloque 2: Aplicación Android (On-Device) ---
    subgraph B2 ["Bloque de App Android"]
        direction TB
        App_UI["UI <br> (XML, Activities/Fragments)"]
        App_TFLite["Inferencia Local <br> (TensorFlow Lite)"]
        App_DB["Base de Datos Local <br> (Room/SQLite)"]

        App_UI --> App_TFLite
        App_TFLite --> App_DB
    end

    %% --- Bloque 3: Cloud Services (Backend) ---
    subgraph B3 ["Bloque de Cloud Services"]
        direction TB
        Cloud_Auth["Firebase Authentication"]
        Cloud_DB["Cloud Firestore"]
        Cloud_API["API Externas (Retrofit)"]

        Cloud_Auth <--> Cloud_DB <--> Cloud_API
    end

    %% --- Conexiones Verticales ---
    UserInput -->|Usa la App| App_UI
    B1 -->|Produce Modelo .tflite| App_TFLite
    App_UI -->|Sincroniza Datos| B3
    App_DB -->|Muestra Resultados| OutputDisplay

    %% --- Aplicación de Estilos ---
    class B1 blockPipeline
    class B2 blockApp
    class B3 blockCloud
    class UserInput,OutputDisplay io
    class TF_Keras keras
    class HF_Transformers huggingface
    class OpenCV_Node opencv
    class App_TFLite ml
    class App_DB db
    class Cloud_Auth cloudAuth
    class Cloud_DB cloudDB
    class Cloud_API cloudAPI