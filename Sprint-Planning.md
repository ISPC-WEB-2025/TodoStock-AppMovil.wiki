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

**4 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Inicié con los primeros pasos del sprint: revisé los requerimientos y empecé a analizar las entidades del sistema para diseñar el DER. | Continuar con el diseño del Diagrama Entidad-Relación (DER). | No. |
| Candelaria Jazmín Barjollo | Reunión inicial del Sprint con mis compañeros, profundizamos en las consignas propuestas por los profesores y comenzamos a trabajar en las bases del proyecto. | Redacción de H-US basándome en RF y RNF. | No. |

---

**5 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Avancé con el diseño del DER, definiendo entidades, atributos y relaciones principales. | Terminar el DER y elaborar el Modelo Relacional, revisando coherencia entre ambos diagramas. Discutir con mis compañeros cosas que haya que corregir. | No. |
| Candelaria Jazmín Barjollo | Redacté las historias de usuario, principalmente la US-01 de Alta de Producto. | Arrancar a pensar cómo estructurar el componente del formulario para desarrollar la H-US 01. | No. |

---

**6 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Terminé la primera versión del DER y el Modelo Relacional. Los subí al repositorio en la carpeta Docs/Diagrams/. Creé el script SQL con las tablas, claves foráneas y datos de prueba. Implementé las clases Producto y Categoria en models.py y los serializers correspondientes. | Implementar los endpoints CRUD para Producto y Categoria y configurar las rutas de la API. | No. |

---

**7 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Aylén Bartolino Luna | Implementé los endpoints CRUD completos para Producto y Categoria y configuré sus rutas en la API REST. | Armar la estructura base del proyecto Angular: carpetas de models, services, components y routing. Configurar el sistema de ruteo centralizado. | No. |
| Tomás Agustín Huespe | Estuve en espera para asignación de tareas. | Mover la view de la landing page que originalmente estaba en el componente app hacia el componente home, y mover los estilos hacia `styles.css` haciéndolos globales. | No. |

---

**8 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Virginia García | Revisé la estructura del proyecto y las tareas asignadas al Integrante 3 para planificar el trabajo del sprint. | Comenzar la redacción del documento de gestión del proyecto: definición, contexto, viabilidad técnica y económica. | No. |
| Aylén Bartolino Luna | Creé la estructura base del proyecto Angular con las carpetas models, services, components y routing, y configuré el sistema de ruteo centralizado. | Crear la Wiki del repositorio en GitHub con las páginas de Home, pasos de instalación, documentación, ceremonias Scrum e integrantes del equipo. Subir el DER y el Modelo Relacional a la wiki. | No. |
| Candelaria Jazmín Barjollo | Observé cómo están organizados los endpoints del backend para saber qué necesito consumir desde el formulario. | Empezar con el HTML del formulario de Alta de Producto. | No. |
| Tomás Agustín Huespe | Moví la view de la landing page de `app.component` hacia `home.component`. | Hacer push de los cambios de ayer y crear el componente de registro. Empezar a trabajar sobre el template de las páginas de login y registro, dándoles su estructura, estilizado y funcionalidades. | No. |

---

**9 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Virginia García | Redacté la sección 1 (Definición y contexto) y la sección 2 (Viabilidad técnica y económica) del documento de gestión del proyecto. | Continuar con la sección 3 (Alcance) y la sección 4 (Objetivos SMART) del documento. | No. |
| Miguel Flores | Revisión de PRs de Aylén. | Correcciones en la BD, arrancar con el backend. | No. |
| Pedro González | Revisé el modelo de base de datos y planifiqué el endpoint del vendedor. | Crear la app `vendedor` en Django con modelos y serializer. | No. |
| Candelaria Jazmín Barjollo | Comencé con el formulario, armé la estructura básica del HTML con Bootstrap. | Seguir con el componente, conectar los campos al modelo y vincular el servicio. | No. |
| Tomás Agustín Huespe | Comencé con las páginas de login y registro. | Agregar dos nuevos servicios para realizar autenticación básica: `temp-users.service` con credenciales de usuarios ficticios y `user-auth.service` que realiza la autenticación de los datos ingresados. | No. |

