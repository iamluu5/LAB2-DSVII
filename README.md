# Laboratorio #2 - Sistema de Autenticación con Laravel

## Información del Estudiante

* **Nombre:** Luisa de Gracia
* **Curso:** Desarrollo de Software VII
* **Instructor:** Ing. Irina Fong
* **Fecha de realización:** Jueves 6 de Abril 2026

---

# Descripción General

En este laboratorio se desarrolló un sistema de autenticación (registro e inicio de sesión) utilizando Laravel.
El proyecto se basa en la arquitectura **MVC (Modelo - Vista - Controlador)**, permitiendo una correcta organización del código y separación de responsabilidades.

---

# 🎯 Objetivos

* Implementar un sistema de login funcional.
* Aplicar el patrón MVC en Laravel.
* Configurar correctamente el entorno de desarrollo.
* Comprender el uso de migraciones y base de datos.

---

# Estructura del Proyecto (MVC)

Laravel organiza el proyecto de la siguiente manera:

### 🔹 Modelos (Models)

Gestionan la lógica de datos y la interacción con la base de datos.

### 🔹 Vistas (Views)

Encargadas de mostrar la interfaz al usuario (Blade templates).

### 🔹 Controladores (Controllers)

Procesan la lógica y conectan modelos con vistas.

### 🔹 Rutas (Routes)

Definen los endpoints de acceso del sistema.

---

# Requisitos del Entorno

Para ejecutar el proyecto se requiere:

* PHP 8.1 o superior
* Composer
* Laravel
* XAMPP / WAMP / Laragon
* MySQL o MariaDB
* Node.js y npm
* Visual Studio Code

---

# Proceso de Instalación

## 1 Crear proyecto Laravel

```bash id="zpjh0f"
composer create-project laravel/laravel proyectoLaravel
```

---

## 2️ Configurar variables de entorno

Editar el archivo `.env`:

```env id="yqxxf4"
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laboratoriolaravel1
DB_USERNAME=root
DB_PASSWORD=
```

---

## 3️ Crear base de datos

Desde phpMyAdmin:

* Crear base de datos con el nombre:

```
laboratoriolaravel1
```

---

## 4️ Ejecutar migraciones

```bash id="j8cw3i"
php artisan migrate
```

---

# Implementación de Autenticación (Breeze)

Se utilizó Laravel Breeze para generar el sistema de login:

```bash id="7y7gq2"
composer require laravel/breeze --dev
php artisan breeze:install
npm install
npm run dev
php artisan migrate
```

---

# Base de Datos

Laravel gestiona la base de datos mediante migraciones.

Tablas generadas automáticamente:

* `users`
* `migrations`
* `sessions`

Comando utilizado:

```bash id="qaqhzr"
php artisan migrate
```

---

# Ejecución del Proyecto

```bash id="k1bqmc"
php artisan serve
```

Abrir en navegador:

```
http://127.0.0.1:8000
```

---

# Problemas Encontrados y Soluciones

## Error de conexión a MySQL

**Causa:** MySQL no estaba activo o mal configurado
**Solución:** Activar MySQL y revisar `.env`

---

## Tabla `sessions` no encontrada

**Solución:**

```bash id="b2tqyh"
php artisan session:table
php artisan migrate
```

---

## Error en migraciones (tabla corrupta)

**Solución:**

* Eliminar la base de datos
* Crear nuevamente
* Ejecutar migraciones

---

## Error "directory not empty"

**Solución:**

* Detener MySQL
* Eliminar carpeta manualmente en el sistema

---

## Error de dependencias (Vite)

**Solución:**

```bash id="43c5l7"
npm install
npm run dev
```

---

## Error de ViteManifestNotFound

**Solución:**

```bash id="tf0e2u"
npm run build
```

---

## Error de archivo bootstrap.js faltante

**Solución:**

* Crear archivo o eliminar importación

---

# Referencias

* https://laravel.com/docs
* https://getcomposer.org/
* https://www.php.net/

---

# Fecha de Ejecución

Jueves 6 de Abril 2026

---

# 🧾 Información Final

Este laboratorio ha sido desarrollado por la estudiante de la Universidad Tecnológica de Panamá:

* **Nombre:** Luisa de Gracia
* **Correo:** (colocar correo)
* **Curso:** Desarrollo de Software VII
* **Instructor:** Ing. Irina Fong

---