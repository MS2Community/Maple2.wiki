# Prerequisites

If you are a beginner, you want to use **Visual Studio 2022** for the entirety of the setup. Remember, if you decide for Visual Studio 2022, you only need to do the Visual Studio 2022 parts of the tutorial and you can skip the other sections.

> **WARNING**: You need to use Visual Studio 2022 Community (higher editions such as professional also work, but are not required). **Versions below 2022 will NOT work**

If you know what you are doing, we also have instructions how to setup the server using Visual Studio CODE but it is NOT recommended for beginners.

1. Download **Visual Studio 2022** Community Edition

    - [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/) (RECOMMENDED)
    - [Visual Studio Code](https://code.visualstudio.com/?wt.mc_id=vscom_downloads)

    In case you prefer a Visual Studio alternative, you can use Rider. **Rider is paid but free for students.** The largest difference between Rider and Visual Studio will be, perhaps, different namings for the menu options, but you should be able to follow along the Visual Studio Setup analogously.

    - [Rider](https://www.jetbrains.com/rider/)

2. .NET 7.0 SDK for your platform. If you are using Windows 64 bit, download Windows x64. **If using Visual Studio 2022, you can skip this.**

    - [.NET 7.0](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)

3. EF Core CLI is used for setting up the database and creating migrations

    - [EF Core CLI](https://learn.microsoft.com/en-us/ef/core/cli/dotnet)
    - Since we are using .NET 7, use this command to install dotnet-ef: `dotnet tool install --global dotnet-ef --version 7.0.7`

4. MySQL. When installing MySQL you can leave all the settings as default, just choose a username/password and don't forget it.

    - [MySQL](https://dev.mysql.com/downloads/windows/installer/8.0.html)

5. Up-to-date Maple2 repository. If you are familiar with Git then it is recommended to clone or fork the repository, otherwise, use the download link and extract the files.

    - [Github Repository](https://github.com/AngeloTadeucci/Maple2)
    - [ZIP File](https://github.com/AngeloTadeucci/Maple2/archive/refs/heads/master.zip)

6. MapleStory2 client with Orion2 already injected.

    - [Mega](https://mega.nz/file/IKtRURgA#fwQvteamrhm0825SRhqdsPY_gunufECdqANk1XBwmPQ)
    - [Self-hosted](https://tadeucci.dev/MapleStory2Client.zip) - MD5: 22b03a2952e8ff324c8eb84da7cf8f0d

# Installing MySQL

1. Download and open the MySQL Installer.

2. Select the **Server Only** option and click next, then click execute.

3. You can keep clicking next until **Accounts and Roles** step of `Configuration`, make sure to add a password and remember it, you will need it later. You can ignore the add user option.

4. Keep clicking next and finish the setup.

![DBeaver_AddDB-e7345838eb516ee3d9dd0f86a8a59fbe](https://github.com/AngeloTadeucci/Maple2/assets/15664821/ece33865-34df-4fa4-896a-af24d6310681)

# Setting up the server

1. Download and extract the MapleStory2 client with Orion2 already injected

2. Download or clone [Maple2](https://github.com/AngeloTadeucci/Maple2). It is highly recommended to clone or fork the repository: If you do so, you can update to the latest Server changes using GitHub Desktop and even contribute your code changes easily.

3. Install .NET 7, if you are using Visual Studio 22, it'll install for you.

4. Go to where MapleStory2 Client is extracted, copy the path of the **Data** folder (Example: `D:\MapleStory2\Maplestory 2 Client\Data`). 

5. Go into your Maple2 server folder, make copy of the file `.env.example` and rename it to `.env` and open it with a text editor or code editor.
    1. Update **MS2_DATA_FOLDER** to the path you copied in the last step
    2. Update **DB_PASSWORD** with the password you used on the third step of [Installing MySQL](https://github.com/AngeloTadeucci/Maple2/wiki/Setup#installing-mysql)

# Database setup

1. Run the project **Maple2.File.Ingest**, you can follow either of the following steps:
    1. You can open the solution in VS22 and select `Maple2.File.Ingest` in the top bar and run it
    2. Or you can go to the root folder of **Maple2** and run `dotnet run --project Maple2.File.Ingest`
2. Run the project **Maple2.Database.Seed**, you can follow either of the following steps:
    1. You can open the solution in VS22 and select `Maple2.Database.Seed` in the top bar and run it
    2. Or you can go to the root folder of **Maple2** and run `dotnet run --project Maple2.Database.Seed`

# Running the server

Servers should be started in the following order:

1. `Maple2.Server.World`
1. `Maple2.Server.Game`
1. `Maple2.Server.Login`
1. `Maple2.Server.Web`

During development, you will generally just restart the `Game` server, and occasionally the `World` server. Doing so should be a safe operation, and all users will be kicked to the login screen.