This section contains information related to an internal tool that the development team will be using to facilitate application development. For this, we will make use of the following repository [Link](https://github.com/julianvb03/Laravel-Development).

After cloning it, the repository's README.md has all the additional pertinent information for running a project. However, some of the most important and relevant items are also included here to have them at hand during development.

> **⚠️ Important Notice**: Tou need to fill a .env vile correctly if you don't the setup will fail.

## Common Development Workflow

1. Start the environment: `docker compose up -d`
2. Install dependencies: `./scripts/composer-dependencies.sh`
3. Generate app key: `./scripts/artisan-appkey.sh`
4. Run migrations: `./scripts/artisan-migrate.sh`
5. Access your application at `http://localhost:8080`

## Additional Useful Commands

```bash
# Generate the App Key
docker compose run --rm --user "${UID}:${GID}" artisan key:generate

# Create a new migration
docker compose run --rm --user "${UID}:${GID}" artisan make:migration create_users_table

# Migrate the changes
docker compose run --rm  --user "${UID}:${GID}" artisan migrate

# Create a new controller
docker compose run --rm --user "${UID}:${GID}" artisan make:controller UserController

# Create a new model
docker compose run --rm --user "${UID}:${GID}" artisan make:model User

# Clear application cache
docker compose run --rm --user "${UID}:${GID}" artisan cache:clear

# Install a new package
docker compose run --rm --user "${UID}:${GID}" composer require vendor/package-name
```