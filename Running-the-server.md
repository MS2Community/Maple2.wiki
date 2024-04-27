Servers should be started in the following order:

1. `Maple2.Server.World`
1. `Maple2.Server.Game`
1. `Maple2.Server.Login`
1. `Maple2.Server.Web`

During development, you will generally just restart the `Game` server, and occasionally the `World` server. Doing so should be a safe operation, and all users will be kicked to the login screen.