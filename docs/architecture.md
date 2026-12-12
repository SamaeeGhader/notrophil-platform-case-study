# Architecture

## Architectural style

The platform is best described as a **Modular Monolith with legacy components**. Modules run within one Laravel application, while newer business areas are separated by domain-oriented boundaries. Modernization has been incremental rather than a full rewrite.

## High-level flow

```text
Users and Operators
        |
Presentation: Blade / JavaScript / jQuery / Axios
        |                         |
Laravel Web and API          NuxtJS tools
        |                    embedded in WordPress
Routes and Middleware
        |
Controllers and Form Requests
        |
Application and Domain Services
        |
Actions / Repositories / Contracts / Integrations
        |
Eloquent Models and Query Builder
        |
MySQL / PostgreSQL / Redis / File Storage
        |
WordPress / SMS / VoIP / BigBlueButton / Payments
```

## Module organization

Newer modules use structures adapted to their domain and complexity, including `Domain`, `DTOs`, `Enums`, `Contracts`, `Http`, `Infrastructure`, `Integrations`, `Jobs`, `Models`, `Policies`, `Repositories`, `Routes`, `Services`, `Support`, `Tests`, and module-specific migrations. Not every module contains every directory.

## Backend

- PHP
- Laravel Framework 8.83.27
- Passport 10.4.2
- Sanctum 2.15.1
- Telescope 5.1.1
- Eloquent ORM, Queue, Scheduler, Events, Listeners, Policies and Gates
- Guzzle 7.8.0
- PHPUnit 9.6.13
- Swagger/OpenAPI tooling and SOAP integrations

## Frontend

- Laravel Blade
- JavaScript, jQuery 3.6, Axios 0.21
- Bootstrap 4.6 and Sass/SCSS
- Laravel Mix 6.0.6 and Webpack
- NuxtJS for separate tools embedded in WordPress

## Data and infrastructure

- MySQL as the primary data store
- PostgreSQL for selected auxiliary workflows
- Redis for caching, locks, and queues
- Laravel file storage
- Multiple database connections for the main platform and legacy systems
- Docker, PHP 8.1 FPM, Supervisor, cron, Composer, npm and Git

## API and integrations

The main API uses the `/api/v1` prefix. The application includes web routes, JSON APIs, public and administrative endpoints, operator endpoints, webhooks, and internal integration endpoints.

Integrations include WordPress, Mediana and Kavenegar SMS, BigBlueButton, VoIP, payment services, Excel import/export, HTTP APIs, webhooks, and legacy databases.

## Qualification

The application contains both legacy and modularized areas. Architecture and code organization are therefore not uniform throughout the codebase. This document describes the current direction and documented patterns; it does not claim that every legacy component has been fully migrated.
