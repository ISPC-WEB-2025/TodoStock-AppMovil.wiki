# Plan de Ciberseguridad (Privacy by Design)

Responsable: **Octavio Arnaudo** (#TK31)

## 🛡️ Políticas de Seguridad
El proyecto adopta el estándar de seguridad de Android para proteger datos sensibles de la empresa y empleados.

### 1. Autenticación con JWT (JSON Web Token)
*   Las credenciales nunca viajan en el cuerpo de las peticiones después del login inicial.
*   Se utiliza un interceptor de OkHttp para inyectar automáticamente el header `Authorization: Bearer <token>`.

### 2. Almacenamiento Seguro (#TK05)
*   Se prohíbe el uso de `SharedPreferences` estándar para tokens.
*   **Obligatorio:** Uso de `EncryptedSharedPreferences` de la librería Jetpack Security para cifrar los datos en reposo.

### 3. Gestión de Permisos
*   Los permisos de Cámara (QR) y Almacenamiento (Reportes) se solicitan en tiempo de ejecución solo cuando son estrictamente necesarios.

### 4. Ofuscación de Código
*   Se habilitará R8/ProGuard en la build de producción para dificultar la ingeniería inversa y eliminar logs sensibles.

---
> [!IMPORTANT]
> Ningún desarrollador debe subir el archivo `google-services.json` o claves API al repositorio público.
