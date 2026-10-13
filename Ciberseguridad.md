# Plan de Ciberseguridad, Privacidad y Marco Legal (Privacy by Design)

Responsables del Módulo de Seguridad: **Aylén Bartolino Luna / Pedro González** (#RNF-SEG)  
Responsable de Documentación y Marco Legal: **Octavio Arnaudo** (#TK31 - Sprint 1 / #TK105 - Sprint 2)

Enlace: **https://drive.google.com/file/d/15kLuM3k91j3ies_6rDmanfDK_S5aUV2n/view?usp=sharing**

## 🛡️ Introducción
Este documento establece las directrices, políticas de seguridad y marco legal de protección de datos para **TodoStock Mobile**, garantizando la integridad, disponibilidad y confidencialidad de la información de inventario y datos de empleados.

---

## ⚖️ Marco Legal y Cumplimiento Normativo (#TK105)
El sistema cumple estrictamente con las normas confirmadas de ciberseguridad y privacidad:
*   **Ley N° 25.326 de Protección de Datos Personales (Argentina):** Garantía de Derechos ARCO (Acceso, Rectificación, Cancelación y Oposición). Órgano de Control: Agencia de Acceso a la Información Pública (AAIP).
*   **Reglamento General de Protección de Datos (RGPD / GDPR - UE 2016/679):** Principios de *Privacy by Design*, *Privacy by Default* y Minimización de Datos.
*   **Ley N° 24.240 y Resolución SCI N° 272/2020:** Botón de Arrepentimiento / Opción "Darme de baja" y revocación del servicio adaptada a la aplicación móvil.
*   **Ley N° 26.388 (Delitos Informáticos):** Prevención de acceso indebido y alteración de datos.

> 📄 **Documentación legal completa:** Consultar el documento detallado en la Wiki: [Protección de Datos](Proteccion-de-Datos).

---

## 🔐 Políticas Mínimas de Seguridad

### 1. Política de Contraseñas Robustas
Para prevenir ataques de fuerza bruta y asegurar las cuentas de los usuarios:
*   **Longitud mínima:** 9 caracteres.
*   **Complejidad:** Debe incluir letras (mayúsculas/minúsculas), números y al menos un carácter especial.
*   **Validación:** Se implementan validaciones en el cliente (`TextInputLayout`) y en el servidor.
*   **Hashing:** Las contraseñas se almacenan en el backend con algoritmos de hash unidireccional de alta entropía (BCrypt / PBKDF2).

### 2. Control de Sesiones y Permisos
*   **Tokens Temporales:** Las sesiones se gestionan mediante tokens **JWT** (`token_access` y `token_refresh`) de corta duración con posibilidad de refresh transparente.
*   **Gestión por Roles:** La aplicación adapta el menú y las funciones según el rol del usuario (**Administrador** vs **Empleado**).
*   **Cierre de Sesión:** El usuario puede cerrar sesión manualmente desde `MenuPrincipalActivity`, lo que limpia de inmediato las credenciales almacenadas en `SesionManager`.

### 3. Comunicación Segura (SSL/TLS)
*   Toda comunicación entre la aplicación móvil y el servidor backend se realiza exclusivamente a través de **HTTPS**.
*   Se utiliza el protocolo **TLS 1.2 o superior** para cifrar los datos en tránsito, evitando ataques de *Man-in-the-Middle* (MitM).

### 4. Auditoría de Seguridad (#TK51)
*   **Bitácora de Movimientos y Eventos:** Cada ajuste de stock, traslado o baja/arrepentimiento de usuario queda registrado con timestamp, evento e ID de usuario.
*   **Logs de Error:** Los errores críticos se registran en el servidor para detectar intentos de acceso no autorizados.

---

## 🔑 Implementación de JWT
**TodoStock Mobile utiliza JSON Web Tokens (JWT) como mecanismo principal de autenticación.**

### Manejo en Android
*   **Transmisión:** Se inyecta automáticamente en el encabezado `Authorization: Bearer <token>` mediante `AuthInterceptor` en OkHttp/Retrofit.
*   **Almacenamiento:** Gestión de sesión centralizada con `SesionManager` (`SharedPreferences`) para guardar de forma aislada los tokens `token_access` y `token_refresh`, el rol de usuario y los datos del usuario activo.

---

## 🧩 Ofuscación y Protección del Código
*   Se activa **R8/ProGuard** en el modo `release` para renombrar clases y eliminar logs de depuración.

---
> [!CAUTION]
> **Queda terminantemente prohibido** subir archivos de configuración, claves API o secretos de firma al repositorio público.

---

## 🛡️ 8. Auditoría Técnica de Ciberseguridad: Cliente Android vs Backend Django

### 🔒 8.1 Hardening en la Capa Cliente (Android Native)
- **Persistencia Segura de Tokens (`SesionManager`):** Los tokens JWT (`access_token` y `refresh_token`) se almacenan de forma aislada y encriptada en la aplicación móvil, evitando exposición en almacenamiento secundario.
- **Inyección Transparente de Autenticación (`AuthInterceptor`):** Cada llamada a la API REST a través de Retrofit intercepta la petición HTTP e inyecta la cabecera `Authorization: Bearer <token>` (PR #49, PR #50).
- **Tráfico Encriptado SSL/TLS (`network_security_config.xml`):** La comunicación con el backend en Alwaysdata (`https://todostock.alwaysdata.net/api/`) se fuerza exclusivamente sobre HTTPS, rechazando conexiones en texto plano HTTP en compilaciones de producción.

### ⚙️ 8.2 Hardening en la Capa Backend (`Backend/config/settings.py`)
- **Control de Throttling y Rate Limiting:** Protección activa contra ataques de fuerza bruta en `/api/usuarios/login/` mediante Django REST Framework `UserRateThrottle` y `AnonRateThrottle` (auditado en PR #160).
- **Secreción de Claves:** Eliminación total de claves hardcodeadas en el código fuente, utilizando variables de entorno `.env` en el servidor Alwaysdata (cumpliendo la tarea #TK45).
- **Protección CORS y Headers HTTP:** Configuración restringida de `CORS_ALLOWED_ORIGINS` y `ALLOWED_HOSTS` para impedir consumo no autorizado desde orígenes web no permisionados.
