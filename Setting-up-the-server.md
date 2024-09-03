1. Download or clone [Maple2](https://github.com/AngeloTadeucci/Maple2). It is highly recommended to clone or fork the repository: If you do so, you can update to the latest Server changes using GitHub Desktop and even contribute your code changes easily.

2. Install .NET 8, if you are using Visual Studio 22, it'll install for you.

3. Go to where MapleStory2 Client is installed, copy the path of the **Data** folder (Example: `D:\MapleStory2\Maplestory 2 Client\Data`). 

4. Go into your Maple2 server folder, make copy of the file `.env.example` and rename it to `.env` and open it with a text editor or code editor.
    1. Update **MS2_DATA_FOLDER** to the path you copied in the last step
    2. Update **DB_PASSWORD** with the password you used on the third step of [Installing MySQL](https://github.com/AngeloTadeucci/Maple2/wiki/Setup#installing-mysql)

5. Run the project **Maple2.File.Ingest**, you can follow either of the following steps:
    1. You can open the solution in VS22 and select `Maple2.File.Ingest` in the top bar and run it
    2. Or you can go to the **Maple2.File.Ingest** folder and run `dotnet run`

**Optional**

1. Skipping long Navmesh generation. (Up to 40+ minutes running)
    1. Join our [community discord server](https://discord.gg/UzUyy4gUgh), go to the #resources channel and download the `Navmeshes.7z` file.
    2. Extract the `Navmeshes` folder inside the `Maple2.File.Ingest` folder.

***

# [Next step - Running the server](https://github.com/AngeloTadeucci/Maple2/wiki/Running-the-server)