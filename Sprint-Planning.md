# Registros de Sprint Planning

## 📅 Sprint 1: Layouts, Navegación e Inyección Mock
*   **Fecha de Ceremonia:** 05/09/2026
*   **Facilitador:** Octavio Arnaudo
*   **Participantes:** Virginia G., Aylén B., Miguel F., Candelaria B., Pedro G., Octavio A.

### 🎯 Objetivos del Sprint
Construir la interfaz nativa funcional con datos de prueba, validando la navegación fluida entre las 7 pantallas principales y preparando los cimientos para la conexión API.

### 📊 Compromiso del Sprint
*   **Story Points Totales:** 31 SP
*   **Historias Seleccionadas:** #US01, #US02, #US03, #US04 (Parte UI), #US05 (Parte UI).

### 🏷️ Asignación de Tareas
*   **Miguel Flores:** #TK01, #TK02, #TK03, #TK04 (7 SP)
*   **Candelaria Barjollo:** #TK08, #TK09, #TK10, #TK11 (5 SP)
*   **Virginia Garcia:** #TK13, #TK14, #TK15 (5 SP)
*   **Pedro Gonzalez:** #TK18, #TK19, #TK21, #TK22 (5 SP)
*   **Aylen Bartolino Luna:** #TK24, #TK25, #TK26 (4 SP)
*   **Octavio Arnaudo:** #TK30, #TK31, #TK32 (5 SP)

### 📂 Registro de Acuerdos y Documentación de Trabajo
Para consultar el registro preliminar de debates, minutas informales de reuniones, seguimiento por mensajería y capturas de acuerdos técnicos del equipo:

