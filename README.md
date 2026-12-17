## Introduction

This guide explains how to install `tw2-stats` locally or on a server. If you are not planning to change the code, follow these instructions. To work on the code, use the [development instructions](https://github.com/VMormoris/tw2-stats/blob/main/DEVELOPMENT.md). If you are migrating from the older version with one database per world, read the [migration](#migration-from-old-system) section first. This guide uses Ubuntu 26.04, but other environments should work as long as they can run Docker and Docker Compose.

> [!NOTE]
> You are welcome to use it locally for yourself. I encourage you to help me host it or host a public instance yourself so other community members can benefit from it too.

## Prerequisites

You need Docker and Docker Compose installed, with Docker running. Check that you can run these commands from your terminal:

- `docker`
- `docker compose`

> [!WARNING]
> This setup assumes that you are using a reverse proxy. Running without one requires changes to the ports and network configuration in the Compose file.

> [!TIP]
> If you have Git installed, you can use it to download the source code:
> ```sh
> git clone https://github.com/VMormoris/tw2-stats.git
> ```

## Instructions

> [!IMPORTANT]
> Before you start running `docker` commands, make sure Docker Compose will use the production files:
> ```sh
> export COMPOSE_FILE=compose.prod.yaml COMPOSE_ENV_FILES=.env.production
> ```
> Run it again in every new terminal, including before the migration scripts.

1. Create your own copy of the example settings file and edit the fields listed in the table:
    ```sh
    cp .env.production.example .env.production
    chmod 600 .env.production
    ```

    | Field | What to put |
    |---|---|
    | `APP_URL=` | Your site's address, with `http://` or `https://`, e.g. `https://stats.example.com` |
    | `APP_KEY=` | The application key, starting with `base64:` |
    | `PROXY_NETWORK=` | `proxy-network`, the network your proxy is using (if you are using a proxy) |
    | `DB_ROOT_PASSWORD=` | A random password |
    | `DB_PASSWORD=` | A random password |
    | `DB_ADMIN_PASSWORD=` | A random password |

    > [!TIP]
    > Generate a separate random password for each database field with `openssl rand -hex 24`. Generate a fresh application key with `echo "base64:$(openssl rand -base64 32)"`.

2. Start tw2-stats

    ```sh
    docker compose up -d --build
    ```

    > [!NOTE]
    > The first time, this takes several minutes because it builds the website. When it finishes, check that everything is running:
    > ```sh
    > docker compose ps
    > ```
    > You should see `db`, `app`, `web` and `backup`. `db`, `app` and `web` should say `healthy`. If one says `starting`, wait a minute and run the command again.

3. Create the worlds you want to track

    The database starts without any worlds. Before the dumper can collect data, register each world you want to track:

    ```sh
    docker compose run --rm cli php artisan world:create en130
    ```

    Replace `en130` with the world's in-game ID. The command asks for the world's details, adds it to the database, and creates its database partitions. It uses `DB_ADMIN_PASSWORD` from `.env.production` automatically.

    Repeat this command for each world. Creating a world does not download its game data. The dumper does that once it is running and has an account for the world's server.

    To see all available options, including how to supply world details without prompts:

    ```sh
    docker compose run --rm cli php artisan help world:create
    ```

4. Add the game accounts

    Copy the example accounts file and edit it:
    ```sh
    cp docker/dumper/accounts.example.json docker/dumper/accounts.json
    nano docker/dumper/accounts.json
    ```

    Add one entry per server, with the username and password of the game account for that server. For example, with accounts on `en` and `de`:

    ```json
    {
        "en": { "username": "my-en-account", "password": "my-en-password" },
        "de": { "username": "my-de-account", "password": "my-de-password" }
    }
    ```

    > [!WARNING]
    > Keep the file's permissions at `644` (`chmod 644 docker/dumper/accounts.json`). The dumper runs as its own user inside the container and can't read the file if only your user can.

5. Start the dumper

    Open the settings file again:
    ```sh
    nano .env.production
    ```

    Find the last line, `#COMPOSE_PROFILES=dumper`, and delete the `#`. Then start it:

    ```sh
    docker compose up -d --build
    ```

## Backups

Every night at 04:00 in the `TZ` timezone (`Europe/London` by default), tw2-stats saves a copy of the database in `./backups`. It keeps the 7 newest copies and deletes older ones.

These copies sit on the same server. If the server is lost, they're lost too, so copy them somewhere else from time to time.

### Restoring a backup

Stop the website and the dumper, replace the database with the backup, and start them again (replace the file name with the backup you want):

```sh
docker compose stop app dumper
docker compose exec -u postgres db dropdb --force tw2-stats
docker compose exec -u postgres db createdb -O tw2-stats tw2-stats
docker compose exec -T -u postgres db pg_restore --single-transaction -d tw2-stats < backups/tw2-stats-YYYY-MM-DD.dump
docker compose start app dumper
docker compose exec app php artisan cache:clear
```

## Migration from old system

Migrating from the old system must be done in the following order:

1. [Export the data](#export-data-from-old-system) from the old system.
2. Stop and remove the old system's containers.
3. Set up the new system with steps 1 and 2 of the [instructions](#instructions). Skip step 3 (`world:create`) for the worlds you import: the import adds them, and it fails if a world already exists.
4. [Import the data](#import-data-from-old-system), then continue with steps 4 and 5 of the instructions.

### Export data from old system
Run `export-worlds.sh` to export the list of worlds:
```sh
./database/migration/export-worlds.sh
```
Then, for each world you have on the system run `export-world.sh` (replace `<world>` with the in-game world id, ex: `en105`):
```sh
./database/migration/export-world.sh <world>
```
### Import data from old system
First load the list of worlds. The worlds themselves need it:
```sh
./database/migration/import-worlds.sh ./worlds.tar
```
It should end with `Imported the worlds`.


Then load every world:
```sh
for file in ./*.tar; do
    [ "$(basename "$file")" = worlds.tar ] || ./database/migration/import-world.sh "$file"
done
```

Each world prints `Imported <world>` when it's done. If one prints `Import failed` instead, nothing of that world was kept. Load it again on its own (replace `<world>` with the world that failed):

```sh
./database/migration/import-world.sh ./<world>.tar
```

When all worlds are in, let the website see them straight away. Otherwise it takes up to 5 minutes:

```sh
docker compose exec app php artisan cache:clear
```

Refresh the site. The worlds should be listed and their pages should open.