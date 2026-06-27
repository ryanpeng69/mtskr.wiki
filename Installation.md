## Table of contents:
If you don't know how to make a server, see these:

* [I know nothing about making servers](https://github.com/ryanpeng69/mtskr/wiki/Installation/_edit#i-know-nothing-about-making-servers)
* [A. Installing Server](https://github.com/ryanpeng69/mtskr/wiki/Installation/_edit#a-installing-server)
    * [1. Download PaperMC](https://github.com/ryanpeng69/mtskr/wiki/Installation/_edit#1-download-papermc)
    * [2. Creating the Server](https://github.com/ryanpeng69/mtskr/wiki/Installation/_edit#2-creating-the-server)
* [B. Installing Plugins](https://github.com/ryanpeng69/mtskr/wiki/Installation/_edit#b-installing-plugins)

If you can make a paper server, all you need are here:

* [B. Installing Plugins](https://github.com/ryanpeng69/mtskr/wiki/Installation/_edit#b-installing-plugins)

## I know nothing about making servers

Servers provide a place for people everywhere to join the same world.
With it, there can be multiple players in one world, playing at the same place.

[MTskR](https://github.com/ryanpeng69/mtskr) made travelling easier with trains, it will more fun if you are not the only one playing.

There are many kinds of server, we are going to use [PaperMC](https://papermc.io/).

Check [Minecraft Wiki](https://minecraft.fandom.com/wiki/Server_software) for more informations about server softwares.

## A. Installing Server

> The steps below is for local host, if you are using a host provider, head to [B. Installing plugins](https://github.com/ryanpeng69/mtskr/wiki/Installation/_edit#b-installing-plugins)

> You should have installed Java
 
### 1. Download PaperMC

Choose a version from [PaperMC Build Explorer](https://fill-ui.papermc.io/projects/paper).

> Note that MTskR requires Paper 1.20.5+

It is recommended to use one of the [tested versions](https://github.com/ryanpeng69/mtskr#requirements)

You may see that they are unsupported, but it is totally fine, it just means there are newer versions.
<img width="507" height="101" alt="Unsupported img" src="https://github.com/user-attachments/assets/c8884f28-4a32-4edb-a561-4824a076aa51" /> 

Then, download the latest build for your selected version.

You will get a file like `paper-1.21.11-132.jar`, create a folder anywhere you'd like and put this file in.

<img width="526" height="194" alt="image" src="https://github.com/user-attachments/assets/7d125b50-066c-4ad3-89e2-59a0d26b02f3" />

### 2. Creating the Server

Now, follow the steps below or check [PaperMC Docs](https://docs.papermc.io/paper/getting-started/) to create your first server.

After you have a folder with your paper jar, you can start it with `java -Xms4G -Xmx4G -jar paper-1.21.11-130.jar --nogui` using terminal or get a startup bat from [Startup Script Generator](https://docs.papermc.io/misc/tools/start-script-gen).

After the start command is ran, you should see something like this:
<img width="787" height="470" alt="image" src="https://github.com/user-attachments/assets/5857a9f8-d7df-469d-b3ed-aca6318f853a" />

Click on eula.txt and set the value to `true`

Restart server with the same command

After you see `Done (10.961s)! For help, type "help"`, your server is ready. You can now use the ip `localhost` on the same device to join the server.

## B. Installing Plugins

1. Download the [required plugins at README](https://github.com/ryanpeng69/mtskr#requirements) to `plugins\`.

2. Restart the server.

    If any of the plugins didn't load succesfully, try using [tested versions](https://github.com/ryanpeng69/mtskr#requirements) or ask for help on [Discord](https://discord.gg/kSSmEyVSRR).

3. Download [mtskr.installer.sk](https://github.com/ryanpeng69/mtskr/blob/main/mtskr/mtskr.installer.sk) into `plugins\Skript\scripts`.

4. Run `/sk reload scripts`.

5. Run `/mtskrinstaller`, it will download more files and automatically reload.

6. Edit the config at `plugins\Skript\scripts\.\mtskr\config.yml` or use `/mtskr config` if needed.

7. Type `/mtskr` or check the [wiki](https://github.com/ryanpeng69/mtskr/wiki) to get started.