👉 **[Acceso a la carpeta de evidencias y bitácora en Google Drive](https://drive.google.com/drive/folders/1NjZSN8N1NKoZHLnUN2Um1jtA62Ap6t2b)**

👉 **[Acceso a la issue de Planning poker](https://github.com/orgs/ISPC-WEB-2025/projects/18?pane=issue&itemId=249596982)**

ADJUNTAR CAPTURA DE LA VOTACIÓN EN LOS COMENTARIOS??

---

## Daily Scrum

**10 de septiembre:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna |---| Crearé la issue de la ceremonia de planning poker con la descripción inicial y haré mi votación de puntos de estimación para las historias de usuario de este sprint. Esperaré a que mis compañeros hagan sus votaciones para poder iniciar el consenso. Dejo preparada la tabla en un comentario para llenar con las votaciones de todos y completar la estimación final. Dejaré linkeada la issue en la wiki del repositorio. Daré aviso en el grupo de whatsapp. Registro esto en la daily (dejo preparada la tabla para que mis compañeros llenen sus campos).| No puedo dar por terminada la tarea hasta que el resto de mis compañeros voten y debatamos las estimaciones de cada HU.|
| Candelaria Jazmín Barjollo |---|---|---|
| Miguel Ángel Flores Meehan |---|---|---|
| Virginia García |---|---|---|
| Pedro González |---|---|---|
| Octavio Arnaudo | Analicé las Historias de Usuario para definir mis criterios de estimación. | Participaré de la ceremonia de Planning Poker registrando mis votaciones iniciales de estimación en el Issue y avanzaré con el esquema de ramas en GitHub (#TK28). | Ninguno. |

---

**13 de septiembre:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Me puse en contexto con las consignas y evidencias para entender del todo el trabajo que tenemos para hacer. | Comenzaré con la primera tarea asignada (TK24) de la historia de usuario que tengo a mi cargo: la HU06 — Movimientos entre Sucursales. | No. |
| Candelaria Jazmín Barjollo | Definí y ajusté la paleta de colores base en `colors.xml` e inicié el maquetado de selección de sucursales (#TK08, #TK09). | Trabajaré en mis tareas asignadas (layout de sucursales, adapter y navegación) para dejarlas finalizadas. | No. (Tuve unos errores en un merge que pude resolver rápidamente). |
| Miguel Ángel Flores Meehan | Realicé la inicialización del proyecto Android, ajustes de compatibilidad en Gradle (`build.gradle`), configuración de `AndroidManifest`, Splash y base de Login (`#TK01`). Implementé paleta de colores base y estilos de botones/inputs (`#TK01`). | Desarrollar la pantalla y lógica de Login con validaciones `setError` y `TextInputLayout` con toggle de contraseña (`#TK01`). Diseñar el hub de Menú Principal (`#TK02`) y definir el contrato de navegación por Intents (`#TK04`). | No. |
| Virginia García | Estuve leyendo las especificaciones del proyecto, realicé documentación inicial en readme. | Comenzaré con mis tareas asignadas. | No termino de entender el alcance de los Sprints. |
| Pedro González | Me puse en contexto con los requerimientos generales del proyecto y las historias de usuario asignadas. | Iniciar el diseño y maquetado de la pantalla de Contacto (`activity_contacto.xml`, #TK18). | No. |
| Octavio Arnaudo | Realicé el setup inicial del repositorio GitHub, definí la estrategia de ramas (main/develop/feature) y estructuré el tablero Kanban y la Wiki (#TK28). | Vincularé la documentación del estándar IEEE830 en la Wiki (#TK29) y coordinaré la estructura de los Casos de Prueba con los integrantes. | No. |

---

**14 de septiembre:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Trabajé en mis tres tareas del Sprint 1: TK 24, 25 y 26. Las terminé. Tuve algunos errores al mergear una rama con develop, ya que no tomaba los cambios. Se resolvió. En el campo de las cantidades de la activity movimientos entre sucursales, el color del texto que se ve en el teléfono conectado vía USB no coincide con el de pantalla (está demasiado tenue y no se ve). En la versión virtual se visualiza correctamente. No se resolvió. | Redactaré mis casos de prueba y trabajaré en el documento colectivo de políticas de seguridad. | No. |
| Candelaria Jazmín Barjollo | Trabajé en mis tareas asignadas y las terminé. No tuve grandes conflictos, salvo unos errores en un merge que pude resolver rápidamente. | Diseñaré y probaré mis casos de prueba documentando los resultados. También completaré parte de la documentación sobre las políticas de seguridad. | No. |
| Miguel Ángel Flores Meehan | Completé el Login con validaciones de campos (`#TK01`), el layout del Menú Principal (`#TK02`) y su controlador con constantes de navegación (`#TK04`). Implementé el GitHub Action para notificaciones de merges a `develop` (`#TK33`) y realicé merges de PRs del equipo. | Diseñar mis casos de prueba de Login y Menú Principal para entregárselos a Virginia para su testeo cruzado, y brindar soporte con el contrato de navegación. | No. |
| Virginia García | Realicé mis tareas asignadas tk13 tk14 y tk15. | Empezaré con documentación y casos de prueba (ejecutando también las pruebas de los casos diseñados por Miguel). | Pude resolver mis dudas de alcance, pero tuve algunos inconvenientes porque me había olvidado de traer los cambios de Develop, pero lo pude solucionar. |
| Pedro González | Diseñé el layout de Contacto (`activity_contacto.xml`, #TK18). | Implementar la lógica de envío de mensajes con confirmación vía Toast en `ContactoActivity` (#TK19). | No. |
| Octavio Arnaudo | Enlacé la documentación IEEE830 en la Wiki (#TK29) y estructuré la plantilla para que todos los integrantes carguen sus test cases. | Consolidaré los 12 casos de prueba del equipo en la Wiki (#TK30) y redactaré el borrador del plan de seguridad enfocado en autenticación por JWT (#TK31). | No. |

---

**15 de septiembre:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Hice los casos de prueba de Movimientos entre sucursales (son 6> uno exitoso si los campos son válidos, cinco de posibles errores: si la sucursal de origen y destino es la misma, si no se selecciona ningún producto, si la cantidad ingresada es 0, o negativa, o no se selecciona ninguna cantidad). Los subí a la planilla del grupo. Modifiqué las columnas del kanban para que respondan a la consigna (renombré columna Backlog a Product Backlog, agregué columna ToDo (Sprint Backlog), borré columna ready (no la usamos y no la piden), agregué columna Testing (QA)). Reorganicé las carpetas del Drive del equipo para que el acceso a la información sea más fácil e intuitivo. | Actualizar casos de prueba: faltan capturas de pantalla. | No. |
| Candelaria Jazmín Barjollo | Diseñé y probé mis casos de prueba documentando los resultados. También completé parte de la documentación sobre las políticas de seguridad. | Completar documentación restante como dailys, realizar el módulo 3 del curso de ciberseguridad en Cisco y solucionar conflictos de versiones previos al merge final. | No tuve conflictos. |
| Miguel Ángel Flores Meehan | Diseñé mis casos de prueba de Login y Menú Principal (los cuales testeó Virginia). Apoyé a compañeros en la resolución de dudas sobre navegación por Intent y resolución de conflictos de ramas con `develop`. | Ejecutar el testeo de los casos de prueba diseñados por Virginia (módulo de Stock), revisar y mergear los PRs pendientes (#37, #39, #41) y coordinar el merge final a `main`. | No. |
| Virginia García | Estuve completando mis casos de prueba con capturas correspondientes (testeé los casos de Miguel y diseñé los míos para que él los testee). | Realizaré últimos detalles. | No. |
| Pedro González | Implementé la lógica con Toast en `ContactoActivity` (#TK19) e inicié el layout de carga de producto (#TK21). | Finalizar la validación de campos vacíos en `CargaProductoActivity` (#TK22) y abrir los Pull Requests correspondientes. | No. |
| Octavio Arnaudo | Redacté el borrador del plan de ciberseguridad (#TK31) y consolidé la tabla general de Testing en la Wiki (#TK30). | Recopilar las capturas de pantalla de las 7 Activities de todo el equipo para estructurar el Anexo II del IEEE830 (#TK32). | No. |

---

**16 de septiembre:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Le di formato al documento de ciberseguridad e hice la presentación colectiva. Actualicé mi pestaña de la planilla de testing (movimientos entre sucursales). Me faltaba ejecutar las pruebas y poner las capturas de pantalla. Una de las pruebas diseñadas era probar el caso de que alguien quisiera ingresar un número negativo, se esperaba un mensaje diciendo "La cantidad ingresada debe ser mayor a cero". Pero el sistema no permite ingresar números negativo (no deja escribir el signo -). Puse el status como BLOCKED (primero puse fail pero como ni siquiera pude ejecutar la prueba, lo cambié). Y agregué el comentario sobre lo sucedido. El sistema tampoco permite ingresar números decimales. Eso es algo que deberíamos decidir como parte de las reglas del negocio, o al menos reconsiderarlo. Subí las dailys a la wiki. | Participar de la clase de Proyecto Integrador II. | No. |
| Candelaria Jazmín Barjollo | Solucioné algunos conflictos de versiones antes de realizar el merge final a main. Completé el módulo 3 de ciberseguridad y terminé de documentar mi trabajo diario. Grabé el video demostrativo de la app. | Participar de la clase de Proyecto Integrador II y colaborar en la Sprint Review / Retrospectiva. | No tuve conflictos. |
| Miguel Ángel Flores Meehan | Ejecuté y documenté las pruebas de los casos diseñados por Virginia. Resolví conflictos y mergeé los PRs de Contacto y Carga de Producto (#37, #39, #41), y realicé el merge final de `develop` a `main` (PR #44), verificando que el proyecto compile limpiamente y generando el APK funcional. | Participar de la clase de Proyecto Integrador II, colaborar en la presentación de la demo del Sprint 1 y formar parte de la Retrospectiva del equipo. | No. |
| Virginia García | Realicé últimos detalles en wiki de dailys y consolidación de documentación. | Participar de la clase de Proyecto Integrador II. | No. |
| Pedro González | Completé las validaciones de campos en `CargaProductoActivity` (#TK22), resolví los conflictos y subí los cambios para su merge a `develop`. | Participar de la clase de Proyecto Integrador II y en la Sprint Review. | No. |
| Octavio Arnaudo | Ensamblé el Anexo II del IEEE830 con todas las capturas de pantalla del sistema (#TK32), revisé la entrega en la Wiki y dejé preparado el registro para la Sprint Review. | Participar de la clase de Proyecto Integrador II y liderar la revisión/retrospectiva del Sprint 1. | No. |

---

## Sprint Review
| Campo | Detalle |
|---|---|
| **Fecha** | 16 de septiembre de 2026 |
| **Duración** | 2 horas |
| **Participantes** | Virginia García, Miguel Flores, Candelaria Barjollo, Aylén Bartolino Luna, Pedro González, Octavio Arnaudo, Docentes / Stakeholders (Cátedra Proyecto Integrador II) |

### Funcionalidades presentadas:

> 📹 [Ver Video Demostrativo de la Aplicación en Ejecución](https://drive.google.com/file/d/102aFGp2bT5qpjoBdvAve6w-1SrNy6dgX/view?usp=sharing)

Se presentó el **Incremento / MVP funcional del Sprint 1 (v1.0)** en Android (Java nativo), con la arquitectura base de navegación desacoplada y las 7 pantallas operativas con datos mock y validaciones:
1. **Autenticación y Menú Principal (`US01` / Miguel Flores):**
   - `LoginActivity`: Formulario con `TextInputLayout`, toggle interactivo de contraseña y validación en tiempo real con `setError` ante campos vacíos.
   - `MenuPrincipalActivity`: Hub central con Toolbar personalizada, botón de cierre de sesión y contrato público de navegación (`Intent.putExtra`) hacia las 5 pantallas del sistema.
2. **Selección de Sucursal (`US02` / Candelaria Barjollo):**
   - `SeleccionSucursalActivity`: Selector con lista/spinner poblado mediante `SucursalAdapter` (datos mock), retorno fluido al menú y propagación del `sucursal_id` hacia las pantallas dependientes.
   - Definición e implementación de la paleta de colores y recursos visuales unificados en `colors.xml` (`#TK08`).
3. **Gestión / Consulta de Stock (`US03` / Virginia García):**
   - `GestionStockActivity`: Lista reactiva con `RecyclerView` y tarjetas personalizadas (`item_stock.xml`) que muestran productos y stock por sucursal con scroll fluido y botón de retroceso.
4. **Contacto Institucional (`US04` / Pedro González):**
   - `ContactoActivity`: Formulario de soporte (nombre, email y mensaje) con botón de envío y feedback visual mediante mensaje interactivo `Toast`.
5. **Carga de Producto (`US05` / Pedro González):**
   - `CargaProductoActivity`: Formulario de alta de productos con inputs tipados (texto y numérico para precios) y validación estricta que impide el guardado si hay campos obligatorios vacíos.
6. **Movimientos entre Sucursales (`US06` / Aylén Bartolino Luna):**
   - `MovimientosActivity`: Selectores independientes de sucursal origen y destino con validación de reglas de negocio (bloqueo si origen = destino o si cantidad ≤ 0).
7. **Documentación, Calidad y CI/CD (Octavio Arnaudo y equipo):**
   - Repositorio estructurado con Gitflow (`main`, `develop`, `release/v1.0`).
   - GitHub Action automatizado para notificaciones de merges en `develop` (`#TK33`).
   - Wiki consolidada con vinculación del estándar IEEE830, Anexo II de capturas de interfaz, borrador de ciberseguridad (justificación de JWT) y matriz con los 12 casos de prueba ejecutados.

### Feedback recibido:

- **Aspectos positivos:**
  - Se completó el 100% de las Historias de Usuario planificadas para el Sprint 1.
  - La navegación entre Activities es fluida y el diseño es homogéneo en toda la aplicación gracias al uso centralizado de estilos y paleta de colores.
  - Las validaciones locales en formularios impiden estados inconsistentes antes del envío de datos.
- **Observaciones y ajustes para el Sprint 2:**
  - Ajustar el contraste de color de texto en inputs numéricos en ciertos dispositivos físicos para que no dependa del modo oscuro/claro del sistema operativo.
  - Definir a nivel reglas de negocio si el inventario admitirá cantidades fraccionarias/decimales (ej. peso/volumen) o únicamente enteros.
  - Dejar preparados los repositorios locales para reemplazar los adaptadores mock por la integración real con los endpoints de la API REST en Django (Retrofit + OkHttp) y la persistencia segura del token JWT en `EncryptedSharedPreferences`.


---

## Sprint Retrospective
| Campo | Detalle |
|---|---|
| **Fecha** | 15 de septiembre de 2026 |
| **Duración** | 30 minutos |
| **Participantes** | Virginia García, Miguel Flores, Candelaria Barjollo, Aylén Bartolino Luna, Pedro González, Octavio Arnaudo |
### ¿Qué salió bien?
- **Entrega a tiempo del MVP:** Se logró compilar y desplegar con éxito el APK funcional con las 7 pantallas comprometidas en el Sprint Backlog.
- **Trabajo en equipo y pruebas cruzadas (Peer Testing):** La dinámica donde un integrante diseñaba los casos de prueba y otro los ejecutaba (ej. Miguel y Virginia) mejoró la detección de errores en UI y ciclo de vida de las Activities.
- **Adopción de buenas prácticas de Git:** El flujo de ramas y el contrato de navegación temprano facilitó que cada desarrollador programara su pantalla en paralelo sin bloquearse mutuamente.
- **Documentación completa:** La Wiki y el Drive quedaron actualizados con el IEEE830, el plan de ciberseguridad y las evidencias de testing requeridas por la cátedra.
### ¿Qué se puede mejorar?
- **Distribución temporal del trabajo:** En los primeros días del sprint hubo menor avance visible y la integración final y resolución de conflictos de merge se concentraron hacia los últimos dos días.
- **Sincronización frecuente con `develop`:** Algunos integrantes trabajaron con ramas locales desactualizadas, lo que derivó en conflictos evitables al abrir los Pull Requests.
- **Definición temprana de casos de borde:** Ciertas restricciones de UI (como el bloqueo de decimales en campos numéricos o el contraste en dispositivos físicos) se detectaron recién en la fase de QA.
### ¿Qué haremos diferente en el próximo sprint?
1. **Merges continuos y más pequeños:** Promover integraciones a `develop` más frecuentes y obligar al pull diario de `develop` antes de iniciar cualquier desarrollo.
2. **Refinar la estimación de Story Points:** Al entrar al Sprint 2 (conexión con API REST y JWT), se evaluará la complejidad técnica con mayor margen para prever posibles demoras en la configuración de Retrofit y manejo de errores de red.
3. **Checkpoints intermedios de integración:** Establecer una prueba de integración a mitad de sprint (en lugar de solo al final) para asegurar que el backend y frontend se acoplen de manera progresiva.


---

## 📅 Sprint 2
*   **Fecha Estimada:** 
*   **Foco:** 

---

[Volver al Home](Home.md)
