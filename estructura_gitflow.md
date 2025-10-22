# 🚀 Guía de Desarrollo: TFG DeepIris

Este documento describe la estructura del repositorio y el flujo de trabajo de Git (GitFlow) que se seguirá durante el desarrollo del proyecto.

---

## 1. 📂 Estructura del Repositorio

Este proyecto utiliza un enfoque de "monorepo" para mantener el código de la aplicación y el código del entrenamiento de modelos en un solo lugar, pero perfectamente aislados.

La estructura de carpetas principal es:

/TFG-DeepIris/  (Raíz del repositorio)

│

├── 📁 android-app/

│   ├── app/

│   ├── build.gradle.kts

│   ├── settings.gradle.kts

│   └── .gitignore  (Específico de Android)

│

├── 📁 ml-pipeline/

│   ├── data/

│   ├── notebooks/

│   ├── scripts/

│   └── exported_models/

│

├── 📁 docs/

│   └── (Diagramas, borradores de la memoria, etc.)

│

└── .gitignore      (Raíz: Ignora Python, .venv, .idea, etc.)

### Descripción de Carpetas

* **`/android-app/` 📱**
    Contiene el proyecto completo de Android Studio. Todos los archivos de configuración (`build.gradle.kts`, `settings.gradle.kts`) y el código fuente de la app (`app/src/main/`) residen aquí.

* **`/ml-pipeline/` 🐍**
    Contiene todo el código de Python para el entrenamiento y la exportación de los modelos de Machine Learning.
    * `data/`: Datasets (CSV, imágenes) para el entrenamiento.
    * `notebooks/`: Jupyter Notebooks para la exploración y experimentación.
    * `scripts/`: Scripts (`.py`) limpios para entrenar, evaluar y exportar.
    * `exported_models/`: Destino de los archivos `.tflite` finales que se copiarán a la app.

* **`/docs/` 📖**
    Carpeta para la documentación de apoyo, como los diagramas de arquitectura, capturas de pantalla o borradores de la memoria del TFG.

* **.gitignore (Raíz)**
    Este `.gitignore` principal ignora los archivos de `ml-pipeline` (como `__pycache__`, `.venv`) y los archivos de sistema (`.DS_Store`). El `.gitignore` dentro de `android-app` se encarga de ignorar los archivos de compilación de Android.

---

## 2. 🌿 Flujo de Trabajo de Git (GitFlow Simplificado)

Se utiliza una estrategia de ramas simple para mantener el historial limpio y asegurar que la rama `main` siempre sea estable.

### Los 3 Tipos de Ramas

1.  **`main` 🌳 (El Tronco Estable)**
    * **Propósito:** Es la versión de entrega. Solo contiene código que funciona, está probado y podría considerarse una "release".
    * **Regla:** **NUNCA** se hace `commit` directamente en `main`.

2.  **`develop` 🌿 (La Rama de Integración)**
    * **Propósito:** Es la rama de trabajo principal. Refleja el estado actual del desarrollo y contiene todas las tareas completadas del Sprint. Esta rama siempre debe compilar.
    * **Regla:** No se hacen `commits` directos. Se alimenta de las ramas `feature/`.

3.  **`feature/` 🌱 (Las Hojas de Trabajo)**
    * **Propósito:** Aquí es donde se realiza el 99% del trabajo. Cada *Issue* (tarea) del Sprint tendrá su propia rama `feature/`.
    * **Nomenclatura:** `feature/<ID-TAREA>-<descripcion-corta>`
    * **Ejemplo:** `feature/APP-001-setup-project`

### Procedimiento de Trabajo Estándar

Este es el ciclo de vida de cualquier tarea.

#### 1. Inicio de Tarea
(Ejemplo: Tarea `R&D-001`)

1.  Sincronizar la rama `develop` local.
    ```bash
    git checkout develop
    git pull origin develop
    ```
2.  Crear la nueva rama de trabajo (feature) desde `develop`.
    ```bash
    git checkout -b feature/R&D-001-tflite-spike
    ```

#### 2. Desarrollo (Commits)
1.  El trabajo se guarda en la rama `feature/` con `commits` pequeños y claros.
    ```bash
    git add .
    git commit -m "R&D-001: Añadida dependencia TFLite a build.gradle"
    ```
2.  La rama se sube a GitHub para tener una copia de seguridad.
    ```bash
    git push -u origin feature/R&D-001-tflite-spike
    ```

#### 3. Finalización de Tarea (Pull Request)
1.  Una vez completado el DoD (Definition of Done) de la tarea, se sube la rama a GitHub.
2.  En la web de GitHub, se crea un **"Pull Request" (PR)**.
3.  El PR se configura para fusionar:
    * `base: develop` <--- `compare: feature/R&D-001-tflite-spike`
4.  Tras la revisión, se selecciona **"Merge pull request"**.
5.  (Opcional) La rama `feature/` se puede eliminar desde GitHub.
6.  Antes de iniciar la siguiente tarea, se debe sincronizar `develop` localmente (volver al paso 1.1).