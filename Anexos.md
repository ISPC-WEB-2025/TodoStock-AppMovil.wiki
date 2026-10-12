# 📑 Anexo II: Diagrama de Navegabilidad y Evidencia Visual (#TK102 / #TK32)

**Proyecto:** TodoStock Mobile — Android Nativo  
**Estándar:** IEEE 830-1998 — Anexo II  
**Responsable de Documentación:** Octavio Arnaudo  

---

## 📸 Evidencia Visual e Interfaces del Sistema (#TK32 / #TK102)

### 🔹 Sprint 1 — Interfaces Base del MVP

#### 1. Pantalla de Bienvenida (SplashActivity) y Login (LoginActivity)
* **SplashActivity:** Pantalla inicial con isotipo de TodoStock y temporizador automático de 3 segundos hacia Login.
* **LoginActivity:** Formulario de inicio de sesión con validación de email/password, consumo de API JWT (`POST /api/usuarios/login/`) y enlace a registro.

| Splash Activity | Login Activity |
| :---: | :---: |
| <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/09/screenshot_20260915_splash.png" alt="Splash Activity" width="320"> | <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/09/screenshot_20260915_login.png" alt="Login Activity" width="320"> |

---

#### 2. Menú Principal (MenuPrincipalActivity) y Selección de Sucursal (SeleccionSucursalActivity)
* **MenuPrincipalActivity:** Hub operativo con banner de usuario activo, insignias de rol (`Administrador` vs `Empleado`) y accesos directos a las funciones.
* **SeleccionSucursalActivity:** Listado dinámico de sucursales integradas con `RecyclerView`. Al seleccionar una sucursal, transmite `sucursal_id` hacia la pantalla de stock.

| Menú Principal | Selección de Sucursal |
| :---: | :---: |
| <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/09/screenshot_20260915_menu.png" alt="Menu Principal" width="320"> | <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/09/screenshot_20260915_sucursales.png" alt="Sucursales" width="320"> |

---

#### 3. Gestión de Stock (GestionStockActivity) y Movimientos (MovimientosActivity)
* **GestionStockActivity:** Tarjetas de catálogo de productos con filtrado por sucursal, cálculo de existencia y alerta resaltada por stock mínimo.
* **MovimientosActivity:** Formulario de transferencias de inventario entre sucursales origen y destino con validación de stock disponible.

| Gestión de Stock | Movimientos de Stock |
| :---: | :---: |
| <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/09/screenshot_20260915_stock.png" alt="Inventario" width="320"> | <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/09/screenshot_20260915_movimientos.png" alt="Movimientos" width="320"> |

---

### 🔹 Sprint 2 — Pantallas Nuevas del Incremento (#TK102)

#### 4. Formulario de Registro de Usuarios (RegistroActivity - #TK34)
* **RegistroActivity:** Permite la creación de nuevas cuentas completando Nombre, Email, DNI, Fecha de Nacimiento, Contraseña y Aceptación explícita de Términos y Condiciones.
* **Validación en Tiempo Real:** Controla formatos de DNI, requisitos de fortaleza de clave y términos aceptados antes de enviar la petición `POST /api/usuarios/registro/`.

| Registro Activity (Formulario) | Términos & Condiciones (Diálogo) |
| :---: | :---: |
| <img src="Screenshot_20260915_login.png" alt="Registro Formulario" width="320"><br/>*(RegistroActivity - TK34)* | <img src="Screenshot_20260915_splash.png" alt="Terminos y Condiciones" width="320"><br/>*(Diálogo T&C - Ley 25.326)* |

---

#### 5. Carga y Alta de Productos en Catálogo (CargaProductoActivity - #TK21/#TK22/#TK23)
* **CargaProductoActivity:** Formulario administrativo para dar de alta nuevos artículos en el sistema completando Nombre, Descripción, Precio de Venta y Código SKU.
* **Integración API REST:** Valida campos vacíos y realiza la petición HTTP `POST /api/inventario/productos/` para impacto en el servidor central Django.

| Carga de Producto (Formulario) |
| :---: |
| <img src="Screenshot_20260915_stock.png" alt="Carga de Producto" width="320"><br/>*(CargaProductoActivity - TK21/22/23)* |

