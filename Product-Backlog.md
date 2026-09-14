# Product Backlog: Historias de Usuario (#US) y Tareas Técnicas (#TK)

## 📋 Resumen de Estimación
*   **Total Story Points (SP):** 81
*   **Modelo de Branching:** `feature/[Nombre]-TK[Número]`

---

## 🔐 Módulo 01: Autenticación y Navegación
### #US01: Autenticación Segura
*   **Responsable:** Miguel Flores
*   **Prioridad:** Alta | **SP:** 5
*   **Gherkin:**
    *   **Escenario:** Dado un usuario con credenciales válidas, cuando presiona "Iniciar Sesión", entonces la app guarda el JWT y muestra el menú principal.

| Tarea | Descripción | SP | Rama |
| :--- | :--- | :--- | :--- |
| **#TK01** | Layout `activity_login.xml` (Validación) | 1 | `feature/miguel_flores-TK01` |
| **#TK02** | Layout `activity_menu_principal.xml` | 1 | `feature/miguel_flores-TK02` |
| **#TK03** | Intent Login -> Menú | 1 | `feature/miguel_flores-TK01` |
| **#TK05** | Retrofit + JWT Storage | 2 | `feature/miguel_flores-TK05` |
| **#TK06** | Interceptor Bearer Token | 2 | `feature/miguel_flores-TK06` |

---

## 🏢 Módulo 02: Gestión de Sucursales
### #US02: Selección de Sucursal
*   **Responsable:** Candelaria Barjollo
*   **Prioridad:** Alta | **SP:** 5

| Tarea | Descripción | SP | Rama |
| :--- | :--- | :--- | :--- |
| **#TK08** | Paleta `colors.xml` | 1 | `feature/candelaria_barjollo-TK08` |
| **#TK09** | Layout `activity_seleccion_sucursal.xml` | 2 | `feature/candelaria_barjollo-TK09` |
| **#TK10** | Adapter Mock Sucursales | 1 | `feature/candelaria_barjollo-TK10` |
| **#TK11** | Intent con `sucursal_id` | 1 | `feature/candelaria_barjollo-TK11` |

---

## 📦 Módulo 03: Inventario y Stock
### #US03: Gestión de Stock
*   **Responsable:** Virginia Garcia
*   **Prioridad:** Alta | **SP:** 8

| Tarea | Descripción | SP | Rama |
| :--- | :--- | :--- | :--- |
| **#TK13** | Layouts Stock & Item | 2 | `feature/virginia_garcia-TK13` |
| **#TK14** | RecyclerView Adapter | 2 | `feature/virginia_garcia-TK14-TK15` |
| **#TK16** | API Stock Real | 3 | `feature/virginia_garcia-TK16` |

---

## 🔄 Módulo 04: Movimientos y Cámara
### #US04: Movimientos entre Sucursales
*   **Responsable:** Aylen Bartolino Luna
*   **Prioridad:** Alta | **SP:** 8

### #US12: Escaneo QR / Barras
*   **Responsable:** Aylen Bartolino Luna
*   **SP:** 5

| Tarea | Descripción | SP | Rama |
| :--- | :--- | :--- | :--- |
| **#TK24** | Layout `activity_movimientos.xml` | 2 | `feature/aylen_bartolino_luna-TK24` |
| **#TK27** | API Transacción Atómica | 3 | `feature/aylen_bartolino_luna-TK27` |
| **#TK28** | Integrar CameraX / ML Kit | 3 | `feature/aylen_bartolino_luna-TK28` |

---

## 📝 Módulo 05: Carga y Offline
### #US05: Carga de Producto
*   **Responsable:** Pedro Gonzalez
*   **SP:** 5

### #US11: Modo Offline (Room)
*   **Responsable:** Pedro Gonzalez
*   **SP:** 8

| Tarea | Descripción | SP | Rama |
| :--- | :--- | :--- | :--- |
| **#TK21** | Layout Carga Producto | 2 | `feature/pedro_gonzalez-TK21` |
| **#TK23** | API POST Productos | 2 | `feature/pedro_gonzalez-TK23` |
| **#TK26** | Base de Datos Room (Sync WorkManager) | 8 | `feature/pedro_gonzalez-TK26` |
