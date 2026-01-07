# 🎫 Ticket System

Sistema de gestión de tickets desarrollado con **Laravel 11**, **Inertia.js** y **Vue 3**.  
Diseñado para la administración, seguimiento y resolución de incidencias de soporte técnico.

Este proyecto está pensado como una base escalable para sistemas empresariales de soporte.

---

## 🧩 Stack Tecnológico

![Laravel](https://img.shields.io/badge/Laravel-11-red)
![PHP](https://img.shields.io/badge/PHP-8.2-blue)
![Vue](https://img.shields.io/badge/Vue-3-green)
![Inertia](https://img.shields.io/badge/Inertia.js-enabled-purple)
![Tailwind](https://img.shields.io/badge/TailwindCSS-3-teal)
![MySQL](https://img.shields.io/badge/MySQL-8-orange)

---

## Funcionalidades actuales

- Autenticación de usuarios (Login / Register)
- Validaciones personalizadas en backend
- Interfaz moderna con Tailwind CSS
- Integración Backend + Frontend mediante Inertia.js
- Arquitectura preparada para:
  - Roles de usuario
  - Gestión de tickets
  - Dashboard administrativo
  - API REST

---

## 📸 Capturas (próximamente)

> Se agregarán imágenes del login y dashboard una vez implementados.

---

## 🛠️ Instalación del proyecto

### 1️⃣ Clonar el repositorio

```bash
git clone https://github.com/MC3Rony/ticket-system
cd ticket-system
```
### 2️⃣ Instalar Dependencias Backend
composer install
### 3️⃣ Instalar dependencias del frontend
```bash
npm install
```
### 4️⃣ Configurar variables de entorno
```bash
cp .env.example .env
php artisan key:generate
```
### 5️⃣ Ejecutar migraciones
```bash
php artisan migrate
```
### 6️⃣ Ejecutar el proyecto en local
```bash
php artisan serve
npm run dev
http://127.0.0.1:8000
```
## 📂 Estructura del proyecto
- app/                → Lógica del backend
- resources/js/       → Frontend (Vue + - - - Inertia)
- routes/             → Rutas del sistema
- database/           → Migraciones y seeders
- public/             → Archivos públicos

## 🔐 Variables de entorno importantes
- DB_DATABASE=
- DB_USERNAME=
- DB_PASSWORD=

## 📈 Estado del proyecto
🟡 En desarrollo

## Próximas funcionalidades

- CRUD de tickets

- Estados y prioridades de tickets

- Roles de usuario (admin / soporte / usuario)

- Dashboard con métricas

- API REST para integración externa

## 🧠 Objetivo del proyecto

Este proyecto forma parte de un portafolio profesional enfocado en:

- Buenas prácticas en Laravel

- Arquitectura limpia

- Separación de responsabilidades

- Escalabilidad real

## 👤 Autor

Rony Isai Duarte Marroquín
Técnico en Sistemas | Desarrollador Laravel

GitHub: https://github.com/MC3Rony

## 📄 Licencia

- Este proyecto se distribuye bajo la licencia MIT.
---