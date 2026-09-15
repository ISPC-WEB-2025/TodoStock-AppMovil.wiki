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

| Virginia García |  |  |  |

| Pedro González |  |  |  |

| Octavio Arnaudo |  |  |  |

---

**14 de septiembre:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Trabajé en mis tres tareas del Sprint 1: TK 24, 25 y 26. Las terminé. Tuve algunos  errores al mergear una rama con develop, ya que no tomaba los cambios. Se resolvió. En el campo de las cantidades de la activity movimientos entre sucursales, el color del texto que se ve en el teléfono conectado vía USB no coincide con el de pantalla (está demasiado tenue y no se ve). En la versión virtual se visualiza correctamente. No se resolvió. | Redactaré mis casos de prueba y trabajaré en el documento colectivo de políticas de seguridad. | No. |

| Candelaria Jazmín Barjollo |  |  |  |

| Miguel Ángel Flores Meehan |  |  |  |

| Virginia García |  |  |  |

| Pedro González |  |  |  |

| Octavio Arnaudo |  |  |  |

---

**15 de septiembre:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Hice los casos de prueba de Movimientos entre sucursales (son 6> uno exitoso si los campos son válidos, cinco de posibles errores: si la sucursal de origen y destino es la misma, si no se selecciona ningún producto, si la cantidad ingresada es 0, o negativa, o no se selecciona ninguna cantidad). Los subí a la planilla del grupo. Modifiqué las columnas del kanban para que respondan a la consigna (renombré columna Backlog a Product Backlog, agregué columna ToDo (Sprint Backlog), borré columna ready (no la usamos y no la piden), agregué columna Testing (QA)). Reorganicé las carpetas del Drive del equipo para que el acceso a la información sea más fácil e intuitivo. | Actualizar casos de prueba: faltan capturas de pantalla.| No. |

| Candelaria Jazmín Barjollo |  |  |  |

| Miguel Ángel Flores Meehan |  |  |  |

| Virginia García |  |  |  |

| Pedro González |  |  |  |

| Octavio Arnaudo |  |  |  |

---

**16 de septiembre:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Le di formato al documento de ciberseguridad e hice la presentación colectiva. Actualicé mi pestaña de la planilla de testing (movimientos entre sucursales). Me faltaba ejecutar las pruebas y poner las capturas de pantalla. Una de las pruebas diseñadas era probar el caso de que alguien quisiera ingresar un número negativo, se esperaba un mensaje diciendo "La cantidad ingresada debe ser mayor a cero". Pero el sistema no permite ingresar números negativo (no deja escribir el signo -). Puse el status como BLOCKED (primero puse fail pero como ni siquiera pude ejecutar la prueba, lo cambié). Y agregué el comentario sobre lo sucedido. El sistema tampoco permite ingresar números decimales. Eso es algo que deberíamos decidir como parte de las reglas del negocio, o al menos reconsiderarlo. Subí las dailys a la wiki. | Participar de la clase de Proyecto Integrador II.  | No. |

| Candelaria Jazmín Barjollo |  |  |  |

| Miguel Ángel Flores Meehan |  |  |  |

| Virginia García |  |  |  |

| Pedro González |  |  |  |

| Octavio Arnaudo |  |  |  |

---


---

## Sprint Review

| Campo | Detalle |
|---|---|
| **Fecha** | 12 de mayo de 2026 |
| **Duración** | 2 horas |
| **Participantes** | Virginia García, Miguel Flores, Candelaria Barjollo, Aylén Bartolino Luna, Pedro González, Tomás Huespe |

**Funcionalidades presentadas:**
- Dashboard del administrador: gestión de stock con operaciones de consulta, edición y eliminación, indicador visual de stock bajo y contador de registros.
- Dashboard del vendedor: vista diferenciada según rol de usuario.
- Registro e inicio de sesión: formulario de autenticación con validaciones.

**Feedback recibido:**
- Pendiente de recibir por parte del docente al momento de la entrega. Se incorporará en el inicio del Sprint 2.

---

## Sprint Retrospective

| Campo | Detalle |
|---|---|
| **Fecha** | 12 de mayo de 2026 |
| **Duración** | 30 minutos |
| **Participantes** | Virginia García, Miguel Flores, Candelaria Barjollo, Aylén Bartolino Luna, Pedro González, Tomás Huespe |

**¿Qué salió bien?**
- La comunicación entre integrantes fue fluida y constante durante todo el sprint.
- Los mensajes de commit fueron descriptivos y permitieron entender los cambios sin necesidad de revisar el código completo.
- La división de tareas por ramas `feature/` funcionó correctamente y permitió trabajar en paralelo sin bloquearse mutuamente.
- Los problemas técnicos (como la configuración de CORS) se resolvieron de forma colaborativa y rápida.

**¿Qué se puede mejorar?**
- El tablero de tareas y los issues en GitHub no se actualizaron en tiempo real durante el sprint; se completaron de forma retroactiva al final.
- La sincronización de horarios entre integrantes generó algunas demoras en la revisión de Pull Requests.

**¿Qué haremos diferente en el próximo sprint?**
- Traer siempre los últimos cambios de `develop` antes de comenzar a trabajar en la rama propia (`git pull origin develop`) para evitar conflictos al momento de mergear.
- Actualizar el tablero de issues y el board en el momento en que se inicia o completa cada tarea, no al final del sprint.
- Establecer un tiempo máximo de 24 horas para revisar y aprobar Pull Requests entre integrantes.


---

## 📅 Sprint 2: Integración API REST y Lógica Atómica
*   **Fecha Estimada:** 20/09/2026 (A confirmar)
*   **Foco:** Retrofit, JWT, Modo Offline, Escaneo Cámara.

---

[Volver al Home](Home.md)
