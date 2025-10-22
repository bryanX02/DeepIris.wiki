# Consideraciones Éticas y Legales

Dada la naturaleza del proyecto **DeepIris**, que implica el procesamiento de datos personales y el uso de Inteligencia Artificial para analizar contenido potencialmente sensible, es fundamental establecer un marco de cumplimiento normativo desde el inicio (motivación impulsada por la asignatura de Ética de Datos e IA).

Las dos regulaciones europeas clave que impactan este TFG son el **Reglamento General de Protección de Datos (RGPD)** y la **Ley de Inteligencia Artificial de la UE (AI Act)**.

**Descargo de Responsabilidad:** Este documento representa el análisis de cumplimiento realizado para un Trabajo de Fin de Grado y no constituye una auditoría legal formal.

---

## 1. Reglamento General de Protección de Datos (RGPD)

El RGPD (Reglamento (UE) 2016/679) se aplica porque la aplicación accederá y procesará **datos personales** (fotos, vídeos, textos) almacenados en el dispositivo del usuario.

### Artículos Clave que Afectan al Proyecto

* **Art. 5: Principios del tratamiento:** Exige que los datos sean tratados de manera lícita, leal y transparente, con fines determinados (**limitación de la finalidad**) y procesando solo los datos estrictamente necesarios (**minimización de datos**).
* **Art. 6: Licitud del tratamiento:** Necesitamos una base legal. Para esta app, la única base viable es el **consentimiento explícito** del interesado (el usuario).
* **Art. 9: Tratamiento de categorías especiales de datos:** Este es el artículo más crítico para DeepIris. El proyecto busca "contenido sensible, potencialmente ilegal". Esto puede incluir datos que revelen el origen étnico, opiniones políticas, salud, vida sexual o condenas penales. El procesamiento de estos datos está *prohibido* por defecto.
    * **Excepción (Art. 9.2.a):** La prohibición se levanta si "el interesado dio su **consentimiento explícito** para el tratamiento de dichos datos".
* **Art. 25: Protección de datos desde el diseño y por defecto (Privacy by Design):** Nos obliga a implementar medidas técnicas y organizativas (como la arquitectura de la app) para garantizar la privacidad *antes* de empezar a procesar datos.
* **Art. 32: Seguridad del tratamiento:** Exige medidas para garantizar un nivel de seguridad adecuado al riesgo (ej. cifrado, seudonimización).

### Medidas de Cumplimiento (RGPD)

Para cumplir con el RGPD, DeepIris adoptará un enfoque de **"Privacidad por Diseño" (Art. 25)** como pilar fundamental:

1.  **Procesamiento 100% Local (On-Device):** Esta es la medida de seguridad y minimización más importante. Los archivos del usuario (fotos, textos, vídeos) **nunca abandonarán el dispositivo**. El análisis se realizará íntegramente usando TensorFlow Lite de forma local.
2.  **Consentimiento Explícito (Art. 6 y 9):**
    * En la primera apertura, la app mostrará una pantalla de consentimiento clara e inequívoca.
    * Esta pantalla explicará qué datos se analizarán (fotos, textos) y con qué única finalidad (detección de contenido).
    * El usuario deberá marcar activamente una casilla ("Opt-in") para aceptar. La app no funcionará sin este consentimiento.
3.  **Minimización de Datos (Art. 5):**
    * La app solo solicitará permisos para acceder a los archivos multimedia.
    * No se recopilará ninguna telemetría, dato de uso o identificador personal que no sea estrictamente necesario para la autenticación (si se implementa Firebase Auth).
4.  **Transparencia en la Nube (Firebase):**
    * Si se utiliza Firebase (Auth y Firestore), la Política de Privacidad especificará *exactamente* qué se sube a la nube.
    * **Aclaración:** Solo se sincronizarán datos de autenticación (UID, email) y configuraciones o resultados generados (ej. "Imagen X marcada"), **nunca el archivo personal original**.
5.  **Seguridad (Art. 32):** Cualquier dato almacenado en la base de datos local (Room/SQLite) o remota (Firestore) que sea sensible (ej. el *resultado* de un análisis) se almacenará de forma que se proteja su confidencialidad.

---

## 2. Ley de Inteligencia Artificial de la UE (AI Act)

El Reglamento de IA de la UE clasifica los sistemas de IA según su riesgo. El cumplimiento depende de la categoría de riesgo en la que se clasifique DeepIris.

### Clasificación de Riesgo del Proyecto

La AI Act define 4 niveles: Inaceptable, Alto, Limitado y Mínimo.

* **Riesgo Alto (Art. 6):** Incluye sistemas usados en ámbitos como la aplicación de la ley (law enforcement), gestión de infraestructuras críticas, o identificación biométrica remota en espacios públicos.
* **Riesgo Limitado (Art. 52):** Incluye sistemas que interactúan con humanos (chatbots) o generan contenido (deepfakes), los cuales están sujetos a **obligaciones de transparencia**.

Nuestra autoevaluación (provisional) sitúa a **DeepIris en la categoría de Riesgo Limitado o Mínimo**.

* **Justificación:** Aunque analiza contenido "sensible", no es un sistema de "aplicación de la ley" (no denuncia automáticamente), ni de "identificación biométrica" para vigilancia. Es una herramienta de productividad/seguridad personal para que un individuo gestione *sus propios* datos, similar a un filtro de spam o un antivirus.

### Medidas de Cumplimiento (AI Act)

Incluso clasificándolo como Riesgo Limitado, debemos cumplir con las siguientes obligaciones:

1.  **Transparencia (Art. 52):**
    * El usuario debe ser informado de que la detección de contenido se realiza mediante un sistema de Inteligencia Artificial.
    * La UI (interfaz de usuario) indicará claramente que los resultados son generados por un modelo de ML y que, por tanto, **pueden existir falsos positivos o falsos negativos**.
2.  **Gobernanza de Datos (Principio - Art. 10):**
    * Aunque el Art. 10 aplica a sistemas de Alto Riesgo, adoptaremos sus principios.
    * Durante el **entrenamiento de los modelos** (el *pipeline* de Python), nos comprometeremos a utilizar *datasets* de la mayor calidad posible, velando por que sean representativos y se evalúe activamente la presencia de sesgos (bias).
3.  **Robustez (Principio - Art. 15):**
    * Como parte de los objetivos del TFG, se realizará una evaluación exhaustiva de la precisión, *recall* y *F1-score* de los modelos.
    * Esto garantiza que el sistema de IA tenga un nivel de robustez y precisión documentado antes de ser "desplegado" en la app.