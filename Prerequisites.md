If you are a beginner, you want to use **Visual Studio 2022** for the entirety of the setup. Remember, if you decide for Visual Studio 2022, you only need to do the Visual Studio 2022 parts of the tutorial and you can skip the other sections.

> **WARNING**: You need to use Visual Studio 2022 Community (higher editions such as professional also work, but are not required). **Versions below 2022 will NOT work**

If you know what you are doing, we also have instructions how to setup the server using Visual Studio CODE but it is NOT recommended for beginners.

1. Download **Visual Studio 2022** Community Edition

    - [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/) (RECOMMENDED)
    - [Visual Studio Code](https://code.visualstudio.com/?wt.mc_id=vscom_downloads)
    - [Rider](https://www.jetbrains.com/rider/) **Rider is free for non-commercial usage** The largest difference between Rider and Visual Studio will be, perhaps, different namings for the menu options, but you should be able to follow along the Setup analogously.

2. .NET 8.0 SDK for your platform. If you are using Windows 64 bit, download Windows x64. **If using Visual Studio 2022, you can skip this.**

    - [.NET 8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

3. EF Core CLI is used for setting up the database and creating migrations

    - [EF Core CLI](https://learn.microsoft.com/en-us/ef/core/cli/dotnet)
    - Use this command in terminal to install dotnet-ef: `dotnet tool install --global dotnet-ef`

4. MySQL. When installing MySQL you can leave all the settings as default, just choose a username/password and don't forget it.

    - [MySQL](https://dev.mysql.com/downloads/windows/installer/8.0.html)

5. Up-to-date [Maple2](https://github.com/AngeloTadeucci/Maple2) repository. **DOWNLOADING THE REPOSITORY AS ZIP WILL NOT WORK**

    - You can use [Github Desktop](https://github.com/apps/desktop) to clone the repository 
    - Or you can use this command `git clone --recurse-submodules https://github.com/AngeloTadeucci/Maple2`
    - If you downloaded as zip, you need to run this command on the `Maple2` folder: `git submodule update --init --recursive`

6. MapleStory2 client

    - [Mushroom Launcher/Downloader](https://github.com/shuabritze/mushroom-launcher/releases) - This downloads directly from Steam

1. Customized Server.m2d & Xml.m2d
    1. Download our custom `Server.m2d`, `Server.m2h`, `Xml.m2d`, & `Xml.m2h` XML files from [MapleStory2-XML releases](https://github.com/Zintixx/MapleStory2-XML/releases) repository.
    1. Place the four files inside the MapleStory 2 client folder within the Data folder. The Data folder is where you will see an existing `Xml.m2d` and `Xml.m2h`. Place all of them in this Data folder, replacing the existing `Xml.m2d` and `Xml.m2h` files.
    - _The `Xml.m2d` is optional but you will get some fixes and translated strings._

1. Windows Terminal
    - Some of the scripts to run the emulator REQUIRES **[Windows Terminal](https://apps.microsoft.com/detail/9n0dx20hk701?hl=en-US&gl=US)**. 
    - More details about them at **[Running the server](https://github.com/AngeloTadeucci/Maple2/wiki/Running-the-server)**
***


# [Next step - Installing MySQL](https://github.com/AngeloTadeucci/Maple2/wiki/Installing-MySQL)