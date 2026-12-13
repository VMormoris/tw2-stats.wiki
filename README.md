## Intoduction

This documented is dedicated to the instructions that someone needs in order to properly install `tw2-stats`. Wether you are install locally or on a server, if you are not planning to change the code, use the instruction here and do NOT use the [development instructions](https://github.com/VMormoris/tw2-stats/blob/main/DEVELOPMENT.md). During this guide I will be using an Ubuntu 26.04 but any enviroment should work as long as you are able to run `docker` commands. 

> [!NOTE]
> Although I'm not against people using it locally for themselfs. I will highly encourage you to either help me host it or host it yourself so other community members can benefit it from it as well.

## Prerequisites

As mention above the only requirements for seting up tw2-stats is to be able to run from the terminal the following commands:

- docker
- docker-compose

> [!WARNING]
> This setup also assumes that you are using some kind of proxy, if you don't want to use proxy you have to expose ports on the compose file

> [!TIP]
> If you have git install you can use it, to download the source code:
> ```sh
> git clone https://github.com/VMormoris/tw2-stats.git
> ```

## Instructions

> [!WARNING]
> Before you start running `docker` commands, make sure that docker will use the production files:
> ```sh
> export COMPOSE_FILE=compose.prod.yaml COMPOSE_ENV_FILES=.env.production
> ```

1. Create you own copy of the example settings file, and edit the fields mention  the table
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
    > You can create random passwords using `openssl`: `openssl rand -hex 24` and fresh application key with: `echo "base64:$(openssl rand -base64 32)"`

2. Start up tw2-stats

    ```sh
    docker compose up -d --build
    ```

    > [!NOTE] The first time, this takes several minutes because it builds the website. When it finishes, check that everything is running:
    > ```sh
    > docker compose ps
    > ```
    > You should see `db`, `app`, `web` and `backup`. `db`, `app` and `web` should say `healthy`. If one says `starting`, wait a minute and run the command again.

3. Add the game accounts

    Copy the example accounts file and edit it:
    ```sh
    cp docker/dumper/accounts.example.json docker/dumper/accounts.json
    nano docker/dumper/accounts.json
    ```

    Put one line per server, with the username and password of the game account for that server. For example, with accounts on `en` and `de`:

    ```json
    {
        "en": { "username": "my-en-account", "password": "my-en-password" },
        "de": { "username": "my-de-account", "password": "my-de-password" }
    }
4. Start the dumper

    Open the settings file again:
    ```sh
    nano .env.production
    ```

    Find the last line, `#COMPOSE_PROFILES=dumper`, and delete the `#`. Then start it:

    ```sh
    docker compose up -d --build
    ```

## Backups

Every night at 04:00 (UK time), tw2-stats saves a copy of the database in `./backups`. It keeps the 7 newest copies and deletes older ones.

These copies sit on the same server. If the server is lost, they're lost too, so copy them somewhere else from time to time.
