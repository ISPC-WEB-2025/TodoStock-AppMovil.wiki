# 📑 Anexo II: Diagrama de Navegabilidad y Evidencia Visual (#TK102 / #TK32)

**Proyecto:** TodoStock Mobile — Android Nativo  
**Estándar:** IEEE 830-1998 — Anexo II  
**Responsable de Documentación:** Octavio Arnaudo  

---

## 🔗 1. Documentación Externa (#TK29)

*   📄 **[IEEE830 - Especificación de Requerimientos de Software (Google Docs)](https://docs.google.com/document/d/1HbluHEWvB1vePiBP5ZH2-KTT44yN-akaJDhwbSjchsc/edit?usp=drive_link)**
*   *Nota: Solicitar acceso al administrador si el enlace externo requiere permisos.*

---

## 🗺️ 2. Diagrama de Navegabilidad de la Aplicación Móvil (#TK102)

*El siguiente mapa ilustra el flujo de interacción entre las 10 `Activities` del sistema nativo Android, respetando el ciclo de autenticación JWT, paso de parámetros por `Intent` y control de acceso basado en roles (`ADMINISTRADOR` vs `EMPLEADO/VENDEDOR`).*

```mermaid
graph TD
    %% Nodos Principales
    START([Inicio App]) --> Splash[SplashActivity<br/>Splash & Logo]
    Splash -- "Timer 3s (finish)" --> Login[LoginActivity<br/>Autenticación JWT]

    %% Flujo de Registro
    Login -- "Click 'Registrarme'" --> Registro[RegistroActivity<br/>Formulario de Registro]
    Registro -- "Nav Back / Registro Exitoso (finish)" --> Login
    Registro -- "Click 'Ver Términos'" --> TyC[Diálogo / Pantalla<br/>Términos y Condiciones]

    %% Flujo de Inicio de Sesión Exitoso
    Login -- "Auth Exitosa 200 OK<br/>(Guarda JWT en SesionManager + finish)" --> Menu[MenuPrincipalActivity<br/>Hub Principal de Navegación]

    %% Sub-pantallas desde el Menú Principal
    Menu -- "1. Click 'Sucursales'" --> Sucursales[SeleccionSucursalActivity<br/>Lista de Sucursales]
    Menu -- "2. Click 'Stock'" --> Stock[GestionStockActivity<br/>Inventario por Sucursal]
    Menu -- "3. Click 'Carga Producto'" --> CargaProd[CargaProductoActivity<br/>Alta en Catálogo]
    Menu -- "4. Click 'Movimientos'" --> Movimientos[MovimientosActivity<br/>Traslado de Stock]
    Menu -- "5. Click 'Contacto'" --> Contacto[ContactoActivity<br/>Formulario de Soporte]
    Menu -- "6. Click 'Perfil'" --> Perfil[PerfilActivity<br/>Datos del Usuario]

    %% Navegación Interna entre Sucursal y Stock
    Sucursales -- "Selecciona Sucursal (Intent: sucursal_id)" --> Stock

    %% Cierre de Sesión
    Menu -- "Click 'Cerrar Sesión' (Limpia SesionManager + finish)" --> Login

    %% Botones de Retorno (Back Navigation)
    Sucursales -. "Toolbar Back (finish)" .-> Menu
    Stock -. "Toolbar Back (finish)" .-> Menu
    CargaProd -. "Toolbar Back (finish)" .-> Menu
    Movimientos -. "Toolbar Back (finish)" .-> Menu
    Contacto -. "Toolbar Back (finish)" .-> Menu
    Perfil -. "Toolbar Back (finish)" .-> Menu

    %% Estilos de Nodos
    classDef inicio fill:#1e293b,stroke:#475569,stroke-width:2px,color:#fff;
    classDef auth fill:#1e40af,stroke:#3b82f6,stroke-width:2px,color:#fff;
    classDef hub fill:#15803d,stroke:#22c55e,stroke-width:2px,color:#fff;
    classDef subpantalla fill:#374151,stroke:#9ca3af,stroke-width:1px,color:#fff;

    class START,Splash inicio;
    class Login,Registro,TyC auth;
    class Menu hub;
    class Sucursales,Stock,CargaProd,Movimientos,Contacto,Perfil subpantalla;
```

---

## 📸 3. Evidencia Visual e Interfaces del Sistema (#TK32 / #TK102)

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

---
[Volver al Home](Home.md) | [Ver Diagrama de Navegabilidad Detallado](Diagrama-Navegabilidad.md)
