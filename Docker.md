# Setup

1. Up-to-date Maple2 repository. If you are familiar with Git then it is recommended to clone or fork the repository, otherwise, use the download link and extract the files.
   - [Github Repository](https://github.com/AngeloTadeucci/Maple2)
   - [ZIP File](https://github.com/AngeloTadeucci/Maple2/archive/refs/heads/master.zip)
2. MapleStory2 client
    - [Mushroom Launcher/Downloader](https://github.com/shuabritze/mushroom-launcher/releases) - This downloads directly from Steam

## Configure ENV

Go to where you cloned or extracted the Maple2 project.

1. Copy and Rename `.env.example` to `.env`.
1. Open the .env file and leave it open for the following instructions.
1. Rename `MS2_DATA_FOLDER` to `MS2_DOCKER_DATA_FOLDER`
    1. Go to where MapleStory2 Client is installed, copy the path of the Data folder (Example: `D:\MapleStory2\MapleStory 2 Client\Data`).
    1. Set the value of `MS2_DOCKER_DATA_FOLDER` as the path you just copied. Like `MS2_DOCKER_DATA_FOLDER=D:\MapleStory2\MapleStory 2 Client\Data`
1. Define a password you want for the MySQL server and change it after `DB_PASSWORD=`. Like `DB_PASSWORD=mysupersecretandsecurepassword`

## Additional files

1. Server.m2d & Xml.m2d
    1. Download our custom `Server.m2d` & `Xml.m2d` XML files from [MapleStory2-XML releases](https://github.com/Zintixx/MapleStory2-XML/releases) repository.
    1. Place the `Server.m2d` inside the folder you just copied the path, `Server.m2d` should be together with `Xml.m2d`.
    - _The `Xml.m2d` is optional but you will get some fixes and translated strings._

**Optional**

1. Skipping long Navmesh generation. (Up to 40+ minutes running)
    1. Join our [community discord server](https://discord.gg/UzUyy4gUgh), go to the #resources channel and download the `Navmeshes.7z` file.
    2. Extract the `Navmeshes` folder inside the `Maple2.File.Ingest` folder.

## If you have MySQL already installed on your machine

You might get an error like `Error response from daemon: Ports are not available`. 

To fix this go to the `compose.yml` file in the root of the `Maple2` folder, look for the `mysql` service and in the `ports` section use a new available port like `- 3307:3306`. This new port is only used for outside connection of docker, for example DBeaver.

## Setup Database and ingest Metadata

Open a terminal window inside the `Maple2` folder and run the following command:

```sh
docker compose run --rm -it file-ingest
```

## Run servers

After `file-ingest` ends on the same terminal window, run the following commands:

```sh
docker compose build
```

Wait for it to finish and run:

```sh
docker compose up login world web -d
```

We run the **Game** server after since it requires the **World** server to be running. Doing it with a single command wont work.

```sh
docker compose up game-main -d
```

Use this command to see the logs and check if everything is fine:

```sh
docker compose logs -f
```