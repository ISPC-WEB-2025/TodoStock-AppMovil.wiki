# Plan de Ciberseguridad y Privacidad (Privacy by Design)

Responsable: **Octavio Arnaudo** (#TK31 - Sprint 1)

Enlace: **https://drive.google.com/file/d/15kLuM3k91j3ies_6rDmanfDK_S5aUV2n/view?usp=sharing**

## 🛡️ Introducción
Este documento establece las directrices y políticas de seguridad para **TodoStock Mobile**, garantizando la protección de la integridad, disponibilidad y confidencialidad de la información de inventario y datos de empleados.

---

## 🔐 Políticas Mínimas de Seguridad

### 1. Política de Contraseñas Robustas
Para prevenir ataques de fuerza bruta y asegurar las cuentas de los empleados:
*   **Longitud mínima:** 8 caracteres.
*   **Complejidad:** Debe incluir al menos una mayúscula, una minúscula, un número y un carácter especial.
*   **Validación:** Se implementarán validaciones en el lado del cliente (`TextInputLayout`) y en el servidor.
*   **Hashing:** Las contraseñas nunca se almacenan en texto plano en la base de datos; se utiliza un algoritmo de hash seguro (ej. BCrypt).

### 2. Control de Sesiones
*   **Tokens Temporales:** Las sesiones se gestionan mediante tokens JWT con un tiempo de expiración definido.
*   **Cierre de Sesión:** El usuario tiene la opción de cerrar sesión manualmente, lo que invalida el token localmente.
*   **Re-autenticación:** Si el token expira, la aplicación redirigirá automáticamente a la pantalla de Login.

### 3. Comunicación Segura (SSL/TLS)
*   Toda comunicación entre la aplicación móvil y el servidor backend se realiza exclusivamente a través de **HTTPS**.
*   Se utiliza el protocolo **TLS 1.2 o superior** para cifrar los datos en tránsito, evitando ataques de *Man-in-the-Middle* (MitM).

### 4. Auditoría de Seguridad
*   **Bitácora de Movimientos:** Cada ajuste de stock o traslado queda registrado con el ID del usuario, fecha, hora y sucursal.
*   **Logs de Error:** Los errores críticos se registran en el servidor para detectar intentos de acceso no autorizados o fallos de inyección.

---

## 🔑 Implementación de JWT (Justificación Técnica)
**TodoStock Mobile utiliza JSON Web Tokens (JWT) como mecanismo principal de autenticación.**

### ¿Por qué elegimos JWT?
1.  **Stateless (Sin Estado):** El servidor no necesita almacenar sesiones en memoria, lo que permite una mayor escalabilidad y facilita la arquitectura de microservicios.
2.  **Seguridad:** El token está firmado digitalmente, lo que garantiza que la información contenida no ha sido alterada por terceros.
3.  **Portabilidad:** Es ideal para aplicaciones móviles ya que el token puede almacenarse localmente de forma segura y enviarse en cada petición HTTP.
4.  **Eficiencia:** Permite incluir información del usuario (como el rol de Administrador o Vendedor) directamente en el *payload*, reduciendo la necesidad de consultas adicionales a la base de datos para verificar permisos básicos.

### Manejo en Android
*   **Transmisión:** Se inyecta en el encabezado `Authorization: Bearer <token>` mediante un `Interceptor` de OkHttp.
*   **Almacenamiento:** **Prohibido el uso de SharedPreferences estándar.** Se utiliza obligatoriamente `EncryptedSharedPreferences` para cifrar el token en el almacenamiento físico del dispositivo.

---

## 🧩 Ofuscación y Protección del Código
*   Se activa **R8/ProGuard** en el modo `release` para:
    *   Renombrar clases y métodos, dificultando la ingeniería inversa.
    *   Eliminar llamadas a `Log.d` y otros mensajes de depuración que podrían exponer lógica sensible.

---
> [!CAUTION]
> **Queda terminantemente prohibido** subir archivos de configuración (como `google-services.json`), claves API o secretos de firma al repositorio público. Utilice variables de entorno o archivos `.gitignore`.
