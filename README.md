# Cosmetología Aixa API (PHP)

REST API in plain PHP and MySQL that serves the service catalog, admin users and the contact form for the Cosmetología Aixa landing page.

**Category:** Work · Freelance client project (back end for the Cosmetología Aixa website)
**Status:** Completed
**Stack:** PHP · MySQL (mysqli) · PHPMailer · Composer

## Features

- Services catalog CRUD (`services`): list all, filter by id, name and/or category, create, update and delete, with input validation
- Seed data for facial, body, massage and other treatment categories (`services0.sql`)
- Admin users (`login`): register with hashed passwords, log in, update profile, change password, delete and list users (passwords are stripped from responses)
- Contact form email sent through SMTP with PHPMailer (`POST` to the services endpoint with `email` in the path)
- Service images served from `uploads/`
- JSON responses with CORS enabled

## Getting started

Prerequisites: PHP with the mysqli extension, MySQL/MariaDB and an Apache-style local server (XAMPP, MAMP or similar).

1. Copy the project into your web root (the seed data points image URLs to `http://localhost/apiAixa/uploads/`).
2. Create a database named `cosmetologia` and load the schema and seed data (first replace `CHANGE_ME` in the admin seed of `users.sql` with a bcrypt hash of your admin password):
   ```bash
   mysql -u <user> -p -e "CREATE DATABASE cosmetologia"
   mysql -u <user> -p < users.sql
   mysql -u <user> -p < services0.sql
   ```
3. Set the database connection in the constructors of `servicesModel.php` and `loginModel.php`. The contact form reads the Gmail SMTP account from the environment variables `SMTP_USER` and `SMTP_PASS` (e.g. `SetEnv` in Apache).
4. Install dependencies (PHPMailer is also vendored in `vendor/`):
   ```bash
   composer install
   ```

`index.php` routes requests by the third URL path segment: `.../services` goes to `servicesController.php` and `.../login` to `loginController.php`.

## Project structure

```
index.php              Router
servicesController.php Services and contact email endpoints
servicesModel.php      Services queries and PHPMailer
loginController.php    Users and login endpoints
loginModel.php         Users queries
services0.sql          services table and seed data
users.sql              users table
uploads/               Service images
```

## Credits

Team project. Original repository: [Scurvybelt/ApiCosmetologiaAixa](https://github.com/Scurvybelt/ApiCosmetologiaAixa).
