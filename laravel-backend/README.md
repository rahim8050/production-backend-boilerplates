# Laravel Backend Boilerplate

This repository contains a minimal, production-ready Laravel 10 backend scaffold including:

- PHP 8.1+, Laravel 10  
- Environment-based configuration with `.env`  
- Code style checks with Pint  
- Static analysis with PHPStan and Larastan  
- Unit testing with PHPUnit  
- GitHub Actions CI pipeline  
- Pre-commit hooks for code quality enforcement

---

## Setup

1. Install PHP 8.1+ and Composer

2. Copy `.env.example` to `.env` and configure database and app settings

3. Install dependencies:

   ```bash
   composer install
   ```

4. Generate application key:

   ```bash
   php artisan key:generate
   ```

5. Run migrations:

   ```bash
   php artisan migrate
   ```

6. Run the local server:

   ```bash
   php artisan serve
   ```

---

## Commands

- Code style check: `vendor/bin/pint --test`  
- Static analysis: `vendor/bin/phpstan analyse`  
- Laravel static analysis: `vendor/bin/phpstan analyse --configuration=phpstan.neon`  
- Unit tests: `vendor/bin/phpunit`
