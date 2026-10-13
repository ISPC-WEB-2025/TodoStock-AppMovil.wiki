# Product Backlog: Historias de Usuario (#US) y Tareas Técnicas (#TK)

## 📋 Resumen de Estimación General
*   **Total Story Points (SP) Acumulados:** 142 SP (Sprint 0: 5 SP | Sprint 1: 31 SP | Sprint 2: 106 SP)
*   **Modelo de Branching:** `feature/[Nombre]-TK[Número]`
*   **Roles del Sistema:** Administrador (ABM total y configuración) / Empleado (Operaciones de inventario y movimientos)
*   **Roadmap Interactivo (GitHub Pages):** [https://ispc-web-2025.github.io/TodoStock-Mobile-RoadMap/](https://ispc-web-2025.github.io/TodoStock-Mobile-RoadMap/) *(Username: `CodeLab` \| Password: `RoadMap-2026-Mobile`)*

---

## 🔐 Módulo 01: Autenticación, Sesiones y Navegación
### #US01: Autenticación Segura y JWT
*   **Responsables:** Miguel Flores / Aylén Bartolino Luna
*   **Prioridad:** Alta | **SP:** 13 (Sprint 1: 5 SP | Sprint 2: 8 SP)

| Tarea | Descripción | SP | Sprint | Rama |
| :--- | :--- | :--- | :--- | :--- |
| **#TK01** | Layout `activity_login.xml` con validaciones de campos en tiempo real | 2 | Sprint 1 | `feature/miguel_flores-TK01` |
| **#TK02** | Layout `activity_menu_principal.xml` (hub de módulos) | 2 | Sprint 1 | `feature/miguel_flores-TK02` |
| **#TK03** | Navegación por Intent desde Login hacia `MenuPrincipalActivity` | 1 | Sprint 1 | `feature/miguel_flores-TK03` |
| **#TK04** | Contratos de Intent de Menú a Actividades Hijas con extra `rol_usuario` | 2 | Sprint 1 | `feature/miguel_flores-TK04` |
| **#TK05** | Retrofit: login contra la API (`POST /api/usuarios/login/`) y guardado JWT | 2 | Sprint 2 | `feature/aylen_bartolino_luna-TK05-TK06` |
| **#TK06** | `AuthInterceptor` HTTP para inyectar cabecera `Authorization: Bearer <token>` | 1 | Sprint 2 | `feature/aylen_bartolino_luna-TK05-TK06` |
| **#TK07** | Botón "Cerrar sesión" con invalidación local y redirección a Login | 1 | Sprint 2 | `feature/miguel_flores-TK48` |
| **#TK90** | Configuración base de la app para consumir la API (`ApiClient`) | 2 | Sprint 2 | `feature/aylen_bartolino_luna-TK90` |
| **#TK91** | `SplashActivity`: decidir destino según sesión activa en `SesionManager` | 1 | Sprint 2 | `feature/aylen_bartolino_luna-TK90` |
| **#TK92** | Corregir defecto visual de errores en Login (TC-L-01) | 1 | Sprint 2 | `feature/miguel_flores-revision-backlog` |
| **#TK112**| `AuthRepository` + `LoginViewModel` para arquitectura de Login | 2 | Sprint 2 | `feature/aylen_bartolino_luna-TK112` |

---

## 🏢 Módulo 02: Gestión de Sucursales
### #US02: Selección e Integración de Sucursales
*   **Responsable:** Candelaria Barjollo
*   **Prioridad:** Alta | **SP:** 7 (Sprint 1: 5 SP | Sprint 2: 2 SP)

| Tarea | Descripción | SP | Sprint | Rama |
| :--- | :--- | :--- | :--- | :--- |
| **#TK08** | Paleta `colors.xml` y recursos visuales base | 1 | Sprint 1 | `feature/candelaria_barjollo-TK08` |
| **#TK09** | Layout `activity_seleccion_sucursal.xml` | 2 | Sprint 1 | `feature/candelaria_barjollo-TK09` |
| **#TK10** | Adapter con datos de sucursales (`SucursalAdapter`) | 1 | Sprint 1 | `feature/candelaria_barjollo-TK10` |
| **#TK11** | Intent con `sucursal_id` hacia las pantallas dependientes | 1 | Sprint 1 | `feature/candelaria_barjollo-TK11` |
| **#TK12** | Conexión con `GET /api/inventario/sucursales/` mediante `SucursalDto` | 2 | Sprint 2 | `feature/candelaria_barjollo-TK12` |

---

## 📦 Módulo 03: Inventario y Stock
### #US03: Consulta de Stock y Alertas Visuales
*   **Responsable:** Virginia Garcia
*   **Prioridad:** Alta | **SP:** 10 (Sprint 1: 5 SP | Sprint 2: 5 SP)

| Tarea | Descripción | SP | Sprint | Rama |
| :--- | :--- | :--- | :--- | :--- |
| **#TK13** | Layouts `activity_gestion_stock.xml` e `item_stock.xml` | 2 | Sprint 1 | `feature/virginia_garcia-TK13` |
| **#TK14** | RecyclerView Adapter (`StockAdapter`) con tarjetas de producto | 2 | Sprint 1 | `feature/virginia_garcia-TK14-TK15` |
| **#TK15** | Recepción de `sucursal_id` por Intent y filtrado de stock | 1 | Sprint 1 | `feature/virginia_garcia-TK14-TK15` |
| **#TK16** | Conectar con `InventarioApiService` (`GET /api/inventario/productos/{id}/stock/`) | 3 | Sprint 2 | `feature/virginia_garcia-TK16` |
| **#TK17** | Alerta visual de stock bajo el umbral mínimo en `StockAdapter` | 2 | Sprint 2 | `feature/virginia_garcia-TK16` |

---

## ✉️ Módulo 04: Contacto y Soporte
### #US04: Formulario de Contacto y Soporte Institucional
*   **Responsable:** Pedro Gonzalez
*   **Prioridad:** Media | **SP:** 5 (Sprint 1: 3 SP | Sprint 2: 2 SP)

| Tarea | Descripción | SP | Sprint | Rama |
| :--- | :--- | :--- | :--- | :--- |
| **#TK18** | Layout `activity_contacto.xml` | 2 | Sprint 1 | `feature/pedro_gonzalez-TK18` |
| **#TK19** | Lógica de envío en `ContactoActivity` con confirmación por Toast | 1 | Sprint 1 | `feature/pedro_gonzalez-TK19` |
| **#TK20** | Selector de sucursal del formulario de contacto con datos reales | 1 | Sprint 2 | `feature/pedro_gonzalez-TK42` |
| **#TK42** | Endpoint de contacto y envío real (`ContactoApiService`, `ContactoRequest`) | 1 | Sprint 2 | `feature/pedro_gonzalez-TK42` |

---

## 📝 Módulo 05: Alta de Productos
### #US05: Carga de Productos en Catálogo
*   **Responsable:** Pedro Gonzalez
*   **Prioridad:** Alta | **SP:** 7 (Sprint 1: 3 SP | Sprint 2: 4 SP)

| Tarea | Descripción | SP | Sprint | Rama |
| :--- | :--- | :--- | :--- | :--- |
| **#TK21** | Layout `activity_carga_producto.xml` (formulario de alta) | 2 | Sprint 1 | `feature/pedro_gonzalez-TK21` |
| **#TK22** | Validación visual de campos obligatorios vacíos | 1 | Sprint 1 | `feature/pedro_gonzalez-TK22` |
| **#TK23** | Conexión con `POST /api/inventario/productos/` (solo Administrador) | 2 | Sprint 2 | `feature/pedro_gonzalez-TK93` |
| **#TK93** | Corregir defecto visual de errores en Carga de Producto (TC-CP-01) | 2 | Sprint 2 | `feature/pedro_gonzalez-TK93` |

---

## 🔄 Módulo 06: Movimientos de Stock
### #US06: Movimientos Atómicos entre Sucursales
*   **Responsable:** Aylen Bartolino Luna
*   **Prioridad:** Alta | **SP:** 7 (Sprint 1: 4 SP | Sprint 2: 3 SP)

| Tarea | Descripción | SP | Sprint | Rama |
| :--- | :--- | :--- | :--- | :--- |
| **#TK24** | Layout `activity_movimientos.xml` | 2 | Sprint 1 | `feature/aylen_bartolino_luna-TK24` |
| **#TK25** | Spinners de origen y destino con datos de sucursales | 1 | Sprint 1 | `feature/aylen_bartolino_luna-TK25` |
| **#TK26** | Validaciones locales de negocio (origen ≠ destino, cantidad > 0) | 1 | Sprint 1 | `feature/aylen_bartolino_luna-TK26` |
| **#TK27** | Conexión con API atómica de transferencias de stock (`MovimientoRequest`) | 3 | Sprint 2 | `feature/aylen_bartolino_luna-TK27`, `TK27-api` |

---

## 👤 Módulo 07: Registro de Usuarios
### #US07: Registro de Nuevos Usuarios
*   **Responsable:** Aylén Bartolino Luna
*   **Prioridad:** Alta | **SP:** 6 (Sprint 2: 6 SP)

| Tarea | Descripción | SP | Sprint | Rama |
| :--- | :--- | :--- | :--- | :--- |
| **#TK34** | `RegistroActivity`: layout, validaciones de edad mínima (+18) y API | 4 | Sprint 2 | `feature/aylen_bartolino_luna-TK34-TK47`, `TK34-edad-minima` |
| **#TK35** | Verificación de endpoint de registro `POST /api/usuarios/registro/` | 1 | Sprint 2 | `feature/aylen_bartolino_luna-TK34-mensajes` |
| **#TK47** | Política de contraseñas robustas y validación en `Validadores.java` | 1 | Sprint 2 | `feature/aylen_bartolino_luna-TK34-mensajes` |

---

## 👑 Módulo 08: Administración de Usuarios y Jerarquía de Roles
### #US08: Control y Gestión de Usuarios por Administrador y SuperAdmin
*   **Responsables:** Miguel Flores / Candelaria Barjollo
*   **Prioridad:** Alta | **SP:** 7 (Sprint 2: 7 SP)

| Tarea | Descripción | SP | Sprint | Rama |
| :--- | :--- | :--- | :--- | :--- |
| **#TK36** | API de usuarios (listar, editar, baja) restringido por jerarquía (SuperAdmin edita todos, Admin solo Empleados) | 2 | Sprint 2 | Backend API / ADR-0008 |
| **#TK37** | Gestión de usuarios: lista, edición y baja con diálogo modal condicional segun rol | 2 | Sprint 2 | Front / App |
| **#TK48** | Autorización por perfiles (SuperAdmin / Administrador / Empleado) y menú condicional | 2 | Sprint 2 | `feature/miguel_flores-TK48` |
| **#TK109**| Cargar usuario y aprobar registros pendientes (SuperAdmin aprueba Admins; Admin aprueba Empleados) | 1 | Sprint 2 | Backend / App |

---

## ✏️ Módulo 09: Edición y Borrado de Productos
### #US09: Edición y Eliminación de Productos en Catálogo
*   **Responsable:** Pedro Gonzalez
*   **Prioridad:** Media | **SP:** 4 (Sprint 2: 4 SP)

| Tarea | Descripción | SP | Sprint | Rama |
| :--- | :--- | :--- | :--- | :--- |
| **#TK38** | API de productos: edición y baja lógica (`PUT/DELETE /api/inventario/productos/<id>/`) | 2 | Sprint 2 | Backend API |
| **#TK39** | Listado de productos con opciones de edición y eliminación para Administrador | 2 | Sprint 2 | `feature/pedro_gonzalez-TK93` |

---

## 🎨 Módulo 10: Ayuda y Adaptabilidad
### #US10 & #RNF-UX: Ayuda e Instructivo de Uso, Adaptabilidad y Rotación
*   **Responsables:** Miguel Flores / Equipo
*   **Prioridad:** Media | **SP:** 4 (Sprint 2: 4 SP)

| Tarea | Descripción | SP | Sprint | Rama |
| :--- | :--- | :--- | :--- | :--- |
| **#TK40** | Activity e instructivo de Ayuda visual para la aplicación | 2 | Sprint 2 | Layout Ayuda |
| **#TK41** | Layouts landscape y tablet, y conservación de estado al rotar | 2 | Sprint 2 | Layouts XML |

---

## ⚖️ Módulo 11: Legislación, Privacidad y Baja
### #US11: Términos, Condiciones, Privacidad y Baja de Cuenta
*   **Responsables:** Aylén Bartolino Luna / Octavio Arnaudo
*   **Prioridad:** Media | **SP:** 5 (Sprint 2: 5 SP)

| Tarea | Descripción | SP | Sprint | Rama |
| :--- | :--- | :--- | :--- | :--- |
| **#TK52** | Legislación en la app: `TerminosActivity`, términos y 'Darme de baja' (`BajaDeCuenta`) | 3 | Sprint 2 | `feature/aylen_bartolino_luna-TK52`, `TK52-terminos` |
| **#TK105**| Sección de legislación en la Wiki y verificación de cumplimiento normativo | 2 | Sprint 2 | `feature/octavio_arnaudo-TK105` |

---

## 👤 Módulo 12: Perfil Propio de Usuario
### #US12: Ver y Editar Perfil Propio
*   **Responsable:** Candelaria Barjollo
*   **Prioridad:** Alta | **SP:** 4 (Sprint 2: 4 SP)

| Tarea | Descripción | SP | Sprint | Rama |
| :--- | :--- | :--- | :--- | :--- |
| **#TK94** | `PerfilApiService` y DTOs de perfil (`PerfilResponse`, `PerfilUpdateRequest`) | 2 | Sprint 2 | `feature/candelaria_barjollo-TK94-TK95` |
| **#TK95** | `PerfilActivity` y `EditarPerfilActivity`: ver y editar mis datos personales | 2 | Sprint 2 | `feature/candelaria_barjollo-TK94-TK95` |

---

## 🛡️ Módulo 13: Hardening de Ciberseguridad
### #RNF-SEG: Seguridad, Protección de Sesiones y Auditoría
*   **Responsables:** Octavio Arnaudo / Aylén Bartolino Luna
*   **Prioridad:** Alta | **SP:** 14 (Sprint 2: 14 SP)

| Tarea | Descripción | SP | Sprint | Rama |
| :--- | :--- | :--- | :--- | :--- |
| **#TK45** | Secreción de credenciales, eliminación de claves hardcodeadas y uso de `.env` | 1 | Sprint 2 | Config / `.env` |
| **#TK46** | Configuración de CORS, `ALLOWED_HOSTS` y límite de intentos de login | 1 | Sprint 2 | Backend Settings |
| **#TK49** | Control de sesiones: access token corto, refresh token con rotación | 2 | Sprint 2 | `SesionManager.java` |
| **#TK50** | TLS: redirección HTTPS y `network_security_config` en Android | 1 | Sprint 2 | `network_security_config.xml` |
| **#TK51** | Auditoría de seguridad: registro de eventos en la tabla `LogAuditoria` | 2 | Sprint 2 | `LogAuditoria` |
| **#TK53** | Sistema de Gestión de Riesgos y revisión del plan de seguridad | 1 | Sprint 2 | `Ciberseguridad.md` |
| **#TK54** | Video corto sobre arquitectura JWT, autenticación y autorización | 1 | Sprint 2 | Video Demo |
| **#TK55..59**| Casos de prueba de seguridad (TC-SEG-01 al TC-SEG-05) | 5 | Sprint 2 | Planilla Pruebas |

---

## 🧪 Módulo 14: Pruebas Automatizadas y Accesibilidad
### #ENABLER-QA: Suite de Testing Unitario, Integración y Accesibilidad
*   **Responsables:** Aylén Bartolino Luna / Equipo
*   **Prioridad:** Alta | **SP:** 21 (Sprint 2: 21 SP)

| Tarea | Descripción | SP | Sprint | Rama |
| :--- | :--- | :--- | :--- | :--- |
| **#TK60** | `[AUT-UNIT-01]` Tests unitarios de validadores en `ValidadoresTest.java` (patrón AAA) | 3 | Sprint 2 | `feature/aylen_bartolino_luna-TK60`, `TK60-AAA` |
| **#TK61** | `[AUT-UNIT-02]` Tests unitarios de stock bajo y mappers en `StockItemTest.java` | 2 | Sprint 2 | `feature/virginia_garcia-TK61` (PR #277) |
| **#TK62** | `[AUT-UNIT-03]` Tests unitarios de LoginViewModel y repositorio simulado (`LoginViewModelTest.java`) | 2 | Sprint 2 | `feature/pedro_gonzalez-TK62` (PR #293) |
| **#TK64** | `[AUT-NET-01]` Tests de integración de red con MockWebServer (`ParseoRespuestasTest.java`) | 2 | Sprint 2 | `test/candelaria_barjollo-TK64` (PR #292) |
| **#TK65** | `[AUT-NET-02]` Tests de integración de red con MockWebServer simulando errores HTTP 500 (`AuthRepositoryTest.java`) | 2 | Sprint 2 | `test/candelaria_barjollo-TK65` (PR #295) |
| **#TK80..89**| Plan de Pruebas, ejecución de casos de prueba y planilla de trazabilidad | 10 | Sprint 2 | `Testing-y-Calidad.md` |
| **#TK96** | Informe de Accesibilidad y auditoría visual de la app | 1 | Sprint 2 | `Accesibilidad.md` |
| **#TK110**| Casos de prueba de API y reporte de bugs del endpoint de registro | 1 | Sprint 2 | Reporte Bugs |

---

## 📚 Módulo 15: Documentación, Proceso y Gestión
### #MGMT / #RELEASE: Gestión Ágil, Wiki, Release y Entregables
*   **Responsables:** Octavio Arnaudo / Miguel Flores / Aylén Bartolino Luna
*   **Prioridad:** Alta | **SP:** 23 (Sprint 0: 3 SP | Sprint 1: 5 SP | Sprint 2: 15 SP)

| Tarea | Descripción | SP | Sprint | Rama |
| :--- | :--- | :--- | :--- | :--- |
| **#TK28** | Setup del repo, estrategia GitFlow, Kanban y Wiki | 2 | Sprint 0 | `main` / `develop` |
| **#TK29** | Vincular documentación IEEE830 desde la Wiki del proyecto | 1 | Sprint 0 | `feature/octavio_arnaudo-TK29` |
| **#TK30** | Consolidar plan de pruebas y los 12 test cases en la Wiki | 2 | Sprint 1 | `feature/octavio_arnaudo-TK30` |
| **#TK31** | Redactar borrador del plan de ciberseguridad y arquitectura JWT | 2 | Sprint 1 | `feature/octavio_arnaudo-TK30` |
| **#TK32** | Cargar Anexo II del IEEE830 con capturas de pantalla de la app | 1 | Sprint 1 | `feature/octavio_arnaudo-TK30` |
| **#TK33** | GitHub Action para notificaciones de merges a `develop` | 1 | Sprint 1 | `feature/miguel_flores-TK33` |
| **#TK43** | Deploy del backend en Alwaysdata y baseUrl de release | 1 | Sprint 2 | Backend Deployment |
| **#TK44** | APK release en `main` e instrucciones de instalación | 1 | Sprint 2 | Release APK |
| **#TK97** | Grabar y editar el video demo grupal (máx. 3 minutos) | 2 | Sprint 2 | Video Demo |
| **#TK98** | Milestone Sprint 2, etiquetas e Issues en GitHub | 2 | Sprint 2 | GitHub Milestones |
| **#TK99** | Gestión de reporte y seguimiento de bugs | 1 | Sprint 2 | GitHub Issues |
| **#TK100**| Registro de las 4 ceremonias del Sprint 2 en la Wiki | 2 | Sprint 2 | `feature/octavio_arnaudo_TK106` |
| **#TK101**| IEEE830 actualizado con los requerimientos del Sprint 2 | 1 | Sprint 2 | `feature/octavio_arnaudo_TK106` |
| **#TK102**| Diagrama de navegabilidad y Anexo II con capturas nuevas | 2 | Sprint 2 | `feature/octavio_arnaudo_TK106` |
| **#TK103**| Wiki: avances individuales, de equipo y enlaces externos | 1 | Sprint 2 | Wiki Home |
| **#TK104**| Product Backlog de la Wiki alineado con el backlog general | 1 | Sprint 2 | `Product-Backlog.md` |
| **#TK106**| README del repositorio actualizado | 1 | Sprint 2 | `feature/octavio_arnaudo_TK106` |
| **#TK107**| Guion y coordinación del video demo grupal | 1 | Sprint 2 | Guion Demo |
| **#TK108**| Commit en `main` con el backlog y plantillas de Issues/PR | 1 | Sprint 2 | Repositorio |
| **#TK111**| Guía de Aclaraciones para Evaluación Docente | 1 | Sprint 2 | `GUÍA-DOCENTE.md` |
| **#TK113**| Pantallas intermedias Hub de Stock (`MenuStockActivity`) y Movimientos (`MenuMovimientosActivity`) | 2 | Sprint 2 | `feature/miguel_flores-TK113` (PR #276) |
| **#TK114**| Reorganización del Menú Principal con distribución vertical limpia y sin numeración | 1 | Sprint 2 | `feature/miguel_flores-TK114` (PR #275) |

---

## 📊 16. Métricas Ágiles, Velocidad de Sprint y Trazabilidad Completa de Issues/PRs

### 📈 16.1 Resumen de Velocidad de Desarrollo y Puntos de Historia (SP)
- **Sprint 0 (Setup & Arquitectura Base):** 5 SP (100% completado).
- **Sprint 1 (Layouts, Navegación e Inyección Mock):** 31 SP (100% completado).
- **Sprint 2 (Integración API REST, JWT, Perfiles, Legales y Unit Tests):** 106 SP (100% completado).
- **Puntos Acumulados Totales Entregados:** **142 Story Points**.

---

### 🔀 16.2 Mapeo de Pull Requests Fusionados por Historia de Usuario
Cruce auditado del Product Backlog contra los 70 Pull Requests:

| Historia / Módulo | Descripción Funcional | SP | Integrante Principal | Pull Request Fusionado |
| :--- | :--- | :-: | :--- | :--- |
| **#US01** | Autenticación JWT y Menú Principal | 13 | Miguel Flores / Aylén Bartolino | PR #49, PR #50, PR #157, PR #160, PR #162 |
| **#US02** | Selección de Sucursal | 7 | Candelaria Barjollo | PR #17, PR #27, PR #29, PR #185 |
| **#US03** | Consulta de Stock e Inventario | 10 | Virginia García | PR #25, PR #216, PR #220 |
| **#US04** | Contacto y Soporte Institucional | 5 | Pedro González | PR #39, PR #41, PR #192 |
| **#US05** | Carga y Alta de Productos (Admin) | 7 | Pedro González | PR #37, PR #197 |
| **#US06** | Movimientos Atómicos de Stock | 7 | Aylén Bartolino Luna | PR #10, PR #11, PR #13, PR #18, PR #185 |
| **#US07** | Registro de Usuarios con Validaciones | 6 | Aylén Bartolino Luna | PR #171, PR #173, PR #223 |
| **#US08** | Gestión de Usuarios y Permisos RBAC | 7 | Miguel Flores / Candelaria Barjollo | PR #160 (ADR-0008), PR #180 |
| **#US09** | Edición y Eliminación de Productos | 4 | Pedro González / Virginia García | PR #197, PR #216 |
| **#US10** | Instructivo de Ayuda y Adaptabilidad | 4 | Miguel Flores / Virginia García | PR #217 |
| **#US11** | Términos, Condiciones y Baja de Cuenta | 5 | Aylén Bartolino / Octavio Arnaudo | PR #180, PR #195, PR #217 |
| **#US12** | Perfil Propio y Edición de Datos | 4 | Candelaria Barjollo | PR #180 |
| **#ENABLER-QA**| Testing Unitario (AAA) y Pipeline CI/CD | 21 | Aylén Bartolino / Virginia García | PR #213, PR #226 |
| **#MGMT** | Documentación Wiki, IEEE830, README y APK | 23 | Octavio Arnaudo / Equipo CodeLab | PR #47, PR #48, PR #161, PR #229, PR #231 |

---

[Volver al Home](Home.md)
