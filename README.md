# Laravel Chat App – MVC + MySQL

> **🐘 Backend** — Laravel web app with user authentication and a chat feature backed by MySQL.

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=white)

## Features

- Register / login (`AuthController`, `Authenticate` middleware)
- Chat page (`ChatController`, `chat.blade.php`, `chat.js`)
- `messages` table migration and `Message` model
- Classic Laravel MVC: models, controllers, Blade views

## Run

```bash
composer install
cp .env.example .env
php artisan key:generate
# set DB_* in .env
php artisan migrate
php artisan serve
```

---

<sub>Made by **Natanael Pardede** · [Portfolio](https://porto-natanael.vercel.app) · [GitHub](https://github.com/naelpardd09)</sub>
