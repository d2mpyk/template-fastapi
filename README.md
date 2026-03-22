# FastAPI OAuth2 Template con Jinja2

Esta es una plantilla robusta para aplicaciones web utilizando **FastAPI**, diseñada para ofrecer una integración completa entre una API RESTful y un frontend renderizado por el servidor (SSR) mediante Jinja2.

La aplicación se centra en la seguridad, la gestión de usuarios y la escalabilidad.

## 🚀 Características Principales

### 🔐 Autenticación y Seguridad
- **OAuth2 & JWT**: Implementación del flujo "Password Bearer". Los tokens se manejan vía Cookies `HttpOnly` para asegurar las vistas HTML.
- **Roles de Usuario**: Sistema de permisos granular (Admin vs User).
- **Verificación de Email**: Flujo de registro seguro que requiere confirmación por correo.
- **Recuperación de Contraseña**: Sistema de tokens seguros para restablecer credenciales olvidadas.
- **Rate Limiting**: Protección contra fuerza bruta en endpoints críticos (Login: 5/min, Creación: 10/hora).
- **Seguridad de Archivos**: Validación estricta de tipo (PNG/JPG) y tamaño (2MB) para fotos de perfil.

### 👥 Gestión de Usuarios
- **Panel de Administración**: Interfaz gráfica para que los administradores gestionen usuarios.
- **Lista de Aprobación**: Sistema de "Whitelist" donde solo los correos aprobados previamente pueden completar el registro.
- **Perfil de Usuario**: Los usuarios pueden actualizar su información y foto de perfil.

### 🛠 Stack Tecnológico
- **Python 3.10+**
- **FastAPI**: Framework web.
- **SQLAlchemy**: ORM para base de datos.
- **Jinja2**: Motor de plantillas HTML.
- **SlowAPI**: Limitador de peticiones.
- **Argon2 (pwdlib)**: Hashing de contraseñas de última generación.

## ⚙️ Configuración e Instalación

### 1. Variables de Entorno
El sistema requiere un archivo de configuración (o variables de entorno) para funcionar. Asegúrate de definir las siguientes variables críticas:

```env
# Seguridad
SECRET_KEY=tu_string_super_secreto
SECRET_KEY_CHECK_MAIL=otro_secreto_para_validacion
SECURITY_PASSWD_SALT=salt_para_tokens
ACCESS_TOKEN_EXPIRE_MINUTES=30

# Admin Inicial (Se crea automáticamente si no existe la DB)
ADMIN=admin@midominio.com
NAME=SuperAdmin

# Configuración de Correo (SMTP)
EMAIL_SERVER=smtp.gmail.com
EMAIL_PORT=465
EMAIL_USER=tu_correo@gmail.com
EMAIL_PASSWD=tu_contraseña_aplicacion
DOMINIO=http://localhost:8000
```

### 2. Instalación de Dependencias
```bash
pip install -r requirements.txt
```

### 3. Ejecución
La aplicación verifica la configuración e inicializa la base de datos al arrancar.

```bash
uvicorn app.main:app --reload
```

## 📂 Estructura del Proyecto

- **`app/main.py`**: Punto de entrada, configuración de middlewares y montaje de rutas.
- **`routers/`**: Lógica de los endpoints (Auth, Users, Dashboard, Media).
- **`models/`**: Definiciones de tablas de base de datos (User, ApprovedUsers).
- **`utils/`**: Funciones auxiliares (Hashing, Email, Configuración, Limiter).
- **`templates/`**: Vistas HTML.
- **`static/`**: Assets (JS, CSS, Imágenes).

## 🛡 Logs
El sistema genera archivos de log locales para auditoría:
- `security.log`: Intentos de login fallidos, accesos denegados, cambios de rol.
- `email_logs.log`: Registro de correos enviados y errores de SMTP.
