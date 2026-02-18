## Where is the file `Server.m2d`? 

[MapleStory2-XML repository](https://github.com/MS2Community/MapleStory2-XML) in the [releases](https://github.com/MS2Community/MapleStory2-XML/releases) tab.

## Error while processing `server-table` on Maple2.File.Ingest "Sequence contains no matching element"

Download a more recent version of `Server.m2d` from [MapleStory2-XML repository](https://github.com/MS2Community/MapleStory2-XML) in the [releases](https://github.com/MS2Community/MapleStory2-XML/releases) tab.

## "Could not find file 'navmesh'" when joining the game

You are probably missing the folder **Maple2.Server.Game/Navmeshes**, here's how you can fix it:

- Inside the Maple2 folder, run the following command `git submodule update --init --recursive`

## Code 10061 when trying to log-in

Make sure all servers are running [instructions here](https://github.com/MS2Community/Maple2/wiki/Running-the-server)

If they all are running you should see activity in the `Maple2.Server.Login` console prompt like:
```txt
LoginSession [INF] <7> Login client connected: LoginSession from 127.0.0.1:65068
LoginSession [DBG] <14> Logging in with user: pass:
```

If there is not activity and no errors, the connection to the game should use port 20001.

## When using docker: exec /app/Maple2.File.Ingest/docker-entrypoint.sh: no such file or directory

Make the script executable by running:

`chmod +x Maple2.File.Ingest/docker-entrypoint.sh`

or

`dos2unix Maple2.File.Ingest/docker-entrypoint.sh`

## Error when running Ingest project
`Unhandled exception. System.IO.FileNotFoundException: Could not load file or assembly 'System.Runtime, Version=10.0.0.0, Culture=neutral`

Looks like version 10 of `dotnet-ef` is bugged, for now use version 9
1. Uninstall `dotnet-ef` using: `dotnet tool uninstall --global dotnet-ef`
2. Install version 9 using: `dotnet tool install --global dotnet-ef --version 9.*`