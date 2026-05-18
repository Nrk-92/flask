# Práctica Flask: Gestión de Usuarios (Edición WoW)

Este proyecto es una aplicación web básica desarrollada en **Flask** que se conecta a una base de datos **MySQL** local para registrar usuarios y consultar sus datos. La interfaz visual ha sido personalizada con una temática inspirada en **World of Warcraft (WoW)**.

---

##  Estructura del Proyecto

Para que la aplicación funcione correctamente con las plantillas que hemos diseñado, asegúrate de tener distribuidos tus archivos exactamente de esta forma dentro de tu carpeta del proyecto:

flask_manual/
│   app.py
└───templates/
        base.html
        footer.html
        home.html

---

##  Configuración e Instalación

### 1. Base de Datos (MySQL)
Antes de arrancar el servidor, abre **MySQL Workbench** (o phpMyAdmin) con tu servidor local encendido (XAMPP / WampServer) y ejecuta el siguiente script SQL para preparar la base de datos `testddbb` y la tabla `usuario`:

CREATE DATABASE testddbb;
USE testddbb;

CREATE TABLE usuario (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL
);

### 2. Entorno Virtual y Dependencias
Abre tu terminal dentro de la raíz de la carpeta `flask_manual` y sigue estos pasos:

1. Activar el entorno virtual (Venv):
   * En Windows:
     .\venv\Scripts\activate

2. Instalar los paquetes de Python necesarios:
   pip install Flask pymysql cryptography

*(Nota: Añadimos `cryptography` para que el conector `pymysql` no tenga problemas al autenticarse con los métodos de seguridad modernos `caching_sha256_password` de MySQL).*

---

##  Cómo Ejecutar la Aplicación

Para encender tu servidor local de desarrollo de Flask, ejecuta el siguiente comando en la terminal con el entorno virtual activo:

flask run

Una vez que la terminal indique que está corriendo en el puerto 5000, abre tu navegador web preferido e ingresa a la siguiente dirección:

 http://127.0.0.1:5000/

---

##  Rutas Disponibles en el Servidor (`app.py`)

* **`GET /`**: Carga la página principal (`home.html`) mostrando el formulario interactivo tipo "Pergamino de Misión" para que los héroes de Azeroth se registren.
* **`POST /usuarios`**: Procesa la información enviada por el formulario, guarda al usuario en la base de datos MySQL mediante sentencias preparadas e inserta el registro de manera persistente.
* **`GET /usuarios`**: Devuelve una lista completa con todos los usuarios almacenados en la tabla en un formato nativo estructurado JSON.
* **`GET /usuarios/<int:user_id>`**: Busca un usuario específico usando su ID en la URL y muestra sus datos en JSON (o devuelve un error 404 si el personaje no existe).
* **`GET /db`**: Ruta de prueba técnica para verificar si la conexión con la base de datos se realiza con éxito.

---

##  Información del Autor
* **Curso:** 1º Desarrollo de Aplicaciones Web (DAW)
* **Asignatura:** Bases de Datos / Entornos de Desarrollo
* **Centro:** Monlau Centro de Estudios