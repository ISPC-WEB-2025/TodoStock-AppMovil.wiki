# Plan de Testing y Calidad

Responsable de Calidad: **Octavio Arnaudo**

## 🎯 Estrategia de Testing (Shift-Left)
Se aplican pruebas desde las fases tempranas del desarrollo para reducir costes de corrección.

---

## 📋 Casos de Prueba (#TK30)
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
    <summary>📷 Ver captura del emulador</summary>
    <br>
    <img width="215" height="450" alt="test2" src="https://github.com/user-attachments/assets/b4e33ae3-b5c4-40c4-941f-651362df0bbb" />
  </details>
* **Diseñado por:** Miguel Flores
* **Ejecutado por:** Virginia García
* **Fecha de Ejecución:** 14/09/2026
* **Resultado Obtenido:** Navega fluidamente al Menú Principal mostrando la sesión activa con el nombre ingresado.
* **Comentarios:** Valida el flujo principal de ingreso sin API para Sprint 1 (TK03) y el pasaje del dato de usuario por Intent.

### 🧪 Módulo: Movimientos (#US06)
3.  **ID: TC03 - Origen igual a Destino:**
    *   **Acción:** Seleccionar Sucursal A en ambos spinners.
    *   **Esperado:** Botón "Confirmar" deshabilitado.

*(Añadir aquí el resto de los 12 casos conforme se completen)*

---

## 🛠️ Reporte de Defectos (#BUG)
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
