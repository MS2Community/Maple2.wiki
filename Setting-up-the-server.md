1. Download and extract the MapleStory2 client with Orion2 already injected

2. Download or clone [Maple2](https://github.com/AngeloTadeucci/Maple2). It is highly recommended to clone or fork the repository: If you do so, you can update to the latest Server changes using GitHub Desktop and even contribute your code changes easily.

3. Install .NET 8, if you are using Visual Studio 22, it'll install for you.

4. Go to where MapleStory2 Client is extracted, copy the path of the **Data** folder (Example: `D:\MapleStory2\Maplestory 2 Client\Data`). 

5. Go into your Maple2 server folder, make copy of the file `.env.example` and rename it to `.env` and open it with a text editor or code editor.
    1. Update **MS2_DATA_FOLDER** to the path you copied in the last step
    2. Update **DB_PASSWORD** with the password you used on the third step of [Installing MySQL](https://github.com/AngeloTadeucci/Maple2/wiki/Setup#installing-mysql)