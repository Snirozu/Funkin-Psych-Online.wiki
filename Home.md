# Dev Build
The latest dev build can be downloaded from the Nightly Link [here](https://nightly.link/Snirozu/Funkin-Psych-Online/workflows/main/main)!

# FAQ
Here are the most frequently asked questions!
<details>
<summary> Playing Questions </summary>

### I can't play the game on my Mac! (The application can't be opened)
> 1. Open up the Terminal,
and input this command there:
`chmod -R 775`
> 2. Upon entering this command, drag your Psych Online app in to the Terminal application, then press enter. 
> > 2.1. A popup may show up prompting you to install Rosetta, if it appears, allow it to install.
> 4. Make sure you verify the app in Settings > Privacy & Security. Allow it, wait for the game to load in and open, and you should be good to go!

> ***NOTE: If you have your Psych Online application in the Finder > Downloads and it won't work, try having it be moved on to Applications.***

> *This guide was written by https://twitter.com/noahwrshkhy!*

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
</details>
<details>
<summary> Dev Questions </summary>

### When will the Mobile Port be released?
> We will be starting to work on it in the summer!

> > But... there are already existing ports??? 
<details>
<summary> Well... </summary>

> People who made these ports never reached out to me, and never made a pull request or anything like that so they could contribute their port.

> Well, there was once a port that was approved by me, that port was made by a specific individual (not saying their name because attention), and let's just say they did a very disgusting thing, got outed by many fellow Haxe programmers, got covered by Funkin Crew programmers, and that person got away with everything!

> But what does this have to do with no more official ports?

> I want this code to be owned by me so this shit doesn't happen again.
</details>

### Will you move to CNE, V-Slice, Nightmare Vision, FPS Plus, Sarv Engine?
> No... or maybe yeah?

> ...

> Nah, scratch that. 

### Why Psych Engine and not X?
> V-Slop; Unstable API, mods break with each new update, very barebone engine in contrast to its funding and the team size that is "working" on it, generally a bad engine as of now.

> CNE; Is very much not finished yet, sure it is a good engine for what it does but as i've said it's not finished. Once it's going to be in a better state I'll much rather move to it than V-Slice.

> Any other engine; Its weak popularity.

> 

> Psych Engine in comparison to these two is a finished engine requiring a lot less work and merging conflicts, is used in most mods, and the updates didn't break the mods as much as the previous two.

### WHY IS THIS MOD SO BUGGY!!!???
> WHY WON'T YOU CONTRIBUTE YOUR OWN FIX?

> But seriously, Psych Online is not my job, I'm doing it for fun and I want it to stay that way. I try to fix all of the bugs that i can but some are much harder to fix.

### When is FPv5?
> Server-side replay calculations are currently in development, but it became a bit complicated to do so I'm not doing anything for... honestly I don't know what time.

> If you would like to help with it it's on the Psych-Online-Server repo in the admin.ts file.

> Anyway... the answer is idk.

</details>
<details>
<summary> Compiling Questions </summary>

### "Unexpected ." Exception
> Update Haxe.
### "Type not found..." Exception
> Make sure to install the proper libraries and versions of them. The libraries and their versions are listed in the `hmm.json` file. You can use `hmm install` to install them or manually using HaxeLib command `haxelib install <library> <version>`. Restarting the OS is recommended after installing all of the libraries.
</details>

## Mods
Mods are regular Psych Engine mods with a `mod_url.txt` which tells the other player which URL they should download in order to get that mod!
The best way is to get them from the in-game downloader, there you can search GameBanana mods or enter URLs into the search bar and install them directly to the game! <br>
Alternatively, you can do it the old-fashioned way (https://www.youtube.com/watch?v=fHadYFdeYoI) (not recommended!)

<details>
<summary> Setting URLs for a Mod/Skin </summary>

#### Instructions: <br>
Go to the Setup Mods option in the Online Settings Menu and paste the DIRECT download link into the option labeled after that mod <br>
MEGA links will probably not work!

### Upload Sites
#### Recommended
* [**Google Drive**](https://drive.google.com/drive/) (Downloads from GDrive are always really fast, so this is the best to use!)
* [**Newgrounds Dumping Grounds**](https://www.newgrounds.com/dump/)
* [**Catbox**](https://catbox.moe/)
#### **Not** Recommended _(or will not work)_
* **Discord** - Discord attachments will expire.
* **[GameBanana](https://gamebanana.com/)** - Depending on the server's mood, the download speed can sometimes be slow or decent. If you do upload your skin there, please do it only with assets that you've created to avoid being banned.
#### **AVOID**
* **MediaFire** - While this mod partially supports downloads from this source, they can't be guaranteed to work because the webscraping method is used to fetch the file.
</details>

## Skins
Skins are Psych Engine characters that are two character datas for both the Boyfriend's side `character_name-player` and Dad's side `character_name`. <br>
They can then be bundled in any type of Psych Engine modpack!

<details>
<summary> Creating Basic Skin / Psych Character </summary>

#### Instructions: <br>
Create a new character inside the editor and make two versions of it, the first should be for the Opponent and the second for the Player. <br>

**Available Suffixes:**
- Left Side (Dad): `(empty)`, `-left`, `-opponent`
- Right Side (BF): `-player`, `-right`, `-playable`

⚠ **Important:** These two created characters should be placed in the "characters/" directory INSIDE of your newly created modpack.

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
</details>

<details>
<summary> Online Character Animations! </summary>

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
</details>

<details>
<summary> Adding Character Mixes </summary>

#### Instructions: <br>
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
</details>

## Modding API
Here is the documentation for the Psych Online Lua scripting API.
<details>
<summary> Methods </summary>

#### List: <br>

* `sendMessage(type:String, message:Dynamic):Void`

> Broadcasts a custom message to all players.

* `sendMessageTo(toSID:String, type:String, message:Dynamic):Void`

> Send a custom message to a player with `toSID` id.

* `playsAsBF():Bool`

> Checks whether or not you play on the right side.

* `isRoomOwner():Bool`

> Checks whether or not you are the owner of the current room

* `hasRoomPerms():Bool`

> Checks whether or not you have Host permissions

* `isRoomConnected():Bool`

> Checks whether or not you are connected to a room <br>
> Check this for `true` before you use the Online API functions!

* `getStateSong():String`

> Returns the name of the current song, set by a Host

* `getRoomState():`[Room](https://github.com/Snirozu/Funkin-Psych-Online/blob/main/source/online/backend/schema/Room.hx)

> Returns the room state object.

* `listPlayers():Array<String>`

> Returns a list with SIDs of every player.

* `listPlayersBySide(isBf:Bool):Array<String>`

> Returns a list with SIDs of every player depending on their side.

* `getPlayerSelf():`[Person](https://github.com/Snirozu/Funkin-Psych-Online/blob/main/source/online/backend/schema/Person.hx)`->`[Player](https://github.com/Snirozu/Funkin-Psych-Online/blob/main/source/online/backend/schema/Player.hx)

> Returns an object that holds information about your player in the room.

* `getPlayerSelfSID():String`

> Returns your room SID

* `getPlayer(playerSID:String):`[Person](https://github.com/Snirozu/Funkin-Psych-Online/blob/main/source/online/backend/schema/Person.hx)`->`[Player](https://github.com/Snirozu/Funkin-Psych-Online/blob/main/source/online/backend/schema/Player.hx)

> Returns an object that holds information about a room player with SID: `playerSID` in the room.

* `getPlayerAccuracy(playerSID:String):Float`

> Returns the note accuracy of a room player, between 0 to 100.

* `getPlayerRating(playerSID:String):String`

> Returns the full combo rating of a room player.
</details>
<details>
<summary> Events </summary>

#### List: <br>

* `onCustomMessage(sid:String, message:Array<2>[type:String, message:Dynamic]):Void`

> Called when a player with SID: `sid` sends a custom message to you.

* `onPlayerPing(sid:Float, ping:Int):Either<Void, FunkinLua.Function_Stop>`

> Called before the score gets updated in your game. <br>

* `onPlayerBotplay(sid:Float, value:Bool):Either<Void, FunkinLua.Function_Stop>`

> Called before online botplay text gets displayed in your game. <br>

* `onPlayerNoteHold(sid:Float, value:Bool):Either<Void, FunkinLua.Function_Stop>`

> Called before `character.noteHold` variable gets updated in your game. <br>

* `onMessageStrumPlay(sid:String, message:Array<3>[anim:String, strumIndex:Int, resetAnim:Bool]):Either<Void, FunkinLua.Function_Stop>`

> Called before your game registers that a player with SID: `sid` plays an animation on some strum note.

* `onMessageCharPlay(sid:String, message:Array<3>[anim:String, gfNote:Bool, specialAnim:Bool]):Either<Void, FunkinLua.Function_Stop>`

> Called before your game registers that a player with SID: `sid` plays an animation on their character.

* `onMessageNoteHit(sid:String, message:Array<3>[time:Float, noteData:Int, isSustainNote:Bool, ?ratingImage:String, ?noteType:String, ?noteIndex:Int, ?mustPress:Bool]):Either<Void, FunkinLua.Function_Stop>`

> Called before your game registers that a player with SID: `sid` hits a note.

* `onMessageNoteMiss(sid:String, message:Array<3>[time:Float, noteData:Int, isSustainNote:Bool]):Either<Void, FunkinLua.Function_Stop>`

> Called before your game registers that a player with SID: `sid` misses a note.

* `onMessageStartSong():Either<Void, FunkinLua.Function_Stop>`

> Called before the game starts the intro countdown.

* `onMessageEndSong():Either<Void, FunkinLua.Function_Stop>`

> Called before the game ends the song.

* `onRecalculateRatingPlayer(sid:String):Either<Void, FunkinLua.Function_Stop>`

> Called before the game recalculates the rating of a player with SID: `sid`.

* `onUpdateScoreTeam(isRight:Bool, miss:Bool):Void`

> Called after the game updates the score text of a team, if Teams Mode is enabled.

* `onUpdateScorePlayer(sid:String, miss:Bool):Void`

> Called after the game updates the score text of a player, if Teams Mode is disabled.

</details>