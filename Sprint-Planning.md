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

## Daily Scrum

**13 de septiembre:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Me puse en contexto con las consignas y evidencias para entender del todo el trabajo que tenemos para hacer. | Comenzaré con la primera tarea asignada (TK24) de la historia de usuario que tengo a mi cargo: la HU06 — Movimientos entre Sucursales. | No. |

| Candelaria Jazmín Barjollo |  |  |  |

| Miguel Ángel Flores Meehan |  |  |  |

| Virginia García | Estuve leyendo las especificaciones del proyecto, realicé documentación inicial en readme| Comenzaré con mis tareas asignadas | No termino de entender el alcance de los Sprints|

| Pedro González |  |  |  |

| Octavio Arnaudo | Realicé el setup inicial del repositorio GitHub, definí la estrategia de ramas (`main`/`develop`/`feature`) y estructuré el tablero Kanban y la Wiki (#TK28). | Vincularé la documentación del estándar IEEE830 en la Wiki (#TK29) y coordinaré la estructura de los Casos de Prueba con los integrantes. | No. |

---

**14 de septiembre:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Trabajé en mis tres tareas del Sprint 1: TK 24, 25 y 26. Las terminé. Tuve algunos  errores al mergear una rama con develop, ya que no tomaba los cambios. Se resolvió. En el campo de las cantidades de la activity movimientos entre sucursales, el color del texto que se ve en el teléfono conectado vía USB no coincide con el de pantalla (está demasiado tenue y no se ve). En la versión virtual se visualiza correctamente. No se resolvió. | Redactaré mis casos de prueba y trabajaré en el documento colectivo de políticas de seguridad. | No. |

| Candelaria Jazmín Barjollo |  |  |  |

| Miguel Ángel Flores Meehan |  |  |  |

| Virginia García |  Realicé mis tareas asignadas tk13 tk14 y tk15 | Empezaré con documentación y casos de prueba | pude resolver mis dudas de alcance,pero tuve algunos inconvenientes Proque me había olvidado de traer los cambios de Develop , pero lo pude solucionar. |

| Pedro González |  |  |  |

| Octavio Arnaudo | Enlacé la documentación IEEE830 en la Wiki (#TK29) y estructuré la plantilla para que todos los integrantes carguen sus test cases. | Consolidaré los 12 casos de prueba del equipo en la Wiki (#TK30) y redactaré el borrador del plan de seguridad enfocado en autenticación por JWT (#TK31). | No. |

---

**15 de septiembre:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Hice los casos de prueba de Movimientos entre sucursales (son 6> uno exitoso si los campos son válidos, cinco de posibles errores: si la sucursal de origen y destino es la misma, si no se selecciona ningún producto, si la cantidad ingresada es 0, o negativa, o no se selecciona ninguna cantidad). Los subí a la planilla del grupo. Modifiqué las columnas del kanban para que respondan a la consigna (renombré columna Backlog a Product Backlog, agregué columna ToDo (Sprint Backlog), borré columna ready (no la usamos y no la piden), agregué columna Testing (QA)). Reorganicé las carpetas del Drive del equipo para que el acceso a la información sea más fácil e intuitivo. | Actualizar casos de prueba: faltan capturas de pantalla.| No. |

| Candelaria Jazmín Barjollo |  |  |  |

| Miguel Ángel Flores Meehan |  |  |  |

| Virginia García | Estuve completando mis casos de prueba con capturas correspondientes| Realizaré últimos detalles  |  No|

| Pedro González |  |  |  |

| Octavio Arnaudo | Redacté el borrador del plan de ciberseguridad (#TK31) y consolidé la tabla general de Testing en la Wiki (#TK30). | Recopilar las capturas de pantalla de las 7 Activities de todo el equipo para estructurar el Anexo II del IEEE830 (#TK32). | No. |

---

**16 de septiembre:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Le di formato al documento de ciberseguridad e hice la presentación colectiva. Actualicé mi pestaña de la planilla de testing (movimientos entre sucursales). Me faltaba ejecutar las pruebas y poner las capturas de pantalla. Una de las pruebas diseñadas era probar el caso de que alguien quisiera ingresar un número negativo, se esperaba un mensaje diciendo "La cantidad ingresada debe ser mayor a cero". Pero el sistema no permite ingresar números negativo (no deja escribir el signo -). Puse el status como BLOCKED (primero puse fail pero como ni siquiera pude ejecutar la prueba, lo cambié). Y agregué el comentario sobre lo sucedido. El sistema tampoco permite ingresar números decimales. Eso es algo que deberíamos decidir como parte de las reglas del negocio, o al menos reconsiderarlo. Subí las dailys a la wiki. | Participar de la clase de Proyecto Integrador II.  | No. |

| Candelaria Jazmín Barjollo |  |  |  |

| Miguel Ángel Flores Meehan |  |  |  |

| Virginia García | Realice últimos detalles en wiki de dailys | nada |  No |

| Pedro González |  |  |  |

| Octavio Arnaudo | Ensamblé el Anexo II del IEEE830 con todas las capturas de pantalla del sistema (#TK32), revisé la entrega en la Wiki y dejé preparado el registro para la Sprint Review. | Participar de la clase de Proyecto Integrador II y liderar la revisión/retrospectiva del Sprint 1. | No. |

---


---

## Sprint Review

| Campo | Detalle |
|---|---|
| **Fecha** | A definir  |
| **Duración** | 2 horas |
| **Participantes** | Virginia García, Miguel Flores, Candelaria Barjollo, Aylén Bartolino Luna, Pedro González, Octavio Arnaudo |

**Funcionalidades presentadas:**


**Feedback recibido:**


---

## Sprint Retrospective

| Campo | Detalle |
|---|---|
| **Fecha** | 15 de septiembre de 2026 |
| **Duración** | 30 minutos |
| **Participantes** | Virginia García, Miguel Flores, Candelaria Barjollo, Aylén Bartolino Luna, Pedro González, Octavio Arnaudo |

**¿Qué salió bien?**

Salió la mayoría de las cosas bien, se mejoró la comunicación en general, lo técnico y pudimos entregar el MVP de las pantallas de la aplicación.
**¿Qué se puede mejorar?**

Se puede mejorar los tiempos de organización.
**¿Qué haremos diferente en el próximo sprint?**
En el próximo Sprint trataremos de mantenernos mejor organizados en cuanto a todo el proyecto.


---

## 📅 Sprint 2
*   **Fecha Estimada:** 
*   **Foco:** 

---

[Volver al Home](Home.md)
