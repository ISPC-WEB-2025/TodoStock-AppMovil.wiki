# Plan de Testing y Calidad

Responsable de Calidad: **Octavio Arnaudo**

## 🎯 Estrategia de Testing (Shift-Left)
Se aplican pruebas desde las fases tempranas del desarrollo para reducir costes de corrección.

---

## 📋 Casos de Prueba (#TK30)
*Total: 12 casos (2 por integrante).*

### 🧪 Módulo: Login (#US01)
1.  **ID: TC01 - Credenciales Correctas:**
    *   **Entrada:** `admin@todostock.com` / `admin123`.
    *   **Esperado:** Navegación al menú principal.
2.  **ID: TC02 - Campo Vacío:**
    *   **Entrada:** Usuario vacío.
    *   **Esperado:** Error visual "El campo no puede estar vacío".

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
