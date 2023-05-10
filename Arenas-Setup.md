## Create an Empty Arena
Arena Setup is simple as eating mango. Thanks to our Arena Editor Menu!

_**IMPORTANT: Please use command '/arena save {ARENA NAME}' or '/arena saveall' to save the arena after you finish to edit your arena. And make sure the arena and the lobby is in the same world. Otherwise something will break.**_

First of all, you need to create an empty arena. You can use command '/arena create {ARENA NAME}' to create a empty arena. In this example, I will create a world called "Pokemon". If success, the chat will display:

![image](https://user-images.githubusercontent.com/45838505/191607361-6efcfd3f-5596-49b4-ab45-20d0f1afbadc.png)

## Paste your Arena into the World
Now you have an empty arena. You will need to paste the arena into your world. Your arena world can be different to lobby world, but we recommend to put/combine them into a single world to prevent the "dirt screen" when teleporting. You can use whatever tool to paste your arena into the world. Here I will use [FastAsyncWorldEdit](https://www.spigotmc.org/resources/fastasyncworldedit.13932/) to paste by arena.

![image](https://user-images.githubusercontent.com/45838505/191609092-fb66cd11-d5de-42d9-98de-97ffc4f03b20.png)

## Edit Arena's Location
You are almost there! After pasted your arena, you need to specify the location of A-Position(The first team/player's spawn location), B-Position(The second team/player's spawn location), Minimum-Location(The arena diagonal low point) and Maximum-Location(The arena diagonal high point). The Minimum-Location and Maximum-Location is just like how you setup a rectangle with WorldEdit. An example of the "diagonal point" is:

![image](https://worldedit.enginehub.org/en/latest/_images/cuboid.png)

(Image from [WorldEdit Documentation](https://worldedit.enginehub.org/en/latest/quickstart/))

Use the command '/arena edit {ARENA NAME}' to open the Arena Editor Menu. The menu should look like this:

![image](https://user-images.githubusercontent.com/45838505/191612710-5022f96c-59c9-4cdf-81a8-0992c42b9c7e.png)

Stand on the location you want the first team/player to spawn. And open the editor menu. Then press the Position-A button to set your standing location as Position-A

![image](https://user-images.githubusercontent.com/45838505/191613216-1b205c9d-e04d-48eb-80bd-53de76eec032.png)

Do the same thing with Position-B. After that, you need to set the cuboid of the arena by setting the Minimum-Location and Maximum-Location. Open the editor menu again, but this time click on the Minimum-Location button

![image](https://user-images.githubusercontent.com/45838505/191613545-ef8ec7a0-6a4b-476b-996a-e5e270b6ea29.png)

Unlike Position-A and Position-B, you have to break a block after clicking on the button.

![image](https://user-images.githubusercontent.com/45838505/191614278-1a8c59c2-635f-4341-bef2-318f813e11e2.png)

After setting up the Minimum-Location, do the same thing with Maximum-Location too.

## Additional Settings for Arena
So now you have already setup all the locations. There's also some settings you might want to set before enable the arena.

### Y-Limit
Y-Limit means what is the Y-Level player cannot go below. Player who is under this Y-Level will receive 99999 damage(Instant Death). This settings is very useful for Kit-Specific Arena like BattleRush, Bridge, etc.

![image](https://user-images.githubusercontent.com/45838505/191614698-96c1a180-ed9a-4646-8dd2-2ff08ef138c7.png)

### Build-Limit
Build-Limit means what is the highest Y-Level player can build in this map. Players who tries to build over the Build-Limit will not allowed to place any blocks. This settings is useful for kits which allows to build and prevent players to skybase.

![image](https://user-images.githubusercontent.com/45838505/191615504-3571f82b-2ae2-4e88-a41d-3cf14707dbaf.png)

### Allowed-Kits
Allowed-Kits means what kit should be allowed in this arena. For example, players who tries to play with BuildUHC kit will not be allowed to play on NoDebuff maps. _**This settings is important. Remember to set a kit before enable the arena.**_ 

Kit name doesn't mean the display name of the kit. It means the "ID" you create when using the command '/kit create {ID}'. If you wish to remove a kit from Allowed-Kits. Simply click on the button and insert the kit ID you wish to remove.

![image](https://user-images.githubusercontent.com/45838505/191616053-76fc9490-4cd5-45ef-94aa-1afa2a2669e8.png)

## Enable/Disable the Arena
Now you have every location set up. You need to save the arena first by using command '/arena save {ARENA NAME}' to save a specific arena or '/arena saveall', or click on the Save Arena button in the Arena Edit Menu to save all existing arenas. _**Important: Everytime you modify a value of the arena, you need to save the arena!**_. Then restart the server. The reason why restart server is required is because the plugin needs to save all the chunks which is located in the arena. These chunks are used to reset the arena afterwards. After the restart, you can enable the arena by clicking on Arena Status button

![image](https://user-images.githubusercontent.com/45838505/191617804-2b79c3c8-cbf7-4042-92f0-3cfec5aa8423.png)

![image](https://user-images.githubusercontent.com/45838505/191618050-37e4b89e-f516-461f-95cf-98c2d58f21a2.png)

Your arena is now ready to use! _**Again, remember to save your arena!**_

## Advanced: Cloning arena
Before starting this section, make sure your arena locations and values are correct. After cloning, you are not allowed to edit those unless you delete all the cloned arenas!

First of all, you need to open the Arena Clone Menu. The menu can be open by using command '/arena edit {ARENA NAME}' and click on the Arena Clone button.

![image](https://user-images.githubusercontent.com/45838505/191629108-90e5b9b5-0349-4d8d-82a8-11099fe40b71.png)

It should display a menu like this:

![image](https://user-images.githubusercontent.com/45838505/191629166-0e948647-5187-426a-8d0c-1de47294b93f.png)

Here you can find the original arena and all the cloned arenas. If you wish to clone the selected arena, click on the dirt button.

![image](https://user-images.githubusercontent.com/45838505/191629241-ba92d36f-5497-45f1-bda0-6f6d87affb73.png)

It will automatically find an empty space and paste the arena. Note that it might lag the server a little bit when cloning the arena. We strongly recommend to do this action when the server doesn't have other players. Otherwise it might affect player's gameplay experience.

![image](https://user-images.githubusercontent.com/45838505/191629392-86305016-eb82-4bd0-8ef0-b9ba7c16b74f.png)

If you see the above message, congratulations! You successfully cloned an arena. To check if the arena has pasted successfully, click on the red message, or open the Arena Clone menu, and select the arena which you just cloned.

![image](https://user-images.githubusercontent.com/45838505/191629701-b7c9a121-8027-4bf4-b5c8-edfc1917a7ca.png)

![image](https://user-images.githubusercontent.com/45838505/191629741-7c5830cd-aea9-4c11-b20f-1d98a05ca5e2.png)

To remove an cloned arena, open the Arena Clone menu, and left click on the cloned arena you wish to remove. It will automatically delete the arena (including the blocks which is in the arena). _**Remember to use command '/arena save {ARENA NAME}' or '/arena saveall' to save your arena after the deletion!**_
 