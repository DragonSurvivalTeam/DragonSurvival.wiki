■ The greatest help you can give to the project is moral support and kind words. This is the most important thing that will keep us working and investing our time into this project. It will be difficult to help us with something very global, because quite a lot of it requires deep programming knowledge, but there are a lot of things that each of you can help with if you want to. Your help will free up your time for development.

# ● General Help

* **Localization** mod
* Reviews, guides, article additions, fanarts, and other content.
* We get a lot of **questions** from players and about 90% of those questions are repeated. Help us if you've read the development diary, wiki and discord or just know the answer.
* Help in **testing.** We wouldn't know about problems if no one told us about them. Send all bug reports [here](https://github.com/DragonSurvivalTeam/DragonSurvival/issues).
* Financial support - [Patreon](https://www.patreon.com/blackaures) and [Boosty](https://boosty.to/black_aures).

# ● Help from artists

■ **Animation** (GeckoLib + BlockBench)
- New dragon emotions
- New body types, without changing the model.

■ **Textures**
- More parts for the dragon editor
- Alternative armor options for mods
- More doors or altars

# ● Help from programmers

■ At the moment we have no programmer and the "code" is handled by an artist. If you have any ideas and suggestions, you can send commits here with a detailed description of what you want to add. I would be very grateful for help with fixing bugs and adding new features listed in [Trello](https://trello.com/b/TkWoD0V3) and [Issues](https://github.com/DragonSurvivalTeam/DragonSurvival/issues).

■ Porting - ask about it in private messages. The license does not allow any copies or ports without owner permission.

# ● Localization

■ Required: [NotePad++](https://notepad-plus-plus.org/downloads/). Not required for [Crowdin](https://dragonsurvivalteam.crowdin.com/dragonsurvival).

■ **Main language**: Russian. English is updated worse and may have inaccuracies, but you can use this for basic translation. If you have a desire to help translate Dragons Survival into your native language, feel free to do so! Check out the currently available languages here: [Link](https://github.com/DragonSurvivalTeam/DragonSurvival/tree/v1.18.x/src/main/resources/assets/dragonsurvival/lang). 

■ Remember that we are constantly updating mods and localization will also require constant updates. We do not want to use automatic translation, because it leads to a large number of typos. If a translation has not been updated for a long time, we mark it as irrelevant and turn it off. Any help with this would be appreciated. Localization is very hard work! Get ready for the fact that you have to translate a lot of text.

1. Download any file from this [folder](https://github.com/DragonSurvivalTeam/DragonSurvival/tree/v1.18.x/src/main/resources/assets/dragonsurvival/lang). We advise you to use the Russian translation. This is the developer's native language.
1. Open it with a program (for example, [NotePad++](https://notepad-plus-plus.org/)) and translate the text, which is in quotation marks.
1. Note 1: Don't touch --food--
1. Note 2: Do not use any characters like " or '
1. Note 3: Never forget the commas at the end of each name
1. Rename the file according to local code of your language. You can see list of all local code here: [Minecraft Wiki](https://minecraft.fandom.com/wiki/Language)
1. You can check the translation inside the game using the resourcepack (assets\dragonsurvival\lang\en_us.json)
1. After saving, just send this file for BlackAures#7759.
1. An [example](https://github.com/DragonSurvivalTeam/DragonSurvival/blob/v1.18.x/src/main/resources/assets/dragonsurvival/lang/ru_ru.json) of what a localization might look like.

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063304979147931739/image.png?width=724&height=638" />
</p>

***

■ In addition to the manual translation update, there is a more advanced version - [Crowdin](https://dragonsurvivalteam.crowdin.com/dragonsurvival). You must register and then you can offer your translations in a more convenient and automatic format.

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063304573277704272/image.png?width=1346&height=676" />
</p>

***

# ● Create a new emotion

■ Required: [NotePad++](https://notepad-plus-plus.org/downloads/), [Blockbench](https://www.blockbench.net/), [Geckolib Plugin](https://www.blockbench.net/plugins/animation_utils)

■ **Emotions** are an important part of player-roleplay. You can see emotions when you open chat (default is T). Your character will be stationary during the animation, but can eat, jump and fly. You can create your own emotes. All players with the same resourcepack will see these animations, because when you run an animation, the other player's computer checks for animations with the same name. This requires knowledge of resourcepacks and json. Let your imagination run wild! 

■ The stages of creating a new emotion:

1. **Animation.** The first thing you need to do is create the animation itself using BlockBench and Geckolib Plugin. If you are an experienced Blockbench user this will not be a serious problem for you, but if you are a new user I suggest you read [their guide ](https://www.blockbench.net/wiki/guides/bedrock-modeling#creating-an-animation). 
1. **Register.** After you save the animation, you need to register it in Emotes. Give it a name (you don't have to use localization keys, you can just write "Sit" instead of "ds.emote.sit"), choose the name you wrote in the animation file, specify whether it will be looped and whether the neck is fixed. Look at how the other emotions are registered in the emotion file.
1. **Check.** Make a resource pack for these two files (dragon.animations.json + emotes.json) and enter the game. In the list of emotions should appear the one you registered. Check to see if it works.
1. **Share.** If everything works correctly, you're doing great! But I should warn you right away that this is the most difficult quest. Don't get upset if something doesn't work and ask me ^^

■ Emotion creation consists of two files:

*  [dragon animation](https://github.com/DragonSurvivalTeam/DragonSurvival/blob/v1.18.x/src/main/resources/assets/dragonsurvival/animations/dragon.animations.json) (main\resources\assets\dragonsurvival\animations\dragon.animations.json)
*  [emotion registration](https://github.com/DragonSurvivalTeam/DragonSurvival/blob/v1.18.x/src/main/resources/assets/dragonsurvival/emotes.json) (main\resources\assets\dragonsurvival\emotes.json)

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063284675038171206/image.png?width=1249&height=676" />
</p>

***

■ Most of the settings you see in the game are:

* name - name that players see. You can just write "Sit" instead of "ds.emote.sit". Because the last option is required for localization.
* animation - animation name from dragon.animations.json
* loops - if true, plays indefinitely
* locksHead - if true, the dragon's head will be strictly fixed and will not rotate. In some animations, the moving head looks extremely strange.
* thirdPerson - if true, prohibit viewing first-person animations
* [requerements] type - type of dragon that will be able to use this animation. Example: type
* [requerements] age - growth stage that will be able to use this animation. Example:
* duration - animation/sound duration. If empty, 1x multiplier will be used (standard animation speed)
* blend - smooth blending between animations. To connect the two animations. For example tongue + sits.
* mirror (xPos, yPos, zPos)

■ Separate category for sound emotions:

* key - sound name. If you create your own sound, it must be registered separately with a code.
* interval - delay between two portions of sound
* volume - just how loud this animation is heard by others.
* pitch - sound modifier to make it more subtle or bassy

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063273901012025385/image.png?width=411&height=426" />
</p>

***

■ To make your emotes public, send them to me and I will add them in the next patch if they are done correctly.

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063278334764662784/image.png" />
</p>

***

# ● More customization for editor
■ Required: [NotePad++](https://notepad-plus-plus.org/downloads/), [Blockbench](https://www.blockbench.net/), any graphic editor.

■ You can expand the range of **Dragon Editor** parts. To do so, it is important to follow the following rules:

1.  **Uniqueness.** Each dragon species has its own unique set of textures and you should not deprive them of their individuality. 
1.  **Lore.** A sea dragon has different colored eyes according to the lore, a forest dragon is made up of plants, and a cave dragon is rocks. Don't change details like that.
1. **Double-check.** Triple-check for translucent pixels. Always paint with a brush with 100% transparency. 
1.  **Separate.** You don't need to connect horns to the body or ridges to spikes. Any details must fit into the exact category. 
1.  **Title.** Check what the other parts are called and set the correct numbering. Each part should have a localization key (I can make one myself if you don't know how).
1.  **Extras.** For this, the same rules apply as for creating a skin.

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063318910566408303/image.png?width=1247&height=676" />
</p>

***

■ How do you make new dragon parts:

1. **Create a texture.** To create the dragon part texture use this [model](https://drive.google.com/file/d/1AU1mRFlEVA7DVdIfSwe-A_qLYHf2lCUZ). Just draw it the same way you would if you were drawing skin.
1. Save and rename your texture as [here](https://github.com/DragonSurvivalTeam/DragonSurvival/tree/v1.18.x/src/main/resources/assets/dragonsurvival/textures/dragon/custom).
1. Check in-game with the texture pack (src/main/resources/assets/dragonsurvival/textures/dragon/custom/your_texture_name + src/main/resources/assets/dragonsurvival/customization.json). You will need to properly register a new texture, but if you are not good at it and just want to draw - send a ready texture to the developer, I will add it myself.

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063322171293847693/image.png?width=578&height=676" />
</p>

# ● Armor compatibility

■ Required: [Blockbench](https://www.blockbench.net/), any graphic editor.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/32610465/198829627-8e376ad2-bed9-4095-bc2d-36a098a384b7.png" />
</p>

***

■ You can check existing compatibilities [here](https://github.com/DragonSurvivalTeam/DragonSurvival/tree/v1.18.x/src/main/resources/assets/dragonsurvival/textures/armor).

* Only for 1.18.2 - 1.4.30+ ds version;
* Curios support;

■ You have the ability to create a unique look for armor from other mods with texture packs. We can add your textures to the mod or you can just use it for your modpacks. An [example](https://drive.google.com/file/d/1kBFr7ZmngC64FyW8cvztjqkGgx24uPLL/view?usp=share_link) of a finished texture pack. For this, the same rules apply as for creating a skin.

1. Suppose we want to make a unique armor texture for Sea Dwellers mod.
1. Create a texture. Use [this model](https://drive.google.com/file/d/19v3r8P1A7kYPyh8FHK7168BG8JR7LVSt) to create an armor texture for the dragon.
1. Find the id of the armor you want to add. To do this you need to press F3+H and hover over the item. At the bottom it will say something like "seadwellers:depth_chestplate".
1. Create an archive for the texture pack with the following folders: "assets\dragonsurvival\textures\armor\seadwellers". Or just edit a [ready-made](https://drive.google.com/file/d/1kBFr7ZmngC64FyW8cvztjqkGgx24uPLL/view?usp=share_link) one. To do this, you will need an archiver program (like [7-zip](https://www.7-zip.org/)) and a basic knowledge of how to work with them.
1. Put your texture in the folder "seadwellers". The texture must be called exactly as it is written in the item id ("depth_chestplate.png")
1. Add texturepack to the game (folder "resourcepacks").
1. Include a texture pack in the game. In the game settings, move your texturepack to the right.
1. Check.

***

<p align="center">
  <img src="https://static.wikia.nocookie.net/dragons-survival/images/e/e5/How_armor.png/revision/latest/scale-to-width-down/1000?cb=20221101054301" />
</p>

***

■ "_How do I add my texture to the mod officially?_" Yes. Just contact BlackAures#7759. I will add your texture for all if it meets these parameters:

* Looks good quality
* Looks like the original armor

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063099556339925062/unknown.png?width=569&height=466" />
</p>

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1064101733741113364/NewCanvas2.png?width=1440&height=337" />
</p>

***
