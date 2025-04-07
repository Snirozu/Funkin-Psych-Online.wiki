# Downloads
| Psych Engine <br> Version | Stable Builds | Dev Builds | Source Code |
|---|---|---|---|
| 0.7.1h | [GitHub Releases](https://github.com/Snirozu/Funkin-Psych-Online/releases) | [Nightly Link](https://nightly.link/Snirozu/Funkin-Psych-Online/workflows/main/main) | [Github Repository](https://github.com/Snirozu/Funkin-Psych-Online) |

# FAQ
## Playing Questions
### When downloading a mod from the host the mod re-downloads again and doesn't get recognized by the game!
> Check if the host has the same chart path and data and mod directory name

> Or the Host should re-verify the mod in the mods menu
### How do I import a mod to this engine?
> Via the Mod Downloader, installing mods by dragging and dropping modpacks to the mods folder is not recommended and can cause issues.
#### Can I use EXEcutable mods?
> Yes, they will be automatically ported by the engine.
### How can I host the game by myself?
> Launch the `run-server.bat` batch file in the same directory where you launch the game, follow the steps to install the required server components and that should launch the server!

> The other player should connect to `ws://localhost:2567` (if you're playing locally). If you want to expose the server to the internet or just one person then you can use port forwarding tools like [Hamachi](https://vpn.net/) or [Ngrok](https://ngrok.com/).
### Why do I get blocked from the server? (`*.onrender.com` Server)
> That means the server is down.

> The server is hosted on a free host (render.com) that puts inactive servers to sleep, when someone wakes up the server by sending something to it the server takes about one and a half minutes to launch again. If the server doesn't respond for longer than 3 minutes then probably the hosting is down.
## Compiling Questions
### "Unexpected ." Exception
> Update Haxe.
### "Type not found..." Exception
> Make sure to install the proper libraries and versions of them. The libraries and their versions are listed in the `hmm.json` file. You can use `hmm install` to install them or manually using HaxeLib command `haxelib install <library> <version>`. Restarting the OS is recommended after installing all of the libraries.

## Mods
Mods are regular Psych Engine mods with a `mod_url.txt` which tells the other player which URL they should download in order to get that mod!
The best way is to get them from the in-game downloader, there you can search GameBanana mods or enter URLs into the search bar and install them directly to the game! <br>
Alternatively, you can do it the old-fashioned way (https://www.youtube.com/watch?v=fHadYFdeYoI) (not recommended!)

## Setting URLs for a Mod/Skin
Go to the Setup Mods option in the Online Settings Menu and paste the DIRECT download link into the option labeled after that mod <br>
MEGA links will probably not work!

### Upload Sites
#### Recommended
* [**Google Drive**](https://drive.google.com/drive/) (Downloads from GDrive are always really fast, so this is the best to use!)
* [**Newgrounds Dumping Grounds**](https://www.newgrounds.com/dump/)
* [**Catbox**](https://catbox.moe/)
#### **Not** Recommended _(or will not work)_
* **Discord** - Discord attachments can expire.
* **[GameBanana](https://gamebanana.com/)** - Depending on the server's mood, the download speed can sometimes be slow or decent. If you do upload your skin there please do it only with assets that you've created.

## Skins
Skins are Psych Engine mods that contain files with custom characters!

### Creating Skins 
#### Instructions: <br>
Create a new character inside the editor and make two versions of it, the first should be for the Opponent and the second for the Player. <br>
⚠ **Important:** The Opponent character should be named after your skin and The Player character should have the suffix "-player" after its name. <br>
These two created characters should be placed in the "characters/" directory INSIDE of your newly created modpack.

⚠ **Important:** To make your skin available for other people, upload a zip file with your skin mod-pack inside of it to some [cloud storage service](#upload-sites), then redownload your skin from the Mod Downloader menu by pasting the URL of that uploaded zip file.

<div align="center">
<b> Also, there's a video tutorial on how to make a skin: <a href="https://www.youtube.com/watch?v=0XT2vKgB-Aw"> https://www.youtube.com/watch?v=0XT2vKgB-Aw </a> <b> <br>
<a href="https://www.youtube.com/watch?v=0XT2vKgB-Aw"><img src="https://img.youtube.com/vi/0XT2vKgB-Aw/mqdefault.jpg"></a>
</div>

### The File Hierarchy should look like this.
```
╚ Psych Online/
 ╚ mods/
  ╚ Skin Mod/
   ╚ characters/
    ╚ characterName.json
    ╚ characterName-player.json
   ╚ images/
    ╚ characters/
     ╚ characterImage.png
     ╚ characterImage.xml
   ╚ mod_url.txt
```

### Custom Animations!
#### General
* `taunt` for skin taunt animation, if ALT is pressed (in some states), the animation becomes `taunt-alt`. (Fallbacks to `hey`)
#### Results Screen
* `resultsIdle` for the "prepare" animation. (Fallbacks to `idle`)
* `win` for the winning animation. (Fallbacks to `hey`)
* `lose` for the winning animation. (Fallbacks to `hurt`)
* `tie` for the tie animation. (Fallbacks to `hurt`)
* `winLoop` for an animation that plays after the `win` animation.
* `loseLoop` for an animation that plays after the `lose` animation.
* `tieLoop` for an animation that plays after the `tie` animation.
#### Skin Select
* `spawn` for the animation that plays when the "static man" switches to this character.

### Adding Character Mixes
To add custom mixes to your character, first you need to create a list of songs that you want to overwrite, so to do that, create a `characters_weeks/` folder in your character's mod folder, and then in it, a .json file with the name of your character.

In the `characters_weeks/character.json` file write:
```jsonc
{
	"songs": [ // list of songs to overwrite
		["YOUR SONG NAME", "LIST OF DIFFICULTY NAMES TO OVERLOAD"], // format
		["Fresh", "Easy,Normal,Hard"], // example use
		["Dad Battle", "Hard"] // remember not to leave a comma in the last item!
	]
}
```

For reference, this is how Pico's `characters_weeks/pico.json` looks: *(as of 0.11.5)*
```jsonc
{
	"songs": [
		["Bopeebo", "Easy,Normal,Hard"],
		["Fresh", "Easy,Normal,Hard"],
		["Dad Battle", "Hard"],
		["Spookeez", "Easy,Normal,Hard"],
		["South", "Easy,Normal,Hard"],
		["Pico", "Easy,Normal,Hard"],
		["Philly Nice", "Easy,Normal,Hard"],
		["Blammed", "Easy,Normal,Hard"],
		["Eggnog", "Easy,Normal,Hard"],
		["Ugh", "Easy,Normal,Hard"],
		["Guns", "Easy,Normal,Hard"]
	]
}
```

And now, to add song charts and audios, create new song data files like you would normally do in Psych Engine, but after the song name, add a minus sign followed by a prefix of the name of your character. *(ex. "fresh-pico")* <br>
So for Pico it will look like this:
```
╚ data/
 ╚ fresh-pico/
  ╚ events.json
  ╚ fresh-pico.json
  ╚ fresh-pico-easy.json
  ╚ fresh-pico-hard.json
╚ songs/
 ╚ fresh-pico/
  ╚ Inst.ogg
  ╚ Voices-Opponent.ogg
  ╚ Voices-Player.ogg
```
⚠ **Important:** In the chart data, name the songs like the same way you would do with song files, **BUT** instead of using the minus sign before the prefix, use space. *(ex. "Fresh Pico")*

## Modding API
### Documentation
* `sendMessage(type, message)`

> Sends a message to the other player. <br>
These can be received by using the `onMessage(type, message)` Lua event.
* `playsAsBF()`

> Checks whether or not you play as the Player (Boyfriend)
* `isRoomOwner()`

> Checks whether or not you are the Owner of the current room
* `hasRoomPerms()`

> Checks whether or not you have Host permissions
* `isRoomConnected()`

> Checks whether or not you are connected to a room
* `getStateSong()`

> Returns the name of the current song, set by a Host
* `getStateFolder()`

> Returns the folder for the current song.
* `getStateDiff()`

> Returns the difficulty of the current song.
* `getStateModDir()`

> Returns the folder of the currently selected Mod
* `getStateModURL()`

> Returns the URL for the currently selected Mod
* `getStateIsPrivate()`

> Checks whether or not the current room is publicly listed.
* `getStateIsStarted()`

> Checks if the game has started.
* `isSwapSides()`

> Checks if the sides are swapped, (you probably should use `playsAsBF()` instead)
* `isAnarchyMode()`

> Checks if the Anarchy Mode is enabled

⚠ Below are Player related functions, Player 1 is always the Host, and Player 2 is the Joining player.
* `getPlayerScore(player:Int)`

> Returns Player `1`/`2` score.
* `getPlayerMisses(player:Int)`

> Returns Player `1`/`2` misses.
* `getPlayerSicks(player:Int)`

> Returns Player `1`/`2` sicks.
* `getPlayerGoods(player:Int)`

> Returns Player `1`/`2` goods.
* `getPlayerBads(player:Int)`

> Returns Player `1`/`2` bads.
* `getPlayerShits(player:Int)`

> Returns Player `1`/`2` shits.
* `getPlayerAccuracy(player:Int)`

> Returns Player `1`/`2` accuracy from `0` to `100`.
* `getPlayerRating(player:Int)`

> Returns Player `1`/`2` rating.
* `getPlayerName(player:Int)`

> Returns Player `1`/`2` name.
* `getPlayerHasLoaded(player:Int)`

> Checks if Player `1`/`2` is ready.
* `getPlayerHasEnded(player:Int)`

> Checks if Player `1`/`2` has ended the song.
* `getPlayerPing(player:Int)`

> Returns Player `1`/`2` ping in milliseconds.
* `getPlayerSkinMod(player:Int)`

> Returns Player `1`/`2` skin mod folder.
* `getPlayerSkinName(player:Int)`

> Returns Player `1`/`2` skin character name.
* `getPlayerSkinURL(player:Int)`

> Returns Player `1`/`2` skin mod URL.