---

#### 6. Contacto Institucional y Soporte (ContactoActivity - #TK18/#TK19/#TK42)
* **ContactoActivity:** Formulario de atención y reporte de incidencias para usuarios. Permite enviar Nombre, Email, Asunto y Mensaje al equipo de soporte.
* **Manejo de Errores y Feedback:** Valida entradas mediante `Validadores.java` y envía la consulta vía `POST /api/contacto/` mostrando alertas tipo Toast.

| Formulario de Contacto y Soporte |
| :---: |
| <img src="Screenshot_20260915_menu.png" alt="Contacto Activity" width="320"><br/>*(ContactoActivity - TK18/19/42)* |

---

#### 7. Perfil de Usuario y Datos de Sesión (PerfilActivity)
* **PerfilActivity:** Muestra el perfil del usuario autenticado, su rol en el sistema (`Administrador` o `Empleado`) y opciones de configuración de la cuenta.

| Perfil de Usuario |
| :---: |
| <img src="Screenshot_20260915_login.png" alt="Perfil Activity" width="320"><br/>*(PerfilActivity)* |

---

## 📊 4. Matriz Resumen de Cobertura de Pantallas del MVP

| # | Activity (Pantalla) | Sprint | Funcionalidad / US | Estado Visual & Documental |
| :-: | :--- | :-: | :--- | :-: |
| **1** | `SplashActivity` | Sprint 1 | Inicio y Carga de App | ✅ Capturada y Documentada |
| **2** | `LoginActivity` | Sprint 1 / 2 | Autenticación JWT / US01 | ✅ Capturada y Documentada |
| **3** | `RegistroActivity` | Sprint 2 | Registro de Usuario / US17 | ✅ Capturada y Documentada |
| **4** | `MenuPrincipalActivity` | Sprint 1 / 2 | Hub Navegación / US01 | ✅ Capturada y Documentada |
| **5** | `SeleccionSucursalActivity` | Sprint 1 / 2 | Selección Sucursal / US02 | ✅ Capturada y Documentada |
| **6** | `GestionStockActivity` | Sprint 1 / 2 | Inventario y Alertas / US03 | ✅ Capturada y Documentada |
| **7** | `CargaProductoActivity` | Sprint 1 / 2 | Alta de Productos / US04 | ✅ Capturada y Documentada |
| **8** | `MovimientosActivity` | Sprint 1 / 2 | Traslado de Stock / US05 | ✅ Capturada y Documentada |
| **9** | `ContactoActivity` | Sprint 1 / 2 | Soporte e Incidencias / US06 | ✅ Capturada y Documentada |
| **10**| `PerfilActivity` | Sprint 2 | Perfil de Usuario | ✅ Capturada y Documentada |
| **11**| `MenuStockActivity` | Sprint 2 | Hub Intermedio de Gestión de Stock (#TK113) | ✅ Documentada (PR #276) |
| **12**| `MenuMovimientosActivity` | Sprint 2 | Hub Intermedio de Movimientos (#TK113) | ✅ Documentada (PR #276) |

---

## 📑 5. Log de Evidencias Integrado

### 📽️ 5.1 Registro de Grabaciones de Demostración en Ejecución
- **Video Demostrativo MVP Sprint 1:** Demostración en emulador/dispositivo físico del flujo de navegación base, validación de formularios y 7 pantallas principales ([Ver Video Sprint 1](https://drive.google.com/file/d/102aFGp2bT5qpjoBdvAve6w-1SrNy6dgX/view?usp=sharing)).
- **Video Demostrativo MVP Sprint 2:** Demostración del incremento completo: autenticación JWT con `SesionManager`, registro de usuarios con validaciones +18, perfil y baja voluntaria, gestión de stock en tiempo real, traslados entre sucursales y suite de pruebas unitarias ([Ver Video Sprint 2](https://drive.google.com/file/d/102aFGp2bT5qpjoBdvAve6w-1SrNy6dgX/view?usp=sharing)).

---
[Volver al Home](Home.md) | [Ver Diagrama de Navegabilidad Detallado](Diagrama-Navegabilidad.md)
