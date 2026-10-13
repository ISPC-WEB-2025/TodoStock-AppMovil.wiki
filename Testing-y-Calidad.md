# Plan de Pruebas y Sotware 

Responsable de Calidad: **Octavio Arnaudo**

Enlace de Referencia: **https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?usp=drive_link&ouid=117911484956406576165&rtpof=true&sd=true**


## Aclaración sobre la ejecución de los casos de prueba

Algunos casos del Sprint 1 y del Sprint 2 fueron ejecutados por la misma persona que desarrolló la funcionalidad, por falta de tiempo. Cada uno lo indica en la columna Comentarios de la planilla de test cases.

Casos alcanzados: TC-L-03, TC-L-04 (Login), TC-SSUC-01, TC-SSUC-02 (Selección de sucursal), TC-MOV-001 a TC-MOV-007 (Movimientos), TC-CP-01 (Carga de producto), TC-C-01 (Contacto), TC-STK-001 (Stock), TC-REG-EDAD-01, TC-REG-EDAD-02 (Registro) y TC-SEG-05 (Seguridad). El bug #183 (TC-MOV-007) fue corregido y cerrado por la misma persona que lo reportó.

Para el resto del Sprint 2, las ejecuciones (TK85 a TK89) se reasignaron para que nadie ejecute casos de una funcionalidad que programó. Los casos nuevos del Registro (TC-REG-01 a 04) los diseñan y ejecutan personas distintas de quien lo programó.

Los tests automatizados (ValidadoresTest) los escribe y ejecuta quien desarrolló el código, como es habitual en las pruebas unitarias.

---
## Estrategia de Testing (Shift-Left)
Se aplican pruebas desde las fases tempranas del desarrollo para reducir costes de corrección.

---
## Casos de Prueba (#TK30)
*Total: 12 casos (2 por integrante).*

### TC-L-01: Validación de campos obligatorios vacíos en Login
* **ID #:** TC-L-01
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
* **Resultado Obtenido:** Bloquea el avance y emite Toast correctamente. Sin embargo, no se visualiza el texto de error de forma fija: solo aparecen íconos rojos de exclamación en el extremo derecho de los campos (el texto emergente solo se muestra si el campo recibe el foco). En el campo contraseña, el ícono rojo se superpone visualmente con el ícono del ojo (passwordToggleEnabled).
* **Comentarios:** Observación / Bug asociado: Bug-Log-01. Se recomienda migrar `.setError()` al TextInputLayout contenedor en lugar del EditText para que el texto quede fijo debajo del campo y no colisione con el icono de visibilidad de contraseña.

---

### TC-L-02: Navegación exitosa desde Login hacia Menú Principal con datos completos (TK01 / TK03)
* **ID #:** TC-L-02
* **Título:** Navegación exitosa desde Login hacia Menú Principal con datos completos (TK01 / TK03)
* **Descripción:** Verificar que al ingresar datos en ambos campos (sin API aún en Sprint 1), se lance MenuPrincipalActivity y se cierre el Login.
* **Precondiciones:** App abierta en LoginActivity.
* **Datos de Prueba:** `etUsuario: "admin@todostock.com"`, `contraseña: "12345"` (o cualquier valor no vacío)
* **Pasos:**
  1. Ingresar texto en el campo Usuario.
  2. Ingresar texto en Contraseña.
  3. Presionar "INGRESAR".
* **Resultado Esperado:** Se realiza la transición de pantalla hacia MenuPrincipalActivity. La pantalla de Login se cierra y en el Menú Principal se visualiza: "Sesión activa: <nombre ingresado> (Administrador)" y los 5 botones de acceso a los módulos.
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
* **Resultado Obtenido:** Navega fluidamente al Menú Principal mostrando la sesión activa con el nombre ingresado.
* **Comentarios:** Valida el flujo principal de ingreso sin API para Sprint 1 (TK03) y el pasaje del dato de usuario por Intent.

---

