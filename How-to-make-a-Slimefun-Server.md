This is a quick guide on how to set up a local host paper server for 1.16 and install plugins on it.

## 0. Prerequisites

Have Java. You probably already do because its needed to run Minecraft.

If you don't, download it here: [Java download](https://java.com/en/download/)

## 1. Download stuff

Go to [Paper's download page](https://papermc.io/downloads) and download the latest build. 
It will look like this in your downloads folder:

 ![](https://user-images.githubusercontent.com/69326411/96762988-210a8f00-139f-11eb-94c4-caeb3476a5cc.png)

## 2. Run the server to setup

Make a new folder for your server to live in:

![](https://user-images.githubusercontent.com/69326411/96765815-ce7da280-139f-11eb-83be-dd8f4d28d338.png)

Move the paper jar into that folder:

![](https://user-images.githubusercontent.com/69326411/96766213-5b286080-13a0-11eb-8ced-41e0e45f9d18.png)

Double click on the paper jar, it will run and create some files and folders:

![](https://user-images.githubusercontent.com/69326411/96766121-38964780-13a0-11eb-9be5-54bcc349cd5a.png)

## 3. Getting server ready to run

Open eula.txt:

![](https://user-images.githubusercontent.com/69326411/96766307-7b581f80-13a0-11eb-8236-b8bd7fe84b0c.png)

Change eula=false to eula=true: (by changing false to true you agree to Minecraft's eula)

![](https://user-images.githubusercontent.com/69326411/96766379-99be1b00-13a0-11eb-8a3f-6b595d253600.png)

![](https://user-images.githubusercontent.com/69326411/96766392-a0e52900-13a0-11eb-9c53-29809c2b5315.png)

Make sure to save your changes.

If you want open server.properties and edit stuff but that's up to you.

## 4. Run server

Run the paper jar. After a few seconds it will open up a window like this: 

![](https://user-images.githubusercontent.com/69326411/96767092-a8f19880-13a1-11eb-922d-faf7e651efcf.png)

An add more folders and files:

![](https://user-images.githubusercontent.com/69326411/96767339-0554b800-13a2-11eb-972f-ba5dc41dba7c.png)

## 5. Install Slimefun, addons, and other plugins.

First, stop the server by typing stop in the console here then pressing enter: 

![](https://user-images.githubusercontent.com/69326411/96767673-74321100-13a2-11eb-9957-036c293be017.png)

Next, we will download the latest Slimefun build [here](https://thebusybiscuit.github.io/builds/TheBusyBiscuit/Slimefun4/master/).

Then CS-CoreLib (required for Slimefun) [here](https://thebusybiscuit.github.io/builds/TheBusyBiscuit/CS-CoreLib/master/).

Then InfinityExpansion (this addon) [here](https://thebusybiscuit.github.io/builds/Mooy1/InfinityExpansion/master/).

Then Essentials (an _essential_ plugin for general use) [here](https://github.com/EssentialsX/Essentials/releases/), scroll down until you see something like this: 

![](https://user-images.githubusercontent.com/69326411/96768652-aabc5b80-13a3-11eb-8547-3ec2aa6b1ae0.png)

And click on the top one to download it: 

![](https://user-images.githubusercontent.com/69326411/96768707-c0ca1c00-13a3-11eb-80c1-0e16cf17ffa0.png)

Your download folder should have these files: 

![](https://user-images.githubusercontent.com/69326411/96769240-75643d80-13a4-11eb-9402-aaaaa681d991.png)

Move those files into the plugins folder: 

![](https://user-images.githubusercontent.com/69326411/96769348-9f1d6480-13a4-11eb-9fb9-49157495b258.png)

Later, you can look around in that folder to find folders with configs for each plugin but for now we are ready to go.

## 6. Run the server for real

Double click on the paper jar again, it will open this window again: 

![](https://user-images.githubusercontent.com/69326411/96769711-181cbc00-13a5-11eb-8833-3715b2c06967.png)

Open Minecraft, go to multiplayer, and click add server, the ip for your local host is always 127.0.0.1: 

![](https://user-images.githubusercontent.com/69326411/96769924-7053be00-13a5-11eb-9eef-50deb2709b3c.png)

Click join server and you are done!

## 7. More stuff

You can add more addons or plugins by dropping the jars into the plugins folder. 

For a list of Slimefun addons look [here](https://github.com/Slimefun/Slimefun4/wiki/Addons#official-addons) and [here](https://github.com/Slimefun/Slimefun4/wiki/Addons#third-party-addons)

For a list of plugins look [here](https://www.spigotmc.org/resources/categories/spigot.4/?order=download_count)