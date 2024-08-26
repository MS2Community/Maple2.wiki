# Setup

## Configure ENV

- Copy `.env.example` to `.env`
- Set `MS2_DATA_FOLDER` and rename it to `MS2_DOCKER_DATA_FOLDER`
- Remove line `DB_IP` or add # before it

## Setup Database and ingest Metadata

```sh
docker compose run --rm -it file-ingest
```

## Run servers

```sh
docker compose up login world game-main
```