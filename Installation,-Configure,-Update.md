■ When you've definitely decided to go to the light side of the dragons, it's time to **properly** install the modification!

# ● Installation

■ **Required:** Geckolib Library, Forge.

■ Curseforge automatically installs the necessary mods, but it's better to double-check everything yourself. Check the versions carefully. These instructions are valid for the latest versions of the mod. Before installing, be sure to read the descriptions of the last few patches. There may be important information there.

### - 1.16.5
1. Install [Forge 1.16.5](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.16.5.html) (**36.2.33+**). Just follow the installation instructions. It does not have to be a "stable version". Be sure to check this first.
1. Check [Curseforge](https://www.curseforge.com/minecraft/mc-mods/dragons-survival/files/all?filter-game-version=1738749986%3a70886) and download latest file DragonSurvival for 1.16.5. All updates are published by the developer only on this site and nowhere else.
1. Download forge version of [GeckoLib](https://www.curseforge.com/minecraft/mc-mods/geckolib/files) (only **3.0.93**) library for 1.16.5 to your computer. Your game will crash without this library. **Newer versions of Gecko will not work.**
1. Move these two files (DragonSurvival and GeckoLib) to the "mods" folder, which is located in the game folder or create it file manually. This folder appears after Forge is installed.
1. Launch the game and enjoy! If you have problems, read the instructions below.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/43911230/211746912-ddd5d946-9140-4ed5-a3cc-a3ae6557d1ec.png" />
</p>

***

### - 1.18.2
1. Install [Forge 1.18.2](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.18.2.html) (**40.1.80+**). Just follow the installation instructions. It does not have to be a "stable version". Be sure to check the recommended version in parentheses.
1. Check [Curseforge](https://www.curseforge.com/minecraft/mc-mods/dragons-survival/files/all?filter-game-version=1738749986%3a73250) and download latest file DragonSurvival for 1.18.2. All updates are published by the developer only on this site and nowhere else.
1. Download forge version of [GeckoLib](https://www.curseforge.com/minecraft/mc-mods/geckolib/files/all?filter-game-version=1738749986%3a73250) (**3.0.55+**). library for 1.18.2 to your computer. Your game will crash without this library.
1. Move these two files (DragonSurvival and GeckoLib) to the "mods" folder, which is located in the game folder or create it file manually. This folder appears after Forge is installed.
1. Launch the game and enjoy! If you have problems, read the instructions below.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/43911230/211746672-b868eabe-6f6e-4da4-9ff1-5b93ed784cc3.png" />
</p>

***

### - _"Mod doesn't work!"_

■ If Dragons Survival isn't working for you, it's 90% likely you've made a mistake here:

* Check that you have installed the **Forge version** of Geckolib. Please stop downloading Fabric/Quilt version!
* The mod only works on the specified versions of Forge and Geckolib. The instruction above specifies which versions work with the latest version of the mod.
* If you have a huge amount of mods, remove them and check on a clean version of the game. If everything is working, then look for what mod is causing a conflict. Below is a list of known incompatibilities with the DS.
* Make sure that you delete old configuration files. You can read where they are in the section "Configuration".
* Changed your config and now the game does not work? Make sure you didn't forget a ";" or "," somewhere.
* When upgrading from very old versions of the DS to new ones, remove saved_customizations.json. Also if you go between 1.18 and 1.16 you also need to delete this file. It is located in the main game folder near the folder "config".
* If that doesn't work for you, read what the crash file says (crash-reports folder). There may be an answer to the question "why isn't anything working", just read it carefully and pay attention to the references.
* Use [Github form](https://github.com/DragonSurvivalTeam/DragonSurvival/issues) to report a problem that you have not been able to solve on your own. I will always do my best to help you solve your problem. If your game crashes and you think it's related to DS just send in this form crash-report/log files and tell us what you did at that moment. Any server/host/launcher **necessarily** have the folder named "logs" (latest.log) and "crash-reports" (like crash-2022-03-22_19.35.22-client.txt). Just open this folders, sort the files by date and send us all the latest files.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/43911230/211746219-84d6086b-48b6-46af-8f09-644fb327a13f.png" />
</p>

***

# ● Incompatibility
■ Make sure there are no conflicts with other mods. Not many mods have problems with the DS, but they do. This is not a complete list.

### - **Mods**

* **Immersive Portals**  - dragon players become invisible in Nether.
* **Pokecube AOI** - ticking world crash when entering The End. [Fix](https://github.com/DragonSurvivalTeam/DragonSurvival/issues/58).
* **Dannys Expansion** - crash in altar.
* **Solpotato** - dragon skin disappears.
* **Tetra** - tools do not work with dragon claws.
* **Better Combat** - crash on start.
* **Waterlogged Redstone** - [crash](https://github.com/TheMillman/WaterloggedRedstone/issues/1)
* **Corail Tombstone** - crash after death if there were items in the claws. Use this mod for [graves](https://www.curseforge.com/minecraft/mc-mods/gravestone-mod).
* **So Many Enchantments** - noticeable lags with claws on the server.
* **Ensorcellation** - noticeable lags with claws on the server.

### - **Optifine** 

■ On **1.16.5** can create difficulties and visual bugs, which are solved by correct settings:

* Set "Performance"/" rendering areas " to "off" (cave dragon);
* Set "shaders" / "shader options" /"fog options"/ "underwater fog density" to 150-200 (sea dragon);
* Also turn off soft lighting if you have black shadows on nest.
* Lava Vision doesn't work on some shaders.

■ Optifine on **1.18.2** completely doesn't work and crashes. Use [Oculus](https://www.curseforge.com/minecraft/mc-mods/oculus) for shaders.

# ● Configuration

■ Don't like the loss of growth after a species change, the cost of magic, want to hold objects in your mouth? Welcome to the configuration! You can customize almost anything in our mod. We've put a tremendous amount of effort into this so you can play the way you like.

■ For a quick search use Ctrl + F in Notepad.

### - 1.16.5
* "**dragonsurvival-server.toml**" - all dragon type settings and 95% of mod settings. Located here: /[mapname]/serverconfig (for a server) or .minecraft/saves/[worldname]/serverconfig (for single play).
* "**dragonsurvival-common.toml**" - setting up magical predators and dragon hunters. Only exists for version 1.16, in 1.18 combined with the server config.
* "**dragonsurvival-client.toml**" - first and third person settings.
* "**saved_customizations.json**" - is responsible for all your saved appearance presets that you created in the Dragon Editor. Located in the ".minecraft\dragon-survival", not in the configs.

■ Starting with patch **0.8** (Treasure Update), you now have the ability to edit configs in game. Just go to your dragon's inventory and click on the gears at the bottom right. But it is better to use the change of config directly in the file. 

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1062659523636105266/2023-01-11_12.07.14213123.png" />
</p>
<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1062661736047579207/2023-01-11_12.18.02.png" />
</p>

***

### - 1.18.2
* "**dragonsurvival-server.toml**" - all dragon type settings and 95% of mod settings. Located here: /[mapname]/serverconfig (for a server) or .minecraft/saves/[worldname]/serverconfig (for single play).
* "**dragonsurvival-client.toml**" - first and third person settings.
* "**saved_customizations.json**" - is responsible for all your saved appearance presets that you created in the Dragon Editor. Located in the ".minecraft\dragon-survival", not in the configs.

■ Many points from dragonsurvival-common.toml have moved to dragonsurvival-server.toml.

■ Don't be afraid to experiment and customize these configurations to your liking!

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/43911230/211765161-f8e4441b-caa1-46bb-ac63-ed8360f76a80.png" />
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/43911230/211765602-a7b3314c-8113-42b9-84a8-654afbed6445.png" />
</p>
<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1062662085844140062/image.png" />
</p>

***

# ● Update
■ A few important things about updating the mod:

* Try to keep up with regular updates on [Curseforge](https://www.curseforge.com/minecraft/mc-mods/dragons-survival/files) or on [Discord](https://discord.com/invite/TZDyMyY). The CF Launcher sends notifications. All early versions appear in patreon discord first and if no bugs are seen, we add it to public access.
* Don't forget to delete old configuration files after each DS update if it is written in the update description.
* Make a backup of the save/server before upgrading. We try to check everything before we publish it, but there are still moments that we haven't had time to check.

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1062664294275231764/image.png" />
</p>

***

■ Always read the patchnotes (descriptions of updates) carefully before installing.

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1062664969600106577/image.png" />
</p>

***

# ● Moving appearance between saves
■ If you want to transfer a texture created in the Dragon altar to other servers or to another world, you need to do the following steps.

1. Close the game.
1. Replace file "saved_customizations.json" (delete the new one and move the old one).
1. Open the game and in the [altar](https://dragons-survival.fandom.com/wiki/Dragon_altar) select the slot with the correct appearance, save the result.

■ Transferring from 1.16 to 1.18 will not work. Also the transfer from some old versions to new ones does not work either.

***

<p align="center">
  <img src="https://user-images.githubusercontent.com/43911230/211762731-ca8c1624-84fe-4793-aa0a-74a7ccc75332.png" />
</p>

***

# ● How do I use Curseforge?
■ **Curseforge** is the main official site for most of the mods you know. Almost all authors publish their mods [here](https://beta.curseforge.com/minecraft/search?gameId=432&index=0&pageSize=20&sortType=1&classId=6). The main language of the platform is English. Curseforge has its own launcher and it is very convenient for me personally for several reasons:
1.  Most of the necessary libraries for mods is downloaded automatically. 
1.  Easy switching between any version of the game and modpacks.
1.  Launcher automatically notifies you of updates to mods.
1.  Protection against accidental downloading of inappropriate versions of mods.
1.  Quick and quality tech support in discord. Honestly, in 2 years I haven't had a single situation where they didn't help me with some very specific issue. ~~I hope nothing will change after I write this!~~

■ Of the minuses we can highlight the only lack of support for quick creation of the server and the fact that you can only play a **licensed copy** of the game (but download mods and modpack you can). You can install the Curseforge Launcher [here](https://download.curseforge.com/), and if you have problems with the installation, I suggest you look [here](https://support.curseforge.com/en/support/solutions/articles/9000196615-known-issues#install_launch). 

■ So, instructions on how to download Dragon Survival when you have installed the launcher:

1. When you open the launcher you will not have a modpack like I have in the screenshot. You will need to create a custom profile. The button at the top right.

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063072044838830110/111111.png?width=1440&height=544" />
</p>

***

2. You will get a window where you can choose a profile name (any), Minecraft version and Forge version. 

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063072046789177344/22222.png?width=633&height=676" />
</p>

***

3. This profile will appear in your list. Open it. There will be an "add content" button on the right. Click on it.

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063072046407491624/333333.png?width=1195&height=676" />
</p>

***

4. In the search enter the id (420799) or name (Dragon Survival) of our mod.

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063072046013235280/44444444.png?width=1078&height=676" />
</p>

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063072045623156796/55555.png?width=980&height=676" />
</p>

***

5. Go back to "My Modpacks", select your custom profile and click "Play". Curseforge Launcher will redirect you to the official Minecraft Launcher where you will need to log in (1 time). After that you are free to play! Important: The fact that Curseforge installs the libraries itself does not free you from having to check the installation instructions, because the CF installs the latest version of the library. Dragon Survival does not always work with the latest version.

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063072045254062160/666666.png?width=1185&height=676" />
</p>

***

# ● Installing the modpack

■ In this case, I will write about [Play As Dragon](https://www.curseforge.com/minecraft/modpacks/play-as-dragon), but these tips are relevant to any modpack:

* Installing the modpack in Curseforge works just like installing the mods in the text above. There are no special secrets here.
* It is very important to know how to open the folder where all your "modpack" files are stored. This is where you can find the "mods" folder and all other useful things. This is also where the logs and crash-reports appear, which I love to ask users when someone breaks for whatever reason.

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063075196812132493/4534534.png?width=1252&height=539" />
</p>
<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063076032564961310/image.png?width=584&height=624" />
</p>

* If you transfer modpack to another launcher **VERY IMPORTANT** to transfer all folders modpack, not just the folder "mods". For those who think that modpack is only mods, there is a separate cauldron in hell. It is extremely important that the folders config, defaultconfigs, fancymenu, kubejs, saves, resourcepacks, resources, options.txt, shaderpacks were also moved.
*  Do not move the files with replacements. Delete old folders and add new ones. Otherwise you can get a lot of nasty bonuses.
*  If you update the modpack, you need to turn off in the profile settings "allow to edit content" and then it will be possible to change the version. I advise you to check "create a new profile" when upgrading.

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063330488841932902/image.png?width=827&height=283" />
</p>
<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063330432827011072/NewCanvas4123123.png?width=393&height=676" />
</p>

***

*  You can enable mod list editing with this button, but if you don't know what you're doing, don't update the mods yourself. Otherwise it is guaranteed to break the modpack.

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063328221057257533/image.png?width=1093&height=530" />
</p>

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063328356038361200/image.png?width=504&height=676" />
</p>

***

<p align="center">
  <img src="https://media.discordapp.net/attachments/615961261925990429/1063077586437160971/2022-12-28_19.19.39.png?width=1275&height=676" />
</p>

***