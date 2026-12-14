# Graduation — Property & Reservation Platform

A Laravel-based backend for a property and reservation platform. The project is structured around business workflows such as property management, reservations, offers, reviews, financial transactions, and account access.

## Why this project matters

This project demonstrates how to model a multi-domain business application rather than a simple CRUD demo. It separates responsibilities across controllers, services, repositories, policies, models, validation rules, and API routes.

## Capabilities represented

- Authentication and role-aware access flows
- Property, unit, category, location, and feature management
- Reservation workflows and reservation status handling
- Offers, coupons, and price-related business rules
- Business and unit reviews
- Financial transaction workflows
- File and image handling
- Payment integration through MyFatoorah
- API endpoints for application clients

## Technology

- PHP and Laravel
- Laravel Sanctum and JWT authentication packages
- MySQL-compatible database workflow
- Blade and JavaScript frontend assets
- Service, repository, policy, and validation layers

## Project structure

- `app/Http/Controllers` — HTTP and API entry points
- `app/Services` — application and business logic
- `app/Repositories` — persistence-oriented abstractions
- `app/Models` — domain entities
- `app/Policies` and `app/Rules` — access control and validation
- `routes/api.php` and `routes/apis` — API routes

## Local setup

1. Install PHP, Composer, and a MySQL-compatible database.
2. Copy `.env.example` to `.env` and configure the database credentials.
3. Run `composer install`.
4. Run `php artisan key:generate`.
5. Run `php artisan migrate`.
6. Start the application with `php artisan serve`.

Review the code and route definitions for the current feature set and environment-specific configuration before deploying.
