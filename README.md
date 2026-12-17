# Todo Project

The example code for AI Material: a small Laravel 12 to-do list app (a Blade page plus a JSON API for tasks) used as a sample project in SDPM-lab's AI course material.

> Status: last updated on 2025-09-06 (the commit that added task search). It is example code and is not actively maintained.

## Tech Stack

- **Backend**: Laravel 12 (PHP)
- **Database**: MySQL 8.0 (run with Docker Compose)
- **Containerization**: Docker
- **Frontend**: Blade templating engine; Vite and Tailwind CSS 4 are set up through `laravel-vite-plugin`

## System Requirements

- PHP 8.2+ (`composer.json` requires `^8.2`)
- Composer
- Node.js and npm (`composer run dev` also starts Vite)
- Docker & Docker Compose

## Getting Started

1. **Copy environment configuration**
   ```bash
   cp .env.example .env
   ```
   The `DB_*` values in `.env.example` already match the MySQL container defined in `docker-compose.yml`.

2. **Start Docker containers**
   ```bash
   docker compose up
   ```
   This starts a single `mysql:8.0` container on port `3306`. The scripts in `docker/mysql/init/` create the `laravel` database and user, and `docker/mysql/conf.d/my.cnf` is mounted as extra MySQL configuration.

3. **PHP env install** (only if you don't have PHP yet; this installer is for macOS)
   ```bash
   /bin/bash -c "$(curl -fsSL https://php.new/install/mac/8.4)"
   ```

4. **Install dependencies**
   ```bash
   composer install
   npm install
   ```

5. **Run database migrations**
   ```bash
   php artisan migrate
   ```

6. **Start development server**
   ```bash
   composer run dev
   ```
   This runs `php artisan serve`, `php artisan queue:listen`, `php artisan pail` and `npm run dev` together.

7. **Open browser and visit**
   ```
   http://127.0.0.1:8000/todo
   ```

## Features

The `/todo` page (`resources/views/todo.blade.php`) lets you add, update, delete and search tasks. It talks to the API below with `fetch`.

### Task model

Table `tasks` (`database/migrations/2025_09_03_140647_create_tasks_table.php`):

| Field | Type | Notes |
|---|---|---|
| `title` | string | required, max 255 |
| `description` | text | optional |
| `status` | enum | `pending` (default), `in_progress`, `completed` |
| `priority` | integer | `1` low (default), `2` medium, `3` high |
| `due_date` | date | optional |

### API

Routes are in `routes/api.php` and handled by `App\Http\Controllers\TaskController`. All responses are JSON with a `success` flag; messages are in Traditional Chinese.

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/tasks` | List all tasks, newest first |
| `POST` | `/api/tasks` | Create a task (validation errors return `422`) |
| `GET` | `/api/tasks/{id}` | Show one task (`404` if not found) |
| `PUT` / `PATCH` | `/api/tasks/{id}` | Update a task |
| `DELETE` | `/api/tasks/{id}` | Delete a task |
| `GET` | `/api/tasks/search?query=...` | Search tasks whose title contains `query` |

Note: `tasks/search` is registered after `Route::apiResource('tasks', ...)`, so as the routes stand, `GET /api/tasks/search` is matched by the `show` route first and returns "task not found". Registering the search route before the resource route makes it reachable.

### Web routes

`routes/web.php` defines `/` (Laravel welcome page) and `/todo`. It also defines `/todo/note`, but there is no `note` view in `resources/views/`, so that page currently fails.

## Project Layout

```
app/Http/Controllers/TaskController.php   # Task CRUD + search API
app/Models/Task.php                       # Task model (status/priority text helpers)
database/migrations/                      # users, cache, jobs, tasks tables
resources/views/todo.blade.php            # To-do page
routes/api.php, routes/web.php            # Routes
docker-compose.yml, docker/mysql/         # MySQL container and init scripts
tests/                                    # Laravel's default example tests
```

## Tests

```bash
composer test
```

Only Laravel's default example tests are included.

## License

`composer.json` declares the MIT license (inherited from the Laravel skeleton). There is no separate LICENSE file in this repository.
