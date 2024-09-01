## Where is the file `Server.m2d`? 

[MapleStory2-XML repository](https://github.com/Zintixx/MapleStory2-XML) in the [releases](https://github.com/Zintixx/MapleStory2-XML/releases) tab.

## Where are the pre-generated Navmeshes?

Join the [community discord](https://discord.gg/MpWpH65ayZ) and go to [resources](https://discord.com/channels/1233581457470128209/1233585307870560337)

## Code 10061 when trying to log-in

Make sure all servers are running [instructions here](https://github.com/AngeloTadeucci/Maple2/wiki/Running-the-server)

If they all are running you should see activity in the `Maple2.Server.Login` console prompt like:
```txt
LoginSession [INF] <7> Login client connected: LoginSession from 127.0.0.1:65068
LoginSession [DBG] <14> Logging in with user: pass:
```

If there is not activity and no errors, the connection to the game should use port 20001.