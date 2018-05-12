**Instructions below require that you have already hooked into the MiniLobby API.**

Now that you have hooked into the MiniLobby API, you are able to gather all sorts of information about the plugin and what is going on inside of it. This tutorial will show you how to gather different types of information and use it in your own project.

## Table of Contents
1. [Gathering configuration information](https://github.com/RednedEpic/MiniLobby/wiki/Gathering-information-from-MiniLobby#gathering-configuration-information)
2. [Gathering cosmetics information](https://github.com/RednedEpic/MiniLobby/wiki/Gathering-information-from-MiniLobby#gathering-configuration-information)
3. [Gathering song information](https://github.com/RednedEpic/MiniLobby/wiki/Gathering-information-from-MiniLobby#gathering-song-information)

## Gathering configuration information
You are easily able to access the MiniLobby configuration with `MiniLobby.getLobbyConfiguration()`. The configuration class contains all of the information inside the configuration. Within this lobby configuration class, you are also able to set different options if you please. An example is shown below:

![Config Information Example](https://image.prntscr.com/image/hu8twnHKRdOlBfDTrUnyCA.png)

## Gathering cosmetics information
You can easily gather information about cosmetics per-player or just gather general information (ex: cosmetic name, cooldown, etc.). MiniLobby has its own system with gathering this information by creating an external player class called **MiniPlayer**. To get **MiniPlayer** from just the normal Bukkit **Player**, you can use `MiniPlayer.getPlayer(player)` and not only have access to cosmetic information but most everything that involves the player in MiniLobby. 

To get information regarding cosmetics, type `MiniLobby.getPlayer(player).getGadgetManager()` to get the **Gadget** manager or type `MiniPlayer.getPlayer(player).getEffectManager()` to get the **Effect** manager. With this you can get or set either the players **Gadget** or **Effect**. 

You are also able to get a **List** of all the registered cosmetic type through the cosmetic manager through a static method. You can use `EffectManager.getRegisteredEffects()` or `GadgetManager.getRegisteredGadgets()`. With this, you can cycle through the different cosmetics or add new cosmetics regarding the cosmetic type. You can read more information on how to add your own **Gadgets** [here](https://github.com/RednedEpic/MiniLobby/wiki/Creating-your-own-Gadgets) or **Effects** [here](https://github.com/RednedEpic/MiniLobby/wiki/Creating-your-own-Effects).



## Gathering song information
Gathering song information is very similar to accessing **Gadget** or **Effect** information. Start off by writing `MiniLobby.getPlayer(player).getMusicManager()`. You can easily get information from this class such as: if a player is receiving a song, get the song(s) currently being played for the player, if the player has lyrics enabled, get their volume. You are also able to toggle lyrics, set the player volume, set the playing song(s), and stop the song(s) playing for the player.