# Videoflix Backend (`be_videoflix`)

Backend service for Videoflix, a video streaming platform. Built with Django and Django REST Framework. Handles user authentication, video management, and serves data to the frontend.

---

## Table of Contents

- [Videoflix Backend (`be_videoflix`)](#videoflix-backend-be_videoflix)
  - [Table of Contents](#table-of-contents)
  - [Project Introduction](#project-introduction)
  - [Frontend Application](#frontend-application)
  - [Setup \& Installation](#setup--installation)
    - [1. Clone the repository](#1-clone-the-repository)
    - [2. Configure environment variables](#2-configure-environment-variables)
    - [3. Build and start the services](#3-build-and-start-the-services)
    - [4. Database migrations](#4-database-migrations)
  - [Environment Variables (.env / .env.prod)](#environment-variables-env--envprod)
  - [Docker Setup](#docker-setup)
  - [Security](#security)
  - [Data Models](#data-models)
    - [User Management (`app_users.models`)](#user-management-app_usersmodels)
    - [Video Management (`app_videos.models`)](#video-management-app_videosmodels)
  - [Running the Project](#running-the-project)
    - [Admin Access](#admin-access)
  - [Testing](#testing)
  - [CI/CD \& Deployment](#cicd--deployment)
    - [Branches](#branches)
    - [GitHub Actions: Automated Testing \& Production Deployment](#github-actions-automated-testing--production-deployment)
      - [Production Deploy Setup](#production-deploy-setup)
  - [Troubleshooting](#troubleshooting)
  - [Project Structure](#project-structure)
  - [API Endpoints](#api-endpoints)
    - [User Endpoints](#user-endpoints)
    - [Video Endpoints](#video-endpoints)
    - [Auth \& Miscellaneous](#auth--miscellaneous)

---

## Project Introduction

Videoflix is a video streaming platform. This repository contains the backend service for Videoflix, built with Django and Django REST Framework. It handles user authentication, video management, video conversion to HLS (via a Redis Queue worker), and serves data to the frontend application.

## Frontend Application

The frontend repository can be found here: [https://github.com/BigOzzyOz/videoflix](https://github.com/BigOzzyOz/videoflix)

## Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/BigOzzyOz/be_videoflix.git
cd be_videoflix
```

### 2. Configure environment variables

Copy `.example.env` to `.env` for local development:

```bash
cp .example.env .env
```

Or for production:

```bash
cp .example.prod.env .env.prod
chmod 600 .env.prod
```

Then replace every `change-me` value (see [Environment Variables](#environment-variables-env--envprod)).

### 3. Build and start the services

For development:

```bash
docker compose up --build
```

For production:

```bash
docker compose -f docker-compose.prod.yml up -d --build
```

### 4. Database migrations

Apply the migrations:

```bash
docker compose exec web python manage.py migrate
```

Create new migrations only in development (`python manage.py makemigrations`) and commit them. Production only runs `migrate`.

---

## Environment Variables (.env / .env.prod)

Environment variables are required for running the project. Example files are provided as `.example.env` (development) and `.example.prod.env` (production). **Do not put real values** into the example files. Copy them to `.env` or `.env.prod` (both gitignored) and edit those copies.

**Important variables:**

- `SECRET_KEY`: Django secret key. Long, random and unique per environment.
- `DEBUG`: `True` for development, `False` for production.
- `ALLOWED_HOSTS`: Comma-separated list of allowed hosts. In production only the public domain(s).
- `CSRF_TRUSTED_ORIGINS`: Origins allowed to send POST requests, e.g. for the admin (`https://yourserver.com`).
- `DATABASE_URL`: Database connection used by Django. Must match `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT` and `POSTGRES_DB`. Without it Django falls back to SQLite.
- `POSTGRES_*`: Used by the Postgres container to create the database on first start. Changing them later does not change an existing database.
- `REDIS_PASSWORD`: Password for Redis (production). Redis refuses all commands without it.
- `RQ_URL`: Redis URL for the worker queue. In production it contains the Redis password: `redis://:<REDIS_PASSWORD>@redis:6379/0`.
- `EMAIL_*`, `DEFAULT_FROM_EMAIL`: SMTP configuration. Development uses MailHog.
- `FORCE_SCRIPT_NAME`, `STATIC_URL`, `MEDIA_URL`, `STATIC_ROOT`, `MEDIA_ROOT`: Path configuration when the backend runs under a sub path (e.g. `/be-videoflix`).
- `BASE_URL`: The URL of your frontend. All links in emails (verification, password reset) point there.

**Generate secrets** (Linux):

```bash
python3 -c "import secrets; print(secrets.token_hex(48))"   # SECRET_KEY
openssl rand -hex 32                                         # POSTGRES_PASSWORD, REDIS_PASSWORD
```

Use hex characters only for passwords. They are part of `DATABASE_URL` and `RQ_URL`, where special characters would break the URL.

## Docker Setup

This project uses Docker for containerization. The `dockerfile` sets up the Python 3.11 slim environment, installs dependencies (including `ffmpeg` for video conversion), and copies the application code.

Services:

| Service | Development | Production |
|---|---|---|
| `web` | `runserver` on `127.0.0.1:8000` | `gunicorn` on `127.0.0.1:8002`, behind nginx |
| `rqworker` | RQ worker (queues `default`, `low`, `high`) | same |
| `redis` | internal only, no password | internal only, password required, volume `redis_data` |
| `db` | Postgres 15, internal only | Postgres 15, internal only, volume `postgres_data` |
| `mailhog` | `127.0.0.1:8025` (UI), `127.0.0.1:1025` (SMTP) | not used |

- All published ports are bound to `127.0.0.1`. Nothing is reachable from other machines.
- `web` and `rqworker` wait until Redis is healthy.
- `start.sh` is the image default command. The compose files override it with their own `command`.

## Security

- **Never publish Redis or Postgres ports.** Ports published by Docker bypass host firewalls such as UFW. An open Redis without password can be taken over within hours.
- Keep `.env` and `.env.prod` out of Git and out of Docker images (`.gitignore` and `.dockerignore` both exclude `.env*`).
- Keep `.env.prod` on the server with `chmod 600`.
- Rotate all secrets (Django, database, Redis, email) if the server or a container was compromised.
- Use a dedicated deploy key for GitHub Actions, never a personal SSH key.

## Data Models

The application uses the following Django models:

### User Management (`app_users.models`)

- **`CustomUserModel`**: Extends the default Django `AbstractUser` model with additional fields like `id` (UUID), `created_at`, `updated_at`, `role`, and `user_infos`.
- **`UserProfiles`**: Linked to `CustomUserModel`, this model stores user profile specific information such as `profile_name`, `profile_picture`, `is_kid`, and `preferred_language`.

### Video Management (`app_videos.models`)

- **`Video`**: A title with `id` (UUID), `title`, `description`, `slug`, `release_date`, `is_published` and its `genres`.
- **`Genres`**: Genre names, linked to videos (many-to-many).
- **`VideoFile`**: One file per video and language, with `original_file`, `thumbnail`, `preview_file`, `hls_master_path`, `duration`, `localized_title`, `localized_description` and `is_ready` (set after HLS conversion).
- **`VideoProgress`**: Watch progress per user profile and video file.

## Running the Project

### Admin Access

To create a Django admin user, run:

```bash
docker compose exec web python manage.py createsuperuser
```

Then log in at [http://localhost:8000/admin/](http://localhost:8000/admin/)

## Testing

To run backend tests:

```bash
docker compose exec web python manage.py test
```

## CI/CD & Deployment

### Branches

- `dev`: development. All changes are made here.
- `main`: tested state. Merge `dev` → `main` via pull request.
- `prod`: production. Merge `main` → `prod` via pull request. The merge deploys.

### GitHub Actions: Automated Testing & Production Deployment

- **CI (`main`):** Runs tests on every push or pull request (`.github/workflows/ci.yml`).
- **CD (`prod`):** Runs tests on pull requests. On a **push** to `prod` (e.g. a merged pull request) it also deploys to the server via SSH (`.github/workflows/deploy-prod.yml`).

The deploy script runs on the server and stops on the first error (`set -e`):

```sh
cd /srv/backends/be_videoflix/
git pull --ff-only
docker compose -f docker-compose.prod.yml up -d --build
docker compose -f docker-compose.prod.yml exec -T web python manage.py migrate --noinput
```

`git pull --ff-only` fails if the server copy has local changes. Never edit code on the server, always go through `dev`.

#### Production Deploy Setup

1. **Deploy key for GitHub Actions (server login)**
   - Create a dedicated key pair only for deployments:

     ```sh
     ssh-keygen -t ed25519 -C "github-actions-videoflix" -f deploy_videoflix -N ""
     ```

   - Add `deploy_videoflix.pub` to `~/.ssh/authorized_keys` of the deploy user (e.g. `jh`):

     ```sh
     chmod 700 ~/.ssh
     chmod 600 ~/.ssh/authorized_keys
     ```

   - Store the private key `deploy_videoflix` only as a GitHub secret, then delete it locally.

2. **Read-only key for the server (git pull)**
   - The server pulls from GitHub with its own key (`~/.ssh/id_ed25519`).
   - Add its public key under GitHub → Repository → Settings → Deploy keys, **without** write access.

3. **GitHub repository secrets**
   - GitHub → Repository → Settings → Secrets and variables → Actions:
     - `PROD_HOST` = server hostname (e.g. `backend.jan-holtschke.de`)
     - `PROD_PORT` = SSH port of the server
     - `PROD_USER` = SSH user (e.g. `jh`)
     - `PROD_SSH_KEY` = private key from step 1

4. **`.env.prod` on the server**
   - Upload it once (it is not part of the repository) and set `chmod 600`.

## Troubleshooting

- **General debugging:**

  ```bash
  docker compose logs web
  docker compose logs rqworker
  ```

  or for all containers:

  ```bash
  docker compose logs
  ```

  In production add `-f docker-compose.prod.yml` to every command.

- **Worker cannot connect to Redis (`NOAUTH` / `invalid password`):** `REDIS_PASSWORD` and the password in `RQ_URL` must be identical.

- **Database authentication failed after changing `POSTGRES_PASSWORD`:** The password is only set when the volume is created. Change it inside Postgres (`ALTER USER ... PASSWORD ...`) or recreate the volume.

- **Migration errors:**

  ```bash
  docker compose exec web python manage.py migrate
  ```

- **Static file issues:**

  ```bash
  docker compose exec web python manage.py collectstatic --noinput
  ```

- **Changed environment variables?** Recreate the containers: `docker compose up -d --force-recreate`.

## Project Structure

The project follows a standard Django structure:

- `core/`: Main project settings, ASGI/WSGI configuration and root URL configuration.
- `app_users/`: User management: models, views, serializers, URLs and email templates.
- `app_videos/`: Video management: models, HLS conversion tasks, API and template tags.
- `media/`: Uploaded files (videos, HLS segments, thumbnails, profile pictures). Not in Git.
- `static/`: Static files (CSS, JavaScript, images).
- `dockerfile`: Defines the Docker image for the application.
- `docker-compose.yml`: Docker Compose configuration for development.
- `docker-compose.prod.yml`: Docker Compose configuration for production.
- `.example.env`, `.example.prod.env`: Templates for the environment files.
- `.github/workflows/`: CI and deployment workflows.
- `manage.py`: Django's command-line utility.
- `requirements.txt`: Lists Python dependencies.
- `start.sh`: Default start script of the image.

## API Endpoints

The backend exposes a RESTful API for user and video management.

**Tip:**
Interactive API documentation is available via:

> - [Swagger UI](http://localhost:8000/swagger/) (`/swagger/`)
> - [Redoc](http://localhost:8000/redoc/) (`/redoc/`)

All endpoints are prefixed with `/api/users/` or `/api/videos/`.

---

### User Endpoints

**Base path:** `/api/users/`

```http
POST   /api/users/login/                         # Obtain JWT token (login)
POST   /api/users/register/                      # Register a new user
GET    /api/users/verify-email/<token>/          # Verify user email
POST   /api/users/logout/                        # Logout user (JWT blacklist)
POST   /api/users/password-reset/                # Request password reset
POST   /api/users/password-reset/confirm/        # Confirm password reset
GET    /api/users/me/                            # Get current user details

# User profiles
GET    /api/users/me/profiles/                   # List user profiles
POST   /api/users/me/profiles/                   # Create a new user profile
GET    /api/users/me/profiles/<profile_id>/      # Get a specific user profile
PUT    /api/users/me/profiles/<profile_id>/      # Update a user profile
PATCH  /api/users/me/profiles/<profile_id>/      # Partially update a user profile
DELETE /api/users/me/profiles/<profile_id>/      # Delete a user profile

# Video progress for profile
POST   /api/users/me/profiles/<profile_id>/progress/<video_file_id>/update/  # Update video progress
```

### Video Endpoints

**Base path:** `/api/videos/`

```http
GET    /api/videos/                  # List all videos
GET    /api/videos/<video_id>/       # Retrieve details for a video
GET    /api/videos/genre-count/      # Get count of videos per genre
```

### Auth & Miscellaneous

```http
POST   /api/token/refresh/           # Refresh JWT token
POST   /api/token/verify/            # Verify JWT token
```

- Browsable API login: `/api-auth/`
- Interactive API docs: `/swagger/` (Swagger UI), `/redoc/` (Redoc)
