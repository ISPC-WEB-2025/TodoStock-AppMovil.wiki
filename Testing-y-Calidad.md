# 🧪 Plan de Pruebas, Calidad de Software y Testing (Sprint 1 & Sprint 2)

Responsable de Calidad: **Octavio Arnaudo**  
Planilla de Trazabilidad Externa: [Google Sheets - Planilla General de Test Cases](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?usp=drive_link)  

---

## 📊 Links Directos a Hojas de Test Cases por Área (Google Sheets)

| Área / Módulo | Descripción de Hoja de Prueba | Enlace Directo a Hoja Externa |
| :--- | :--- | :--- |
| **Aclaraciones** | Criterios generales, reglas de asignación y ejecuciones | 📄 [Ver Hoja Aclaraciones](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=2099542543#gid=2099542543) |
| **Login / Autenticación** | Casos de prueba de inicio de sesión y sesión JWT | 🔐 [Ver Hoja Login](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=1952750266#gid=1952750266) |
| **Registro de Usuario** | Casos de prueba de alta de cuenta, edad +18 y contraseñas | 📝 [Ver Hoja Registro](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=349361852#gid=349361852) |
| **Selección de Sucursal** | Casos de prueba de listado y filtrado por sucursal | 🏢 [Ver Hoja Selección de Sucursal](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=1797528588#gid=1797528588) |
| **Stock e Inventario** | Casos de prueba de consulta de existencias y umbral mínimo | 📦 [Ver Hoja Stock](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=237179274#gid=237179274) |
| **Movimientos de Stock** | Casos de prueba de transferencias atómicas entre sucursales | 🔄 [Ver Hoja Movimientos](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=1940159724#gid=1940159724) |
| **Carga de Producto** | Casos de prueba de alta, edición y catálogo de productos | ➕ [Ver Hoja Carga de Producto](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=832156876#gid=832156876) |
| **Contacto y Soporte** | Casos de prueba de envío de mensajes e incidencias | ✉️ [Ver Hoja Contacto](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=2053023542#gid=2053023542) |
| **Seguridad & Hardening** | Casos de prueba de ciberseguridad, permisos y auditoría | 🛡️ [Ver Hoja Seguridad](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=2083563036#gid=2083563036) |

---

## 🎯 1. Testing y Calidad del Sprint 2 (Incremento v2.0)

### 🧪 1.1 Cobertura de Pruebas Unitarias e Integración Android (`app/src/test/`)
En el cliente Android nativo se implementaron cinco suites automatizadas en `app/src/test/java/com/ispc/todostock/`:

1. **`ValidadoresTest.java` (TK60 - PR #213, PR #226, PR #267):**
   - **Patrón de Diseño:** Arrange-Act-Assert (AAA).
   - **Casos de Prueba:** Formato de e-mail, fortaleza de contraseña (mínimo 9 caracteres, mayúscula, número y especial), edad mínima +18 y formato de DNI.
2. **`StockItemTest.java` (TK61 - PR #277):**
   - **Lógica Probada:** Evaluación del cálculo de stock bajo el umbral mínimo (`isStockBajo()`), asignación de colores de advertencia y mapeo correcto entre DTOs de API REST (`StockSucursalDto`) e instancias de modelo de UI (`StockItem`).
3. **`LoginViewModelTest.java` (TK62 - PR #293):**
   - **Pruebas de ViewModel y Repositorio:** Evaluación de estados de UI de autenticación (`ResultadoLogin`), manejo de tokens JWT y emulación de llamadas asíncronas con `AuthRepository` simulado.
4. **`network/ParseoRespuestasTest.java` (AUT-NET-01 - TK64 - PR #292):**
   - **Pruebas de Integración de Red (MockWebServer - 200 OK):** Verificación del parseo de respuestas HTTP 200 OK en JSON hacia DTOs (`LoginResponse`, `SucursalDto`, `PerfilResponse`, `StockSucursalDto`).
5. **`repositorio/AuthRepositoryTest.java` (AUT-NET-02 - TK65 - PR #295, PR #297):**
   - **Pruebas de Integración de Red con Manejo de Errores (MockWebServer - HTTP 500):** Verificación del flujo de autenticación exitoso, guardado de tokens y manejo seguro de fallas de servidor HTTP 500 (con y sin cuerpo HTML) en `AuthRepository`, garantizando que el estado de UI `ResultadoLogin.Error` informe limpiamente al usuario sin romper la aplicación.

---

### 🤖 1.2 Pruebas Automatizadas de Interfaz de Usuario (UI / Espresso) y Colecciones Postman (PR #298, PR #299)
- **Espresso UI Tests (AUT-UI-01 - TK70 - PR #299):**
  - **Ubicación:** `app/src/androidTest/java/com/ispc/todostock/LoginFlujoTest.java`.
  - **Patrón:** Page Object Model (`LoginScreen.java`, `MenuPrincipalScreen.java`).
  - **Herramientas & Seguridad:** Integración de `AccessibilityChecks.enable()` para auditoría visual automática durante la ejecución e `IdlingResource` para sincronización de llamadas de red.
  - **Flujo Validado:** Inicio de sesión completo desde `LoginActivity`, ingreso de credenciales, recepción de token JWT y transición verificada hacia `MenuPrincipalActivity`.
- **Colecciones de Prueba Postman / Newman (AUT-API-02 - TK68 - PR #298):**
  - **Ubicación:** `app/src/test/java/com/ispc/todostock/feat/PostmanConfig.java` y colección JSON de Postman.
  - **Ámbito:** Pruebas automáticas de integración de API para el catálogo completo de productos.

---

### 🐍 1.3 Cobertura de Pruebas Backend Django REST (`lib/Backend/`)
El submódulo backend en `lib/` cuenta con suites automatizadas integradas en el pipeline de GitHub Actions (`.github/workflows/django-tests.yml`):
- **`lib/Backend/usuarios/tests.py` (729 líneas):** Pruebas de autenticación JWT, creación de SuperUser, permisos RBAC, cambio de clave y desactivación de cuenta.
- **`lib/Backend/inventario/test_mobile_api.py` (226 líneas):** Pruebas específicas para el consumo de la app móvil (Endpoints `/api/inventario/productos/`, `/api/inventario/sucursales/`, `/api/inventario/movimientos/`).
- **`lib/Backend/inventario/test_traslados.py` (177 líneas):** Verificación de transacciones ACID en transferencias duales de stock entre sucursales.

---

### 🐛 1.4 Ciclo de Vida y Resolución de Defectos (Issues #167, #168, #169, #183, #184)
| Bug ID | Módulo / Componente | Descripción del Defecto | Severidad | PR Corrección (`issues.md`) | Verificación |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **#167** | Registro / API | El registro aceptaba contraseñas débiles | Alta | PR #171, PR #223 | `ValidadoresTest.java` & API HTTP 400 |
| **#168** | Registro / API | Retornaba HTTP 500 al enviar DNI repetido | Alta | PR #173 | API HTTP 409 Conflict |
| **#169** | Registro / API | Aceptaba DNI con letras o longitud inválida | Media | PR #171 | `ValidadoresTest.java` |
| **#183** | Movimientos Stock | TC-MOV-007: Fallaba validación de stock origen | Alta | PR #185 | Peer Testing y log de API |
| **#184** | Perfil Usuario | Excepción visual al editar datos en nulo | Media | PR #180 | `EditarPerfilActivity` |

---

## 📋 2. Criterios de Ejecución y Asignaciones (Sprint 2 & Sprint 1)

### Aclaración sobre la ejecución de los casos de prueba (Hoja [Aclaraciones](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=2099542543#gid=2099542543))
Algunos casos del Sprint 1 y del Sprint 2 fueron ejecutados por la misma persona que desarrolló la funcionalidad, por falta de tiempo. Cada uno lo indica en la columna Comentarios de la planilla de test cases.

Casos alcanzados: TC-L-03, TC-L-04 (Login), TC-SSUC-01, TC-SSUC-02 (Selección de sucursal), TC-MOV-001 a TC-MOV-007 (Movimientos), TC-CP-01 (Carga de producto), TC-C-01 (Contacto), TC-STK-001 (Stock), TC-REG-EDAD-01, TC-REG-EDAD-02 (Registro) y TC-SEG-05 (Seguridad). El bug #183 (TC-MOV-007) fue corregido y cerrado por la misma persona que lo reportó.

Para el resto del Sprint 2, las ejecuciones (TK85 a TK89) se reasignaron para que nadie ejecute casos de una funcionalidad que programó. Los casos nuevos del Registro (TC-REG-01 a 04) los diseñan y ejecutan personas distintas de quien lo programó.

Los tests automatizados (`ValidadoresTest`, `StockItemTest`, `LoginViewModelTest`, `ParseoRespuestasTest`, `AuthRepositoryTest`) los escribe y ejecuta quien desarrolló el código, como es habitual en las pruebas unitarias.

---

## 🛠️ 3. Estrategia de Testing (Shift-Left) y Definition of Done (DoD)
Se aplican pruebas desde las fases tempranas del desarrollo para reducir costes de corrección.

### ✅ Definition of Done (DoD)
* [ ] Código sin errores de lint.
* [ ] Revisión por pares (Code Review) aprobada.
* [ ] Pasa los casos de prueba definidos.
* [ ] Sin secretos expuestos (Security Audit).

### 🐛 Plantilla para Reporte de Defectos (#BUG)
```markdown
**Título:** #BUG[XX] - [Pantalla] Descripción breve
**Severidad:** Crítica / Alta / Media / Baja
**Pasos:**
1. Abrir app.
2. Ir a [Pantalla].
3. Realizar [Acción].
**Resultado Esperado:** ...
**Resultado Obtenido:** ...
**Evidencia:** ![Imagen](URL_AQUÍ)
```

---

## 📜 4. Casos de Prueba Manuales e Históricos del Sprint 1 (#TK30)
*Total: 12 casos (2 por integrante).*

### TC-L-01: Validación de campos obligatorios vacíos en Login
* **ID #:** TC-L-01
* **Hoja Externa:** [Ver Hoja Login](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=1952750266#gid=1952750266)
* **Título:** Validación de campos obligatorios vacíos en Login
* **Descripción:** Verificar que al pulsar "Ingresar" con campos vacíos el sistema bloquee el avance y alerte al usuario.
* **Precondiciones:** App instalada y abierta en LoginActivity.
* **Datos de Prueba:** `etUsuario: ""` | `etPassword: ""` (ambos vacíos)
* **Pasos:**
  1. Dejar ambos campos vacíos.
  2. Presionar el botón "Ingresar".
* **Resultado Esperado:** La app no navega. Muestra Toast de advertencia y resalta en texto rojo el error en los campos indicando que son obligatorios.
* **Status:** PASS
* **Prioridad:** Alta
* **#Etiquetas:** #Funcionales #UI #Validacion
* **Evidencia:**
  <details>
    <summary>📷 Ver captura del emulador</summary>
    <br>
    <img width="225" height="465" alt="image" src="https://github.com/user-attachments/assets/440bd652-a63a-42bc-ae8c-361f6da743ee" />
  </details>
* **Diseñado por:** Miguel Flores
* **Ejecutado por:** Virginia García
* **Fecha de Ejecución:** 14/09/2026
* **Resultado Obtenido:** Bloquea el avance y emite Toast correctamente.
* **Comentarios:** Observación / Bug asociado: Bug-Log-01.

---

### TC-L-02: Navegación exitosa desde Login hacia Menú Principal con datos completos (TK01 / TK03)
* **ID #:** TC-L-02
* **Hoja Externa:** [Ver Hoja Login](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=1952750266#gid=1952750266)
* **Título:** Navegación exitosa desde Login hacia Menú Principal con datos completos (TK01 / TK03)
* **Descripción:** Verificar que al ingresar datos en ambos campos, se lance MenuPrincipalActivity y se cierre el Login.
* **Precondiciones:** App abierta en LoginActivity.
* **Datos de Prueba:** `etUsuario: "admin@todostock.com"`, `contraseña: "12345"`
* **Pasos:**
  1. Ingresar texto en el campo Usuario.
  2. Ingresar texto en Contraseña.
  3. Presionar "INGRESAR".
* **Resultado Esperado:** Se realiza la transición de pantalla hacia MenuPrincipalActivity.
* **Status:** PASS
* **Prioridad:** Crítica
* **#Etiquetas:** #Smoke #Funcionales #Navegacion
* **Evidencia:**
  <details>
    <summary>Ver captura del emulador</summary>
    <br>
    <img width="215" height="450" alt="test2" src="https://github.com/user-attachments/assets/b4e33ae3-b5c4-40c4-941f-651362df0bbb" />
  </details>
* **Diseñado por:** Miguel Flores
* **Ejecutado por:** Virginia García
* **Fecha de Ejecución:** 14/09/2026

---

### TC-L-03: Persistencia de estado y prevención de re-login al presionar "Atrás"
* **ID #:** TC-L-03
* **Hoja Externa:** [Ver Hoja Login](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=1952750266#gid=1952750266)
* **Título:** Persistencia de estado y prevención de re-login al presionar "Atrás"
* **Descripción:** Verificar que al presionar el botón "Atrás" desde el Menú Principal, la aplicación se minimice o cierre la sesión correctamente.
* **Precondiciones:** Usuario autenticado y posicionado en `MenuPrincipalActivity`.
* **Pasos:**
  1. Iniciar sesión exitosamente.
  2. Presionar el botón físico/gesto "Atrás" de Android.
* **Resultado Esperado:** La `LoginActivity` debe haber sido finalizada (`finish()`).
* **Status:** PASS
* **Prioridad:** Alta
* **#Etiquetas:** #Navegacion #CicloDeVida #Seguridad #TK03
* **Diseñado por:** Octavio Arnaudo
* **Ejecutado por:** Miguel Flores

---

### TC-L-04: Validación de robustez y condiciones mínimas de contraseña (#TK31)
* **ID #:** TC-L-04
* **Hoja Externa:** [Ver Hoja Login](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=1952750266#gid=1952750266)
* **Título:** Validación de robustez y condiciones mínimas de contraseña (#TK31)
* **Descripción:** Evaluar el comportamiento del sistema ante el ingreso de contraseñas cortas.
* **Precondiciones:** App abierta en `LoginActivity`.
* **Status:** FAIL (Sprint 1) / FIXED (Sprint 2 - PR #171)
* **Prioridad:** Crítica
* **#Etiquetas:** #Seguridad #Ciberseguridad #Bug #Validacion #TK31
* **Diseñado por:** Octavio Arnaudo
* **Ejecutado por:** Miguel Flores

---

### TC-STK-01: Visualización de lista de productos con stock destacando ítems por debajo del umbral mínimo
* **ID #:** TC-STK-01
* **Hoja Externa:** [Ver Hoja Stock](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=237179274#gid=237179274)
* **Título:** Visualización de lista de productos con stock destacando ítems por debajo del umbral mínimo
* **Status:** PASS
* **Prioridad:** Alta
* **#Etiquetas:** #Funcionales #UI #Stock #TK13 #TK14
* **Diseñado por:** Virginia Garcia
* **Ejecutado por:** Miguel Flores

---

### TC-STK-02: Filtrado de lista de stock al recibir `sucursal_id` distinto desde US02
* **ID #:** TC-STK-02
* **Hoja Externa:** [Ver Hoja Stock](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=237179274#gid=237179274)
* **Título:** Filtrado de lista de stock al recibir `sucursal_id` distinto desde US02
* **Status:** PASS
* **Prioridad:** Media
* **#Etiquetas:** #Funcionales #Integracion #Stock #TK15
* **Diseñado por:** Virginia Garcia
* **Ejecutado por:** Miguel Flores

---

### TC-SSUC-01 & TC-SSUC-02 - Selección de Sucursales
* **Diseñados por:** Candelaria Barjollo  
* **Referencia Externa:** [Ver Hoja Selección de Sucursal](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=1797528588#gid=1797528588)

---

### TC-MOV-01 a TC-MOV-07 - Movimientos entre Sucursales
* **Diseñados por:** Aylén Bartolino Luna  
* **Referencia Externa:** [Ver Hoja Movimientos](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=1940159724#gid=1940159724)

---

### TC-CP-01 - Carga de Producto
* **Diseñados por:** Pedro González  
* **Referencia Externa:** [Ver Hoja Carga de Producto](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=832156876#gid=832156876)

---

### TC-C-01 - Contacto y Soporte
* **Diseñados por:** Pedro González  
* **Referencia Externa:** [Ver Hoja Contacto](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=2053023542#gid=2053023542)

---

### TC-SEG-01 a TC-SEG-05 - Seguridad & Hardening
* **Desarrollados y Diseñados por:** Aylén Bartolino Luna / Pedro González  
* **Referencia Externa:** [Ver Hoja Seguridad](https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=2083563036#gid=2083563036)

---
[Volver al Home](Home)
