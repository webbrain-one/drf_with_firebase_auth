

# API de Django REST Framework para Gestión de Usuarios

Este proyecto de Django proporciona una API RESTful para la gestión de usuarios, integrando la autenticación de Firebase y ofreciendo endpoints para crear, iniciar sesión, recuperar, actualizar y eliminar cuentas de usuario, además de manejar el envío de correos electrónicos y enlaces de restablecimiento de contraseña utilizando Celery como tarea en segundo plano.

## Tabla de Contenidos

- [Instalación](#installation)
- [Ejecutar Celery](#running-celery)
- [Endpoints](#endpoints)
  - [1. Crear un Nuevo Usuario](#1-create-a-new-user)
  - [2. Iniciar Sesión como Usuario Existente](#2-login-an-existing-user)
  - [3. Recuperar, Actualizar o Eliminar un Usuario Existente](#3-retrieve-update-or-delete-an-existing-user)
  - [4. Actualizar la Dirección de Correo Electrónico de un Usuario Existente](#4-update-an-existing-users-email-address)
  - [5. Restablecer la Contraseña de un Usuario Existente](#5-reset-an-existing-users-password)

## Instalación

1. Clona el repositorio:

    ```bash
    git clone https://github.com/Abiorh001/drf_with_firebase_auth.git
    cd your-repository
    ```

2. Instala los paquetes requeridos:

    ```bash
    pip install -r requirements.txt
    ```

3. Aplica las migraciones:

    ```bash
    python manage.py migrate
    ```

4. Ejecuta el servidor de desarrollo:

    ```bash
    python manage.py runserver
    ```

## Ejecutar Celery

Para manejar tareas asíncronas, se utiliza Celery. Abre una nueva ventana de terminal y ejecuta los siguientes comandos:

1. Inicia Celery:

    ```bash
    python3 -m celery -A drf_with_firebase worker -l info 
    ```


## Endpoints

### 1. Crear un Nuevo Usuario

- **URL:** `auth/sign-up/`
- **Método:** `POST`
- **Descripción:** Crea un nuevo usuario proporcionando los campos requeridos.
- **Cuerpo de la solicitud:**
  - `email` (string): Dirección de correo electrónico del usuario.
  - `password` (string): Contraseña del usuario.
  - `first_name` (string): Primer nombre del usuario.
  - `last_name` (string): Apellido del usuario.
- **Respuesta:**
  - Estado 201: Usuario creado exitosamente.
  - Estado 400: Fallo al crear el usuario.

### 2. Iniciar Sesión como Usuario Existente

- **URL:** `auth/sign-in/`
- **Método:** `POST`
- **Descripción:** Inicia sesión con un usuario existente proporcionando el correo electrónico y la contraseña.
- **Cuerpo de la solicitud:**
  - `email` (string): Dirección de correo electrónico del usuario.
  - `password` (string): Contraseña del usuario.
- **Respuesta:**
  - Estado 200: Inicio de sesión exitoso.
  - Estado 404: El usuario no existe.

### 3. Recuperar, Actualizar o Eliminar un Usuario Existente

- **URL:** `<pk>/`
- **Métodos:**
  - `GET`: Recuperar detalles de un usuario existente.
  - `PATCH`: Actualizar la información de un usuario existente.
  - `DELETE`: Eliminar un usuario existente.
- **Descripción:** Realiza operaciones en un usuario existente basándose en su clave principal.
- **Respuesta:**
  - Estado 200: Usuario recuperado/actualizado exitosamente.
  - Estado 404: El usuario no existe.

### 4. Actualizar la Dirección de Correo Electrónico de un Usuario Existente

- **URL:** `auth/update-email-address/`
- **Método:** `PATCH`
- **Descripción:** Actualiza la dirección de correo electrónico de un usuario existente en Firebase y en la base de datos.
- **Cuerpo de la solicitud:**
  - `email` (string): Nueva dirección de correo electrónico.
  - `firebase_uid` (string): UID de Firebase del usuario.
- **Respuesta:**
  - Estado 200: Correo electrónico del usuario actualizado exitosamente.
  - Estado 400: Se requiere el nuevo correo electrónico y el UID de Firebase.
  - Estado 404: El usuario no existe.

### 5. Restablecer la Contraseña de un Usuario Existente

- **URL:** `auth/reset-password/`
- **Método:** `GET`
- **Descripción:** Restablece la contraseña de un usuario existente proporcionando la dirección de correo electrónico.
- **Parámetro de consulta:**
  - `email` (string): Dirección de correo electrónico del usuario.
- **Respuesta:**
  - Estado 200: Enlace de restablecimiento de contraseña enviado exitosamente.
  - Estado 404: El usuario no existe.
