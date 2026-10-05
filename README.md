# Laravel SaaS Admin Kit

A Laravel 13 SaaS admin starter kit with authentication, role-based access control (RBAC), permissions, audit logging, profile management, two-factor authentication, RESTful APIs, Redis-backed queues and caching, and a Dockerized production environment.

The project uses a Laravel API backend with a Vue-based frontend, while retaining a hybrid architecture that supports Laravel's web application structure alongside API endpoints authenticated with Laravel Sanctum.

---

![Tests](https://github.com/NFernandez02/Laravel-Saas-Admin-Kit/actions/workflows/tests.yml/badge.svg)

---

## Why I Built This

I built this project as a production-oriented SaaS administration platform to strengthen my experience with Laravel application architecture, authentication and authorization, API development, Vue, database design, background processing, Redis, and containerized deployment.

Rather than building only a basic CRUD application, I wanted to explore how the different parts of a real administrative system fit together. This led me to implement role-based access control, granular permissions, audit logging, profile and avatar management, password management, two-factor authentication, API authentication with Sanctum, Redis-backed queues, scheduled tasks, and separate development and production Docker environments.

The project also gave me practical experience debugging issues that only appeared in a production-like environment, including Docker volume permissions, file uploads, persistent database state, API authentication state, and Nginx/PHP-FPM integration.

### Engineering Lessons

- Production containers can expose filesystem permission problems that do not appear when running Artisan commands manually.
- Persistent Docker volumes can preserve state across configuration changes and require deliberate data management.
- Frontend API configuration needs to account for both local development and production routing.
- Authentication issues can sometimes originate from stale client-side state rather than the authentication implementation itself.
- Debugging the actual HTTP request and response is often more useful than testing the underlying service in isolation.
- Production deployment requires considering the interaction between the application, database, cache, queues, scheduler, filesystem, and reverse proxy rather than treating them as isolated components.

## Features

### Authentication & Security

- Laravel Sanctum authentication
- Login and logout
- Two-factor authentication (2FA)
- TOTP-based 2FA setup and verification
- 2FA enable/disable management
- Password change functionality
- Policy-based authorization
- Permission-based middleware
- API rate limiting
- Form Request validation

### User Management

- User CRUD operations
- Role assignment
- Profile management
- Name and email management
- Bio management
- Avatar upload and serving
- Password management
- Search and pagination

### Roles & Permissions

- Role management
- Permission management
- Many-to-many role-permission relationships
- User-role relationships
- Permission-based route authorization
- Policy-based authorization
- Admin-only route grouping

### Audit Logging

- Automatic audit log generation
- Create, update, and delete activity tracking
- User activity history
- Audit log management interface
- Queue-based audit log processing

### API Features

- Versioned RESTful API
- Laravel Sanctum authentication
- API Resources
- Form Request validation
- Route Model Binding
- Pagination and search
- Consistent JSON responses
- Authorization through middleware and policies

### Performance & Background Processing

- Redis caching
- Event-driven cache invalidation
- Laravel Events & Listeners
- Redis-backed queues
- Dedicated queue worker
- Scheduled task execution
- Dedicated scheduler container
- Eager loading for optimized database queries

### Infrastructure & Deployment

- Docker development environment
- Docker production environment
- Nginx reverse proxy
- PHP-FPM
- MySQL
- Redis
- Dedicated queue worker
- Dedicated scheduler
- Shared persistent storage volume
- Production frontend build using Vite

### Quality Assurance

- Feature tests
- PHPStan static analysis
- Laravel Pint code formatting
- GitHub Actions CI

---

## Screenshots

### User Dashboard

![User Dashboard](docs/screenshots/UserDashboard.png)

### Profile & Two-factor Authentication

![Profile and 2FA](docs/screenshots/ProfileSettings.png)

### Admin Dashboard

![Admin Dashboard](docs/screenshots/AdminDashboard.png)

### User Management

![User Management](docs/screenshots/UserManagement.png)

### Roles Management

![Roles Management](docs/screenshots/RoleManagement.png)

### Permission Management

![Permission Management](docs/screenshots/PermissionManagement.png)

### Audit Logs

![Audit Logs](docs/screenshots/AuditLogs.png)

> Screenshots represent the current application interface and may change as the project evolves.

---

## Tech Stack

### Backend

- Laravel 13
- PHP 8.4
- MySQL 8.4
- Laravel Sanctum
- Redis 8

### Frontend

- Vue 3
- Vite
- Tailwind CSS
- Pinia
- Vue Router
- Axios

### Infrastructure

- Docker
- Docker Compose
- Nginx
- PHP-FPM
- Redis

### Development & CI

- PHPUnit / Laravel Feature Tests
- PHPStan
- Laravel Pint
- GitHub Actions

---

## Architecture 

The project separates application responsibilities between controllers, Form Requests, services, resources, models, events, listeners, and background jobs.

```text
Browser
   │
   ▼
Nginx
   │
   ├── Vue Frontend
   │
   └── /api/*
          │
          ▼
      Laravel API
          │
          ├── Controllers
          ├── Form Requests
          ├── Policies
          ├── Services
          ├── API Resources
          ├── Eloquent Models
          ├── Events / Listeners
          └── Queue Jobs
                 │
                 ▼
              Redis
```

### Application Architecture

- MVC structure
- Service Layer pattern for business logic
- Form Requests for validation
- API Resources for response transformation
- Route Model Binding
- Eloquent relationships
- Eager loading 
- Events and Listeners
- Queue Jobs

### Authorization

Authorization is handled through multiple layers:


```text
Authenticated User
       │
       ▼
Sanctum
       │
       ▼
Route Middleware
       │
       ▼
Permission Checks
       │
       ▼
Policies
       │
       ▼
Controller / Service
```

This allows authentication, role-based permissions, and resource-level authorization to remain separated.

---

## Production Architecture

The production Docker environment consists of multiple dedicated services:

```text
                    Browser
                       │
                       ▼
                  Nginx :80
                  /          \
                 /            \
          Vue Frontend       /api/*
                                │
                                ▼
                           PHP-FPM
                           Laravel
                           /    \
                          /      \
                       MySQL    Redis
                                  │
                         ┌────────┴────────┐
                         ▼                 ▼
                    Queue Worker       Scheduler
```

Persistent application storage is shared between the Laravel application, queue worker, scheduler, and Nginx containers.

---

## Installation

### Requirements

For local development:

- PHP 8.4+
- Composer
- Node.js and npm
- MySQL 8+
- Redis 8+

Docker users do not need to install MySQL or Redis separately because they are included in the Docker environment.

---

### Local Development Setup

Clone the repository:

```bash
git clone https://github.com/NFernandez02/Laravel-Saas-Admin-Kit

cd laravel-saas-admin-kit
```

Install PHP dependencies:

```bash
composer install
```

Create the environment file:

```bash
cp .env.example .env
```

Generate the application key:

```bash
php artisan key:generate
```

Install frontend dependencies:

```bash
npm install
```

Create the storage link:

```bash
php artisan storage:link
```

Run migrations and seed the database:

```bash
php artisan migrate --seed
```

Start Laravel backend:

```bash
php artisan serve
```

Start the frontend development server in a separate terminal:

```bash
npm run dev
```

The development servers will be available at:

```text
Vue frontend: http://localhost:5173 
Laravel API: http://localhost:8000
```

The Vue development server proxies API requests to the Laravel backend.

### Docker Development 

Copy environment file:

```bash
cp .env.example .env
```

Build and start the development environment:

```bash
docker compose up --build
```

If dependencies have not already been installed:

```bash
docker compose exec app composer install
```

Generate the application key:

```bash
docker compose exec app php artisan key:generate
```

Run migrations and seeders:

```bash
docker compose exec app php artisan migrate --seed
```

The development stack includes:

- Laravel application
- MySQL
- Redis
- Nginx
- Queue worker
- Scheduler

--- 

### Docker Production Deployment

Copy environment production file

```bash
cp .env.production.example .env.production
```

Configure the required production values:

```text
APP_KEY
APP_URL
MYSQL_ROOT_PASSWORD
DB_PASSWORD
```

Build and start the production environment:

```bash
docker compose --env-file .env.production -f docker-compose.prod.yml up --build -d
```

Run database migrations:

```bash
docker compose --env-file .env.production -f docker-compose.prod.yml exec app php artisan migrate --force
```

Create the storage link:

```bash
docker compose --env-file .env.production -f docker-compose.prod.yml exec app php artisan storage:link
```

Verify running services:

```bash
docker compose --env-file .env.production -f docker-compose.prod.yml ps
```

The production stack includes:

- Nginx
- PHP-FPM
- Laravel
- MySQL
- Redis
- Queue worker
- Scheduler

### View Logs

```bash
docker compose --env-file .env.production -f docker-compose.prod.yml logs -f
```

### Optional Demo Data

```bash
docker compose --env-file .env.production -f docker-compose.prod.yml exec app php artisan db:seed
```

Only run the seeders if you want demo users, roles, permissions, and sample data.

### Stop the Application

```bash
docker compose --env-file .env.production -f docker-compose.prod.yml down
```

### Remove Containers and Persistent Data

```bash
docker compose --env-file .env.production -f docker-compose.prod.yml down -v
```

> The `-v` option removes persistent Docker volumes, including the MySQL database and application storage.

## Demo Credentials

### Admin Account

Email:

```text
admin@example.com
```

Password:

```text
password
```

> Change demo credentials before deploying the application to a real production environment.

---

## API Overview

Full API documentation is available in:

```text
docs/api.md
```

The API documentation covers:

- Authentication
- Users
- Roles
- Permissions
- Profile management
- Password management
- Two-factor authentication
- Audit logging
- Pagination
- Search
- Authorization behavior

---

## Development & Testing

Run the test suite:

```bash
php artisan test
```

Run PHPStan:

```bash
vendor/bin/phpstan analyse
```

Run Laravel Pint:

```bash
vendor/bin/pint
```

The project also includes a GitHub Actions workflow that runs automated checks against changes pushed to the repository.

---

## Project Structure

```text
Laravel-Saas-Admin-Kit/
├── app/
│   ├── Http/
│   ├── Jobs/
│   ├── Models/
│   ├── Policies/
│   └── Services/
├── config/
├── database/
├── docs/
├── frontend/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
├── docker/
│   ├── nginx/
│   └── php/
├── public/
├── resources/
├── routes/
├── docker-compose.yml
├── docker-compose.prod.yml
└── README.md
```

---

## Future Improvements

Potential future improvements include:

- Email verification
- OAuth authentication
- Multi-tenancy support
- Activity analytics dashboard
- Advanced permission inheritance
- Additional authentication providers
- Expanded automated test coverage
- Production monitoring and observability

---

## License

MIT License
