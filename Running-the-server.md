Servers should be started in the following order:

1. `Maple2.Server.World`
1. `Maple2.Server.Login`
1. `Maple2.Server.Web`
1. `Maple2.Server.Game`

**`Maple2.Server.Game` requires the `Maple2.Server.World` to be running!**

During development, you will generally just restart the `Game` server, and occasionally the `World` server. Doing so should be a safe operation, and all users will be kicked to the login screen.

## Quick startup of servers for development

For development you can use the file `dev.bat` located at the root of the project. It uses **[Windows Terminal](https://apps.microsoft.com/detail/9n0dx20hk701?hl=en-US&gl=US)** to open one terminal pane for **World**, **Login** and **Web** servers. Since most of the works happens on the **Game** server, you will usually open this server on the IDE to use the hot-reload feature.

Example:

![image](https://github.com/AngeloTadeucci/Maple2/assets/15664821/35b47ef5-537c-4b83-9da7-406e5a6676c1)

## Quick startup of servers for general use

Following the same idea above, you can use the file `start.bat` located at the root of the project, it also uses **[Windows Terminal](https://apps.microsoft.com/detail/9n0dx20hk701?hl=en-US&gl=US)** to start all servers.