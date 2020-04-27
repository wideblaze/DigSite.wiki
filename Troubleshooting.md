# Install Issues:
## How do I install the DigSite modpack? I downloaded it from Curse Forge but Minecraft just loads as vanilla?
* DigSite needs to be installed using the [Twitch Launcher](https://www.twitch.tv/downloads) After you install that, Start the Twitch Launcher > Click on "MODS" top navigation > Minecraft > Browse Modpacks > Search for "DigSite" > Install
* DigSite can also be installed with [MultiMC](https://multimc.org) but that is usually a much more technically challenging for anyone who has never used MultiMC before. So [Twitch Launcher](https://www.twitch.tv/downloads) is the recommended launcher.

## I can't find the modpack install when I search for "Dig Site"
* Use "DigSite" without a space when you search and the pack will show up. The curseforge search system doesn't do fuzzy matching. 

## The pack won't download or some mod fails to download
* Curse Forge often has temporary issues where files can not be downloaded. Try again (and keep trying if needed) in a few minutes. Unfortunately, this can take some time to clear.

# Launch Issues:

## If you are seeing an error that says: "Failed to download file, the file contents differ from what was expected. Name: jna-4.4.0.jar"

* This is a known Minecraft bug. Follow these instructions to fix: https://youtu.be/xAnj0aVDT1A

## I can't click play to start launching the pack or the game crashed during the load.
* Check your curse launcher settings is set to Native Launcher. Twitch Launcher > Settings > Minecraft > Launcher > Launcher Method: Native Launcher

## If you get an error that says: "System Can't Find Specified File" when launching pack
* Reinstall twitch: https://www.reddit.com/r/Twitch/comments/8kslnx/error_the_system_cant_find_the_specified_file/

# Crash Issues:
## My game crashed
* Try to reload it. Modded Minecraft is held together with duct tape and bubble gum. Crashes will happen from time to time.
## My game keeps crashing even after I reloaded it, I can't get it to stop crashing
* Please report it here: [DigSite Issues Log](https://github.com/wideblaze/DigSite/issues). Please use [Pastebin](https://pastebin.com) or similar service to upload logs (latest.log) to issue report if you do not get a link from the crash screen.

# Lag Issues:
## My Computer is a Potato
* DigSite minimum recommended RAM is 4GB
* However, it's a fairly lightweight pack and can run on as low as 2GB if you modify your video settings.
### Video Settings for potatoes:
* Particles: Minimum
* Graphics: Fast (Instead of fancy)
* Render distance: lower
* Clouds: off
* Smooth Lighting: Minimum
* Turn off minimap when not using

# Modpack Bugs:
## I found a bug!
* Please report it here: [DigSite Issues Log](https://github.com/wideblaze/DigSite/issues)

# Multi-player Server Issues:
## How do I install the DigSite server?
* Easiest option is to find a provider such as [Akliz](https://www.akliz.net/wideblaze) that has a [DigSite Server 1-click install](https://www.akliz.net/wideblaze).
* Do it yourself: Download the DigSiteServer from the additional files on [CurseForge](https://www.curseforge.com/minecraft/modpacks/digsite/files) unzip, and read the [settings info](https://github.com/wideblaze/DigSite/blob/master/server-source-files/DigSite-README.md) and [install instructions](https://github.com/wideblaze/DigSite/blob/master/server-source-files/ATM-README.md)

## Can't I just use "Open to LAN" instead of running a server?
* Yes. If everyone is playing on the same network.
* Yes. If you set up [port forwarding](https://www.howtogeek.com/289994/how-to-share-your-minecraft-game-over-the-internet/) if your friends are connecting across The Internet.
* Note: The cons for doing this are: 1) you have to run it on your computer, 2) if you close Minecraft on your computer the game will not be available to other players, 3) your computer performance may be impacted, 4) it may lag for other players

## Can't I just use Hamachi instead of running a server?
* It's possible. The recommendation is to use a server [and do port forwarding if running on your home computer] instead of Hamachi. It's up to you to decide if Hamachi (or like product) is a better choice for you. 
* My take is that Hamachi 1) requires installing additional proprietary software, 2) non-trivial [security concerns,](https://en.wikipedia.org/wiki/LogMeIn_Hamachi#Security) 3) You really need to trust the people you give access to, 4) limit of 5 computers connecting (free version), 5) it was created for VPNs and opens more access to your network than port forwarding
* [Gamepedia Tutorials/Hamachi connection LAN](https://minecraft.gamepedia.com/Tutorials/Hamachi_connection_LAN)

## I can't start my server
* Check server logs for clues:
```
logs/lastest.log       (primary log file for server, this is where to look)
logs/debug.log         (additional info may be found here)

logs/serverstart.log   (if you are using the provided script)
```
it may be helpful to delete all logs and try to start the server again in order to reduce the size of the logs to review
* check to make sure there is available disk space and memory
* If you are using a server provider, please contact them for support on server start issues

## I can't connect to my server
* Check that your server is running
* Check that you have the correct IP / port #
* Check to see if other people can not connect in order to determine if it is just you

## I get disconnected when I try to connect
* Make sure the client and server version match exactly
* Make sure you are whitelisted / not banned
* Check to make sure server is not lagged out (cpu/memory)
* Check server logs for clues
* Try restarting server

## My friends can't connect to the server on my home computer
* You need to set up your home network to port forward so they can connect. [Google how to do this.](https://www.google.com/search?q=setup+minecraft+server+port+forward)
* Once setup, you can check that port forwarding is working with this tool: [Open Port Check Tool](https://www.yougetsignal.com/tools/open-ports/) 

## The map is a random location, not the DigSite Quest Map

* ALTERNOS users: The DigSite installer at Alternos does not install the world. You will have to do that yourself. 1) Create a zip of the DigSite template dir 2) upload to alternos https://www.youtube.com/watch?v=01UzrsP589E
* ALL Others: This happens if the "world" directory is not named "world" when the server is first started. It generates a random world. This happens because some server provider 1-click installs name it "world-new" in order to not overwrite an existing world. Verify you have both a "world" and "world-new" directory. Then be sure the server is stopped. Then delete "world" directory or rename it. Finally, rename "world-new" to "world" and then restart server.  
* If you uploaded the pack yourself, make sure the upload process completed correctly



## How do I become admin on my DigSite server?
* Start your server. From the server console type "op <your_user_name>". You can now switch to creative mode and run server commands. You do not need to restart server for this to take effect.

# I didn't find the answer to my problem on this page
## Ask your question on the [DigSite Discord.](https://discord.gg/HZgrxSm) 
* For best results, just ask the question directly, do not ask if you can ask a question. 
* Please allow time for a response, people will try to help when they can.