---

**10 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Virginia García | Completé las secciones 3 (Alcance) y 4 (Objetivos SMART) del documento de gestión. Configuré el entorno de trabajo e implementé los endpoints PUT y DELETE para StockSucursal con los códigos HTTP correctos y configuré CORS. | Conectar los botones Editar y Eliminar con el backend y crear el formulario reactivo de edición de stock. Continuar con la documentación técnica del sprint. | No. |
| Miguel Flores | Aprobé PRs de Aylén. Correcciones en la base de datos (UNIQUE KEY, cambios en script SQL). | Continuar backend y arrancar frontend. | No. |
| Pedro González | Creé la app `vendedor` con modelos y serializer. | Implementar la view y las rutas del endpoint GET `/api/vendedor/productos/` y pushear la rama. | No. |
| Candelaria Jazmín Barjollo | Continué con el formulario y trabajé en cargar las categorías desde el backend. | Seguir con el componente, conectar los campos al modelo y vincular el servicio. | No. |
| Tomás Agustín Huespe | Creé los servicios usados en login y registro. | Corregir problemas de estilizado en la página de registro y agregar un módulo de validación para el formulario de registro, validando los campos `contraseña` y `confirmar contraseña`. | No. |

---

**11 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Virginia García | Conecté los botones Editar y Eliminar con el backend. Implementé el formulario reactivo de edición de stock con validaciones. Mejoré los estilos del dashboard y apliqué diseño responsivo con breakpoints en 768px y 480px. | Redactar la documentación técnica del sprint: criterios de aceptación, sprint review, retrospectiva y daily scrums. | No. |
| Aylén Bartolino Luna | Corregí el DER y Modelo Relacional según devoluciones del profesor. Reemplacé emoticones por íconos SVG en la home y ajusté styles.css. Corregí detalles en textos de temp-users.service.ts y register.component.ts. | Revisar pendientes del sprint y preparar material para la entrega. | No. |
| Miguel Flores | Backend completo: modelos Sucursal, Proveedor y StockSucursal, serializers, ViewSets y rutas. Frontend: layout del dashboard con sidebar, ruteo anidado, tabla dinámica de stock con interpolación, navegación desde landing, media queries. Actualización del README. | Soporte al equipo, conexión al backend, detalles finales. | No. |
| Pedro González | Completé el backend del vendedor y lo pusheé. | Crear el dashboard del vendedor en Angular y abrir el PR. | No. |
| Candelaria Jazmín Barjollo | Logré que el formulario funcione correctamente, armé la lista de productos y corregí detalles de estilos y el navbar. Subí todo en PRs. | Revisar los códigos de estado HTTP del backend y corregir últimos detalles. | No. |
| Tomás Agustín Huespe | Corregí problemas de estilizado. | Corregir una URL incorrecta que rompió el backend con los cambios que Pedro realizó. | No. |

---

**12 de mayo:**
| Integrante | ¿Qué hice ayer? | ¿Qué haré hoy? | ¿Tengo impedimentos? |
|---|---|---|---|
| Virginia García | Redacté la documentación técnica del sprint: criterios de aceptación de la US-02, sprint review, retrospectiva y daily scrums. Actualicé el README con los requerimientos del proyecto y completé las secciones de la Wiki del proyecto. | Presentar la entrega final del Sprint 1. | No. |
| Pedro González | Construí el dashboard del vendedor en Angular con VendedorComponent, CatalogoComponent y VendedorService. Abrí el PR a develop. | Completar documentación en Wiki y mover issues al tablero Kanban. | No. |
| Candelaria Jazmín Barjollo | Verifiqué que el endpoint de productos devuelva los códigos HTTP correctos y completé mis tareas del sprint. | Completar documentación faltante. | No. |
| Tomás Agustín Huespe | Corregí un problema con el backend. | Agregar un link para volver al inicio en los templates de login y registro, documentar todo lo realizado y revisar que no falte nada. | No. |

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