### TC-L-03: Persistencia de estado y prevención de re-login al presionar "Atrás"
* **ID #:** TC-L-03
* **Título:** Persistencia de estado y prevención de re-login al presionar "Atrás"
* **Descripción:** Verificar que al presionar el botón "Atrás" desde el Menú Principal, la aplicación se minimice o cierre la sesión correctamente sin regresar a la pantalla de Login en un estado inconsistente.
* **Precondiciones:** Usuario autenticado y posicionado en `MenuPrincipalActivity`.
* **Datos de Prueba:** Sesión activa con cualquier usuario válido.
* **Pasos:**
  1. Iniciar sesión exitosamente.
  2. Presionar el botón físico/gesto "Atrás" de Android.
  3. Reabrir la aplicación desde el cajón de aplicaciones.
* **Resultado Esperado:** La `LoginActivity` debe haber sido finalizada (`finish()`) al entrar al menú. Al presionar atrás, la app se minimiza (sale al home del teléfono). Al reabrir, se debería mantener la sesión sin pasar por el Login (requiere implementación de persistencia en Milestone 2).
* **Status:** PASS (Navegación) / PENDING (Persistencia)
* **Prioridad:** Alta
* **#Etiquetas:** #Navegacion #CicloDeVida #Seguridad #TK03
* **Evidencia:**
  <details>
    <summary>Ver video del emulador</summary>
    <br>
    <a href="https://drive.google.com/file/d/1EAmxpG_dHSY0JdnZSb5zwzKDPnxPoAVu/view?usp=drive_link">
      <img width="225" height="465" src="https://drive.google.com/file/d/1EAmxpG_dHSY0JdnZSb5zwzKDPnxPoAVu/view?usp=drive_link" alt="Ver video del emulador" />
    </a>
  </details>
* **Diseñado por:** Octavio Arnaudo
* **Ejecutado por:** Miguel Flores
* **Fecha de Ejecución:** 15/09/2026
* **Resultado Obtenido:** La navegación hacia atrás funciona correctamente: al estar en el Menú Principal, presionar atrás cierra la app y no vuelve al Login. Sin embargo, al reabrir la app, el `SplashActivity` redirige nuevamente al Login ya que la persistencia con JWT/SharedPreferences es una tarea del Sprint 2.
* **Comentarios:** El flujo de navegación cumple con lo esperado para el Sprint 1. Se marca como PENDING la persistencia total de sesión hasta completar el #TK05.

---

