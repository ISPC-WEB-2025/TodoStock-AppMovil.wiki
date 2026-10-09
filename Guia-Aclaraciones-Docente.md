# 🎓 Guía de Aclaraciones y Orientación de Evaluación para la Cátedra

Este documento ha sido elaborado a solicitud del docente para sintetizar el funcionamiento integral, las decisiones de arquitectura, las credenciales de prueba y la localización de los principales artefactos del proyecto **TodoStock**, desarrollado por el equipo **CodeLab**.

---

## 📌 1. Accesos Rápidos, Entornos Desplegados y Credenciales Demo

Para facilitar la corrección y prueba del sistema en sus distintas capas (Web, API REST, Admin Panel y App Mobile), se detallan a continuación los entornos activos en producción y las cuentas de prueba configuradas:

### 🌐 Entornos en Producción

| Componente | Plataforma | URL Pública | Repositorio GitHub |
| :--- | :--- | :--- | :--- |
| **Frontend Web (SPA Angular 21)** | Vercel | [https://todo-stock.vercel.app/](https://todo-stock.vercel.app/) | [TodoStock Repo](https://github.com/ISPC-WEB-2025/TodoStock) |
| **Backend REST API (Django 6)** | Alwaysdata | [https://todostock.alwaysdata.net/api/](https://todostock.alwaysdata.net/api/) | [TodoStock Repo](https://github.com/ISPC-WEB-2025/TodoStock) |
| **Panel de Administración Django** | Alwaysdata | [https://todostock.alwaysdata.net/admin/](https://todostock.alwaysdata.net/admin/) | [TodoStock Repo](https://github.com/ISPC-WEB-2025/TodoStock) |
| **Aplicación Móvil (Android Java)** | Google Play / APK | Android App Native | [TodoStock-AppMovil Repo](https://github.com/ISPC-WEB-2025/TodoStock-AppMovil) |

### 🔐 Credenciales Demo (Desarrollo y Producción)

Para la evaluación del sistema completo se provee la cuenta principal de SuperAdministrador:

* **Email / Usuario:** `admin@codelab.com`
* **Contraseña:** `AdminPassword123!`
* **Rol:** `ADMINISTRADOR` (`is_superuser=True`, `is_staff=True`)
* **Permisos:** Acceso completo a la API, Panel Django Admin, Dashboard Web y la Aplicación Móvil Android.

---

## 🛡️ 2. Jerarquía de Autenticación y SuperAdministrador Django ([ADR-0008](https://github.com/ISPC-WEB-2025/TodoStock/blob/main/Docs/ADR/0008-blindaje-jerarquia-admin-y-autoservicio-perfil.md))

Para responder a las observaciones sobre seguridad y niveles de acceso en Django:

1. **Diferenciación entre SuperAdmin (`is_superuser`) y Admins Estándar:**
    * **SuperAdmin (`is_superuser=True`)**: Cuenta raíz del sistema. Es la única cuenta habilitada para crear, editar, reasignar roles o desactivar a otros usuarios administradores.
    * **Administrador Estándar**: Gestiona sucursales, inventario, productos y empleados, pero la API le bloquea el intento de modificar o resetear contraseñas de otros administradores (`HTTP 403 Forbidden`).
2. **Exposición en API (`/api/usuarios/me/`)**:
    * El payload del usuario autenticado expone los flags `is_superuser` y `es_empleado`, permitiendo que tanto la Web como la App Móvil muestren la distintiva insignia visual (**`Super Admin`** vs **`Administrador`** vs **`Empleado`**).
3. **Desacople de Gestión de Contraseñas**:
    * Se eliminó el cambio de clave desde peticiones `PUT` generales. Se dispuso el endpoint de autoservicio `POST /api/usuarios/me/change-password/` (requiere `password_actual`) y el endpoint restringido `POST /api/usuarios/<id>/reset-password/` para reset administrativo de empleados.

---

## 👥 3. Unificación Operativa de Roles a Empleado (`es_empleado`) ([ADR-0007](https://github.com/ISPC-WEB-2025/TodoStock/blob/main/Docs/ADR/0007-unificacion-roles-deposito-vendedor-en-empleado.md))

### Contexto y Problema Detectado en Clase
En la operatoria real de sucursales y depósitos, los colaboradores alternan constantemente entre la atención al público (ventas) y la logística interna (conteo de stock, recepción y traslado de mercadería). Exigir cuentas o perfiles separados para "Vendedor" y "Personal de Depósito" generaba una alta fricción UX (cierres y aperturas constantes de sesión en los dispositivos móviles).

### Solución Arquitectónica Implementada
1. **Preservación Físico-Relacional en MySQL**:
    * No se eliminaron ni fusionaron los roles en la base de datos. La tabla `roles` mantiene los registros independientes: `ADMINISTRADOR`, `VENTAS` y `DEPOSITO`. Esto evita migraciones de BD destructivas y pérdida de historial.
2. **Abstracción Lógica en la API (`es_empleado`)**:
    * El backend Django expone una propiedad calculada `@property es_empleado` en los endpoints de autenticación:
      ```python
      @property
      def es_empleado(self):
          return self.rol is not None and self.rol.nombre.lower() in [
              "empleado",
              "ventas",
              "deposito",
          ]
      ```
3. **Consumo Unificado en App Móvil**:
    * La app Android evalúa `es_empleado` para habilitar el menú de herramientas operativas (búsqueda de catálogo, escáner, control de existencias y registro de traslados).
4. **Preparación Transparente a Futuro**:
    * Si en fases posteriores se decide activar permisos restrictivos (ej. alta de mercadería reservada solo a depósito), el cliente móvil simplemente evaluará el objeto `user.rol.nombre` directamente, sin requerir ningún cambio de esquema en MySQL.

---

## 📐 4. Referencias a Diagramas de Arquitectura y Diseño

Los diagramas del sistema se encuentran versionados en el repositorio del backend/web:

* 📊 **Diagrama de Clases UML**:
    * Archivo de imagen: [diagrama_clases.png](https://github.com/ISPC-WEB-2025/TodoStock/blob/main/Docs/Diagrams/diagrama_clases.png)
    * Código Mermaid: [diagrama-de-clases.mmd](https://github.com/ISPC-WEB-2025/TodoStock/blob/main/Docs/Diagrams/diagrama-de-clases.mmd)
* 🗄️ **Diagrama Entidad-Relación (DER)**:
    * Archivo de imagen: [TodoStock-DER-corregido.png](https://github.com/ISPC-WEB-2025/TodoStock/blob/main/Docs/Diagrams/TodoStock-DER-corregido.png)
* 🧩 **Modelo Relacional Lógico**:
    * Archivo de imagen: [TodoStock-Modelo relacional (lógico)-corregido3.png](https://github.com/ISPC-WEB-2025/TodoStock/blob/main/Docs/Diagrams/TodoStock-Modelo%20relacional%20(l%C3%B3gico)-corregido3.png)

---

## 📚 5. Guía de Documentación Técnica en Repositorio TodoStock

En la carpeta [`Docs/`](https://github.com/ISPC-WEB-2025/TodoStock/tree/main/Docs) de [TodoStock](https://github.com/ISPC-WEB-2025/TodoStock) se centralizan las especificaciones técnicas de la API REST y las guías de infraestructura:

1. 📄 **[API_MOBILE.md](https://github.com/ISPC-WEB-2025/TodoStock/blob/main/Docs/API_MOBILE.md)**:
    * Especificación detallada de endpoints consumidos por la aplicación Android, estructuras JSON de solicitud/respuesta, encabezados JWT y códigos de estado HTTP.
2. 🏛️ **[Registros de Decisiones de Arquitectura (ADR)](https://github.com/ISPC-WEB-2025/TodoStock/tree/main/Docs/ADR)**:
    * **ADR-0001**: Filtrado de movimientos en servidor.
    * **ADR-0002**: Registro dual de traslados entre sucursales.
    * **ADR-0003**: Desacople de operador en movimientos.
    * **ADR-0004**: Enforcement global de autenticación JWT.
    * **ADR-0005**: Sucursal central y distribución jerárquica.
    * **ADR-0006**: Arquitectura de consumo de backend desde App Mobile.
    * **ADR-0007**: Unificación operativa de roles Vendedor/Depósito en `es_empleado`.
    * **ADR-0008**: Blindaje de jerarquía administrativa y SuperAdmin.
3. 🚀 **Guías de Despliegue y Pruebas**:
    * [DEPLOY_ALWAYSDATA.md](https://github.com/ISPC-WEB-2025/TodoStock/blob/main/Docs/DEPLOY_ALWAYSDATA.md) & [GUIA_DESPLIEGUE_DJANGO_ALWAYSDATA.md](https://github.com/ISPC-WEB-2025/TodoStock/blob/main/Docs/GUIA_DESPLIEGUE_DJANGO_ALWAYSDATA.md): Configuración de WSGI, MySQL y variables de entorno en servidor Alwaysdata.
    * [DEPLOY_VERCEL.md](https://github.com/ISPC-WEB-2025/TodoStock/blob/main/Docs/DEPLOY_VERCEL.md): Despliegue continuo del Frontend Web en Vercel.
    * [GUIA_TESTING_API.md](https://github.com/ISPC-WEB-2025/TodoStock/blob/main/Docs/GUIA_TESTING_API.md): Colecciones e instrucciones para pruebas de integración con Postman / cURL.

---

## 📑 6. Índice de Documentación Académica y Legal en Wiki TodoStock-AppMovil

Documentos formales elaborados por el equipo **CodeLab** en la [Wiki de TodoStock-AppMovil](https://github.com/ISPC-WEB-2025/TodoStock-AppMovil/wiki):

1. 📋 **[Product Backlog](https://github.com/ISPC-WEB-2025/TodoStock-AppMovil/wiki/Product-Backlog)**: Historias de Usuario (#US), Tareas Técnicas (#TK) y estimaciones en Story Points.
2. 🔄 **[Registro de Ceremonias Scrum](https://github.com/ISPC-WEB-2025/TodoStock-AppMovil/wiki/Registro-de-ceremonias-Scrum)**: Registros detallados de Sprint Planning, Daily Standups, Reviews y Retrospectivas.
3. 🔒 **[Ciberseguridad](https://github.com/ISPC-WEB-2025/TodoStock-AppMovil/wiki/Ciberseguridad)**: Matriz de riesgos, políticas de almacenamiento seguro de tokens JWT (`EncryptedSharedPreferences`) y sanitización.
4. ⚖️ **[Protección de Datos y Aspectos Legales](https://github.com/ISPC-WEB-2025/TodoStock-AppMovil/wiki/Proteccion-de-Datos)**: Cumplimiento Ley 25.326 (Habeas Data), RGPD, Términos y Condiciones, y Botón de Arrepentimiento (Ley 24.240 y Res. 272/2020).
5. 🧪 **[Testing y Calidad (QA)](https://github.com/ISPC-WEB-2025/TodoStock-AppMovil/wiki/Testing-y-Calidad)**: Plan de pruebas, matriz de casos de prueba (#TC) y reporte de hallazgos.
6. 📄 **[Documentación IEEE830 / SRS](https://github.com/ISPC-WEB-2025/TodoStock-AppMovil/wiki/Anexos-IEEE830)**: Especificación formal de Requerimientos de Software y anexos con capturas de pantalla.
