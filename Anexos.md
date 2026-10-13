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
| <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/09/screenshot_20260915_splash.png" alt="Splash Activity" width="320"><br/>*(SplashActivity)* | <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_login.png" alt="Login Activity" width="320"><br/>*(LoginActivity - TK01/05)* |

---

#### 2. Menú Principal (MenuPrincipalActivity) y Selección de Sucursal (SeleccionSucursalActivity)
* **MenuPrincipalActivity:** Hub operativo con banner de usuario activo, insignias de rol (`Administrador` vs `Empleado`) y accesos directos a las funciones.
* **SeleccionSucursalActivity:** Listado dinámico de sucursales integradas con `RecyclerView`. Al seleccionar una sucursal, transmite `sucursal_id` hacia la pantalla de stock.

| Menú Principal | Selección de Sucursal |
| :---: | :---: |
| <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_menu.png" alt="Menu Principal" width="320"><br/>*(MenuPrincipalActivity - TK02/114)* | <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_sucursales.png" alt="Sucursales" width="320"><br/>*(SeleccionSucursalActivity - TK09/12)* |

---

#### 3. Gestión de Stock (GestionStockActivity) y Movimientos (MovimientosActivity)
* **GestionStockActivity:** Tarjetas de catálogo de productos con filtrado por sucursal, cálculo de existencia y alerta resaltada por stock mínimo.
* **MovimientosActivity:** Formulario de transferencias de inventario entre sucursales origen y destino con validación de stock disponible.

| Gestión de Stock | Movimientos de Stock | Detalle de Movimiento |
| :---: | :---: | :---: |
| <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_stock.png" alt="Inventario" width="320"><br/>*(GestionStockActivity - TK13/16/17)* | <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_movimientos.png" alt="Movimientos" width="320"><br/>*(MovimientosActivity - TK24/27)* | <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_movimiento.png" alt="Detalle Movimiento" width="320"><br/>*(MovimientosActivity - Detalle)* |

---

### 🔹 Sprint 2 — Pantallas Nuevas del Incremento (#TK102)

#### 4. Formulario de Registro de Usuarios (RegistroActivity - #TK34) y Términos (#TK52)
* **RegistroActivity:** Permite la creación de nuevas cuentas completando Nombre, Email, DNI, Fecha de Nacimiento (entrada directa por teclado con máscara), Contraseña y Aceptación explícita de Términos y Condiciones.
* **TerminosActivity:** Presenta el marco normativo de privacidad y la opción de arrepentimiento/baja de cuenta (Ley 25.326).

| Registro Activity (Formulario) | Términos & Condiciones (Pantalla) |
| :---: | :---: |
| <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_signup.png" alt="Registro Formulario" width="320"><br/>*(RegistroActivity - TK34)* | <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_terms.png" alt="Terminos y Condiciones" width="320"><br/>*(TerminosActivity - TK52)* |

---

#### 5. Carga de Producto (CargaProductoActivity - #TK21/#TK22/#TK23) y Detalle (#TK38/#TK39)
* **CargaProductoActivity:** Formulario administrativo para dar de alta nuevos artículos en el sistema completando Nombre, Descripción, Categoría, Precio de Venta y Código SKU.
* **Detalle de Producto:** Vista de detalle y consulta de información de un artículo específico en catálogo.

| Carga de Producto (Formulario) | Detalle de Producto |
| :---: | :---: |
| <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_gestion.png" alt="Carga de Producto" width="320"><br/>*(CargaProductoActivity - TK21/22/23)* | <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_producto.png" alt="Detalle de Producto" width="320"><br/>*(DetalleProducto - TK38/39)* |

---

#### 6. Contacto Institucional y Soporte (ContactoActivity - #TK18/#TK19/#TK42)
* **ContactoActivity:** Formulario de atención y reporte de incidencias para usuarios. Permite enviar Nombre, Email, Asunto y Mensaje al equipo de soporte.
* **Manejo de Errores y Feedback:** Valida entradas mediante `Validadores.java` y envía la consulta vía `POST /api/contacto/` mostrando alertas tipo Toast.

| Formulario de Contacto y Soporte |
| :---: |
| <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_contact.png" alt="Contacto Activity" width="320"><br/>*(ContactoActivity - TK18/19/42)* |

---

#### 7. Perfil de Usuario (PerfilActivity) y Gestión de Credenciales (EditarPerfilActivity - #TK94/#TK95)
* **PerfilActivity:** Muestra el perfil del usuario autenticado, su rol en el sistema (`SuperAdmin`, `Administrador` o `Empleado`) y opciones de configuración de la cuenta.
* **EditarPerfilActivity / Credenciales:** Permite la actualización de datos personales, cambio de contraseña y gestión de credenciales.

| Perfil de Usuario | Gestión de Credenciales / Clave |
| :---: | :---: |
| <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_profile.png" alt="Perfil Activity" width="320"><br/>*(PerfilActivity - TK94/95)* | <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_credenciales.png" alt="Gestión de Credenciales" width="320"><br/>*(EditarPerfilActivity - TK94/95)* |

---

#### 8. Administración de Usuarios (#TK36) y Registros Pendientes (#TK109)
* **Administración y Listado de Usuarios:** Panel administrativo para listar, modificar rol y gestionar cuentas de empleados y administradores.
* **Cargar Usuario:** Formulario de alta y edición de datos de usuario desde la administración.
* **Aprobación de Usuarios Pendientes:** Pantalla de revisión y aprobación de registros pendientes según la jerarquía de roles (SuperAdmin aprueba Admins; Admin aprueba Empleados).

| Listado de Usuarios | Cargar Usuario (Formulario) | Registros Pendientes |
| :---: | :---: | :---: |
| <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_usuarios.png" alt="Listado Usuarios" width="320"><br/>*(GestionUsuarios - TK36)* | <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_usuario.png" alt="Cargar Usuario" width="320"><br/>*(CargarUsuario - TK36)* | <img src="https://octavioarnaudo.wordpress.com/wp-content/uploads/2026/10/screenshot_20261012_pendientes.png" alt="Registros Pendientes" width="320"><br/>*(AprobacionPendientes - TK109)* |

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
[Volver al Home](Home.md) | [Ver Diagrama de Navegabilidad Detallado](Navegabilidad.md)
