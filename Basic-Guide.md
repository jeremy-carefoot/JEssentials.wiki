# JEssentials Basic Guide
The guide here will teach you how to create kits, commands, and more. If you have never used JEssentials before, you have stumbled across the right place.  
  

***
## Installation/Quick Start Guide  
Learn how to quickly setup your JEssentials and start playing immediately!  
  
Setting up JEssentials is rather easy. After downloading the .jar file from either the Spigot or DevBukkit page, you simply want to put it inside of your plugins folder. Don't celebrate too quickly however, you still need to install a couple dependencies.  
**1. Vault.** Make sure you install Vault before running JEssentials. It is a critical dependency and JEssentials will not function correctly without it. It can be downloaded [here](https://www.spigotmc.org/resources/vault.34315/).  
**2. _(Optional)_ PlaceholderAPI.** PlaceholderAPI is completely optional, and if you have never heard of it or do not know how to use it, don't bother installing it. If you do however, JEssentials offers PlaceholderAPI support for select configurations. Look in your config.yml file for more info.  
**3. A Permissions Plugin.** I would highly recommend you get a permissions plugin. It is essentially required. Any one works. If you cannot think of one, I would recommend downloading LuckPerms. It can be downloaded [here](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/).  
  
Now, your plugins folder should be looking something like this:  
![](https://i.gyazo.com/313b64cadeb7c56918ae03ad37e044b0.png)  
  
Next, run your server. Each of the plugins should have generated a folder for configuration. If you don't know how to configure them, then its probably best you just ignore them.  
  
You have now successfully setup JEssentials. For a list of commands, head [here](https://github.com/bluecreeper111/JEssentials/wiki/Commands).

*** 
## How to Create Kits
Creating kits, and managing them, is made especially easy in JEssentials. Follow the steps below.

**1. Create your kit's inventory**  
Unlike the classic Essentials plugin, kits are not created in the configuration file. Instead, they are created directly from your in-game inventory. Simply customize/fill your inventory with the items you would like in your kit.  
![](https://i.gyazo.com/534ea5e97ff73df6507ff5ad4adc524f.png)  
  
**2. Run the command /kitadd**  
In this guide, I will be creating a kit called "warrior", which gives the player diamond gear. After you have created your inventory with the items you want, simply run the command /kitadd <kit name>. Replace the <kit name> with the name you want your kit to be called. Remember, it cannot contain spaces!  
![](https://i.gyazo.com/8c86108a61ebfc3309beed65798a2f68.png)  
  
**3. Configure the kit options**  
To add configure your kit further, you can use the /kitoptions command. The two configuration options available are to set it so a kit is given to the player upon their first time joining the server, or to set a delay for a kit so players can only access it every so often.  

To make it so a player gets the kit upon their first join, run the command below (Replacing "Warrior" with your kit name):  
![](https://i.gyazo.com/6ac3d6377c59fa0c369aebb9d2eaa303.png)  
  
To make it so the kit has a delay, run the command below. Replace the number with the amount of time you want the delay to be (in seconds). Remember, as specified in the last direction, make sure you replace "Warrior" with your kit name.  
![](https://i.gyazo.com/16c165abae71cfae7f4d2d284d925573.png)  
  
**You are now complete!**  
You have now added a kit to the game! You can view all of your kits with the /kits command. Happy crafting!  

***