### TC-L-04: Validación de robustez y condiciones mínimas de contraseña (#TK31)
* **ID #:** TC-L-04
* **Título:** Validación de robustez y condiciones mínimas de contraseña (#TK31)
* **Descripción:** Evaluar el comportamiento del sistema ante el ingreso de contraseñas que no cumplen con los estándares mínimos de seguridad definidos en el Plan de Ciberseguridad (mínimo 8 caracteres).
* **Precondiciones:** App abierta en `LoginActivity`.
* **Datos de Prueba:** `etUsuario: "admin@todostock.com"` | `etPassword: "123"` (Contraseña corta e insegura).
* **Pasos:**
  1. Ingresar un correo electrónico válido.
  2. Ingresar la contraseña "123" en el campo correspondiente.
  3. Presionar el botón "INGRESAR".
* **Resultado Esperado:** El sistema debe denegar el acceso y mostrar un mensaje de error indicando que la contraseña es demasiado corta o no cumple con las políticas de seguridad del Plan #TK31.
* **Status:** FAIL
* **Prioridad:** Crítica
* **#Etiquetas:** #Seguridad #Ciberseguridad #Bug #Validacion #TK31
* **Evidencia:**
  <details>
    <summary>Ver video del emulador</summary>
    <br>
    <a href="https://drive.google.com/file/d/1vv-mHiJmwjuF-f2AvKcQpU_wgTZcLfxq/view?usp=drive_link">
      <img width="225" height="465" src="https://drive.google.com/file/d/1vv-mHiJmwjuF-f2AvKcQpU_wgTZcLfxq/view?usp=drive_link" alt="Ver video del emulador" />
    </a>
  </details>
* **Diseñado por:** Octavio Arnaudo
* **Ejecutado por:** Miguel Flores
* **Fecha de Ejecución:** 15/09/2026
* **Resultado Obtenido:** **Fallo de seguridad.** La aplicación permite el acceso al Menú Principal con una contraseña de solo 3 caracteres. La validación actual en `LoginActivity.java` solo comprueba que el campo no esté vacío (`!password.isEmpty()`), ignorando los requisitos de robustez.
* **Comentarios:** Se reporta como Bug Crítico (Bug-Log-02). Se debe implementar una validación de longitud (`password.length() < 8`) y complejidad antes de permitir el `startActivity`.

---

### TC-STK-01: Visualización de lista de productos con stock destacando ítems por debajo del umbral mínimo
* **ID #:** TC-STK-01
* **Título:** Visualización de lista de productos con stock destacando ítems por debajo del umbral mínimo
* **Descripción:** Verificar que la pantalla de Gestión de Stock muestre la lista de productos (mock) con nombre y cantidad, y que los productos con stock por debajo del umbral mínimo se resalten visualmente respecto al resto.
* **Precondiciones:** App instalada. Usuario logueado como Administrador o Vendedor. Sucursal ya seleccionada en US02 (`sucursal_id` disponible).
* **Datos de Prueba:** Lista mock con al menos 5 productos, incluyendo al menos 2 con cantidad por debajo del umbral mínimo definido (ej. `Producto A: 2` | `Producto B: 15` | `Producto C: 0` | `Producto D: 40` | `Producto E: 3`)
* **Pasos:**
  1. Ingresar a la app con rol Administrador (o Vendedor) y seleccionar una sucursal en US02.
  2. Navegar a la pantalla `activity_gestion_stock`.
  3. Observar la lista renderizada en el `RecyclerView`.
  4. Identificar visualmente los productos con cantidad baja y compararlos con los de cantidad normal.
  5. Hacer scroll a lo largo de toda la lista.
* **Resultado Esperado:** La lista muestra los productos con nombre y cantidad en cada `item_stock`. Los productos con stock por debajo del umbral mínimo se destacan visualmente (CON COLOR ROJO) respecto a los demás.
* **Status:** PASS
* **Prioridad:** Alta
* **#Etiquetas:** #Funcionales #UI #Stock #TK13 #TK14
* **Evidencia:**
  <details>
    <summary>Ver captura del emulador</summary>
    <br>
    <em><img width="215" height="450" alt="test3-1-vir" src="https://github.com/user-attachments/assets/0620626d-36b6-46af-8092-5aad2092f12f" /></em>
  </details>
* **Diseñado por:** Virginia Garcia
* **Ejecutado por:** Miguel Flores
* **Fecha de Ejecución:** 15/09/2024
* **Resultado Obtenido:** Se observan productos con stock mínimo en color rojo
* **Comentarios:** Validar con el equipo cuál es el umbral mínimo exacto configurado, para asegurar que el mock incluya casos límite (justo en el umbral, justo debajo y justo arriba).

---

### TC-STK-02: Filtrado de lista de stock al recibir `sucursal_id` distinto desde US02
* **ID #:** TC-STK-02
* **Título:** Filtrado de lista de stock al recibir `sucursal_id` distinto desde US02
* **Descripción:** Verificar que al cambiar la sucursal seleccionada en US02, la pantalla de Gestión de Stock reciba el nuevo `sucursal_id` por Intent y actualice la lista mostrada acorde a esa sucursal (aunque los datos sean mock).
* **Precondiciones:** App instalada. Usuario logueado como Administrador o Vendedor. Existen al menos 2 sucursales disponibles para seleccionar en US02, cada una con su propio set de datos mock asociado.
* **Datos de Prueba:** `sucursal_id: 1` (Sucursal Centro) → lista mock A | `sucursal_id: 2` (Sucursal Norte) → lista mock B, con productos y/o cantidades diferentes entre ambas.
* **Pasos:**
  1. Seleccionar "Sucursal Centro" (`sucursal_id: 1`) en la pantalla de US02.
  2. Navegar a `GestionStockActivity` y registrar los productos/cantidades mostrados.
  3. Volver a la pantalla de selección de sucursal (US02).
  4. Seleccionar "Sucursal Norte" (`sucursal_id: 2`).
  5. Navegar nuevamente a `GestionStockActivity` y comparar la lista mostrada con la del paso 2.
* **Resultado Esperado:** El `sucursal_id` correspondiente se recibe correctamente por Intent en ambos casos. La lista de productos mostrada en el paso 5 es distinta (o refleja el filtro esperado) respecto a la del paso 2, evidenciando que la pantalla filtra los datos mock según la sucursal recibida.
* **Status:** PASS
* **Prioridad:** Media
* **#Etiquetas:** #Funcionales #Integracion #Stock #TK15
* **Evidencia:**
  <details>
    <summary>Ver captura del emulador</summary>
    <br>
    <em><img width="215" height="450" alt="test3-2-vir" src="https://github.com/user-attachments/assets/a8e1ac33-f3a0-4e99-9e52-2c527fc49c57" /></em>
  </details>
* **Diseñado por:** Virginia Garcia
* **Ejecutado por:** Miguel Flores
* **Fecha de Ejecución:** 15/09/2026
* **Resultado Obtenido:** Se observan 3 sucursales y stocks diferentes al seleccionar cada sucursal.
* **Comentarios:** Si en Sprint 1 solo hay un set de datos mock fijo (sin variación real por sucursal), documentar como limitación conocida y validar que al menos el extra `sucursal_id` se reciba sin errores (crash) al cambiar de sucursal.

---

### TC-SSUC-01 & TC-SSUC-02 - Seleccion Sucursales
* **Diseñados por:** Candelaria Barjollo
https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=1797528588#gid=1797528588

---

### TC-SSUC-01 & TC-SSUC-02 - Movimientos Sucursales
* **Diseñados por:** Aylen Bartolino Luna
https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=1940159724#gid=1940159724

---

### TC-CP-01 Carga de Producto
* **Diseñados por:** Pedro Gonzalez
https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=832156876#gid=832156876
---

### TC-C-01 Contacto
* **Diseñados por:** Pedro Gonzalez
https://docs.google.com/spreadsheets/d/1W3yR2TZJiWFqeGJ7NlSx_uIQXClxOI8k/edit?gid=2053023542#gid=2053023542

---

## Reporte de Defectos (#BUG)
Utilice esta plantilla para reportar errores en GitHub Issues:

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

## ✅ Definition of Done (DoD)
*   [ ] Código sin errores de lint.
*   [ ] Revisión por pares (Code Review) aprobada.
*   [ ] Pasa los casos de prueba definidos arriba.
*   [ ] Sin secretos expuestos (Security Audit).

---

## 🔬 8. Informe Consolidado de Calidad, Pruebas Automatizadas y Matriz de Bugs (lib/ + issues.md)

### 🧪 8.1 Cobertura de Pruebas Unitarias e Integración Android (`app/src/test/`)
En el cliente Android nativo se implementaron cinco suites automatizadas principales en `app/src/test/java/com/ispc/todostock/`:

1. **`ValidadoresTest.java` (TK60 - PR #213, PR #226, PR #267):**
   - **Patrón de Diseño:** Arrange-Act-Assert (AAA).
   - **Casos de Prueba:** Formato de email, fortaleza de contraseña (mínimo 9 caracteres, mayúscula, número y especial), edad mínima +18 y formato de DNI.
   - *Nota de Mantenimiento (PR #267):* Se eliminaron los tests de plantilla generados por defecto por Android Studio (`ExampleUnitTest.java` / `ExampleInstrumentedTest.java`) para mantener el proyecto limpio y profesional.
2. **`StockItemTest.java` (TK61 - PR #277):**
   - **Lógica Probada:** Evaluación del cálculo de stock bajo el umbral mínimo (`isStockBajo()`), asignación de colores de advertencia y mapeo correcto entre DTOs de API REST (`StockSucursalDto`) e instancias de modelo de UI (`StockItem`).
3. **`LoginViewModelTest.java` (TK62 - PR #293):**
   - **Pruebas de ViewModel y Repositorio:** Evaluación de estados de UI de autenticación (`ResultadoLogin`), manejo de tokens JWT y emulación de llamadas asíncronas con `AuthRepository` simulado.
4. **`network/ParseoRespuestasTest.java` (AUT-NET-01 - TK64 - PR #292):**
   - **Pruebas de Integración de Red (MockWebServer - respuestas 200 OK):** Verificación del parseo de respuestas HTTP 200 OK en JSON hacia DTOs (`LoginResponse`, `SucursalDto`, `PerfilResponse`, `StockSucursalDto`).
5. **`repositorio/AuthRepositoryTest.java` (AUT-NET-02 - TK65 - PR #295, PR #297):**
   - **Pruebas de Integración de Red con Respuestas 200 OK y Errores HTTP 500 (MockWebServer):** Verificación del flujo de autenticación exitoso, guardado de tokens y manejo seguro de fallas de servidor HTTP 500 (con y sin cuerpo HTML) en `AuthRepository`, garantizando que el estado de UI `ResultadoLogin.Error` informe limpiamente al usuario sin romper la aplicación.

### 🐍 8.2 Cobertura de Pruebas Backend Django REST (`lib/Backend/`)
El submódulo backend en `lib/` cuenta con suites automatizadas integradas en el pipeline de GitHub Actions (`.github/workflows/django-tests.yml`):
- **`lib/Backend/usuarios/tests.py` (729 líneas):** Pruebas de autenticación JWT, creación de SuperUser, permisos RBAC, cambio de clave y desactivación de cuenta.
- **`lib/Backend/inventario/test_mobile_api.py` (226 líneas):** Pruebas específicas para el consumo de la app móvil (Endpoints `/api/inventario/productos/`, `/api/inventario/sucursales/`, `/api/inventario/movimientos/`).
- **`lib/Backend/inventario/test_traslados.py` (177 líneas):** Verificación de transacciones ACID en transferencias duales de stock entre sucursales.

### 🐛 8.3 Ciclo de Vida y Resolución de Defectos (Issues #167, #168, #169, #183, #184)
| Bug ID | Módulo / Componente | Descripción del Defecto | Severidad | PR Corrección (`issues.md`) | Verificación |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **#167** | Registro / API | El registro aceptaba contraseñas débiles | Alta | PR #171, PR #223 | `ValidadoresTest.java` & API HTTP 400 |
| **#168** | Registro / API | Retornaba HTTP 500 al enviar DNI repetido | Alta | PR #173 | API HTTP 409 Conflict |
| **#169** | Registro / API | Aceptaba DNI con letras o longitud inválida | Media | PR #171 | `ValidadoresTest.java` |
| **#183** | Movimientos Stock | TC-MOV-007: Fallaba validación de stock origen | Alta | PR #185 | Peer Testing y log de API |
| **#184** | Perfil Usuario | Excepción visual al editar datos en nulo | Media | PR #180 | `EditarPerfilActivity` |

---

### 🤖 8.4 Pruebas Automatizadas de Interfaz de Usuario (UI / Espresso) y Colecciones Postman (PR #298, PR #299)
- **Espresso UI Tests (AUT-UI-01 - TK70 - PR #299):**
  - **Ubicación:** `app/src/androidTest/java/com/ispc/todostock/LoginFlujoTest.java`.
  - **Patrón:** Page Object Model (`LoginScreen.java`, `MenuPrincipalScreen.java`).
  - **Herramientas & Seguridad:** Integración de `AccessibilityChecks.enable()` para auditoría visual automática durante la ejecución e `IdlingResource` para sincronización de llamadas de red.
  - **Flujo Validado:** Inicio de sesión completo desde `LoginActivity`, ingreso de credenciales, recepción de token JWT y transición verificada hacia `MenuPrincipalActivity`.
- **Colecciones de Prueba Postman / Newman (AUT-API-02 - TK68 - PR #298):**
  - **Ubicación:** `app/src/test/java/com/ispc/todostock/feat/PostmanConfig.java` y colección JSON de Postman.
  - **Ámbito:** Pruebas automáticas de integración de API para el catálogo completo de productos.
