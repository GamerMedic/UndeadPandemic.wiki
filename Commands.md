# Commands

### UndeadPandemic:Reload

`/undeadpandemic reload` and `/undeadpandemicreload` will reload the UndeadPandemic `config.yml` file.

### UndeadPandemic:Give

The `/undeadpandemic give` command is used to give weapons and ammo to players.

Use `/undeadpandemic give weapon` to give weapons, and use `/undeadpandemic give ammo` to give ammo to players.

The possible weapon types are:

  - 99P
  - AK-47
  - Barcine
  - MK31
  - Nuck
  - Revolver

The possible ammo types are:

  - Pistol
  - Rifle
  - Shotgun

After specifying the weapon/ammo type, you must provide the amount.

#### Case Uses

***Examples***

`/undeadpandemic give weapon 99P 1`

`/undeadpandemic give ammo Pistol 10`

### UndeadPandemic:KeyCard

The KeyCard command will craft a keycard to open a door at a specified location.

#### KeyCard:Cut

Cut is the subcommand to craft a key card. You must then specify the XYZ co-ordinates of the door that the key card will open.

If the X, Y, or Z co-ordinates are missing, the command will not work.

You can also opt to add a description to the key card, which will be added to the lore of the key card. The description can be added on the end of the command and is limited to 128 characters per line, and is limited to 3 lines.

Add a space between words by using an underscore ( _ ).
You can create a new line using a pipe ( | ).

Usual Minecraft Text Formatting is SUPPORTED.

#### Use Cases

***Examples***

`/undeadpandemic keycard cut 100 64 200`

`/undeadpandemic keycard cut 100 64 200 Key_Card_Description_Line`

### SafeZone

The SafeZone command is used to manage player safe zones. Players can create a SafeZone by using the WorldEdit wand, making a selection, and then using the SafeZone create command, as below.

### SafeZone:Create

The SafeZone create command will create a safe zone for the player using the WorldEdit selection that the player has selected. Only a cuboid region can be created.

#### Case Uses

***Examples***

`/safezone create`

### SafeZone:Delete

The delete command is used to delete the player's safe zone. A WorldEdit selection is not required as the plugin will find the player's current safe zone and delete it.

You must include the world 'zone' after `delete`.

#### Case Uses

***Examples***

`/safezone delete zone`

### SafeZone:Redefine

The redefine command is used to update the player's safe zone. This will be useful when players want to resize their safe zone.

The player must have selected their entire new area, using the WorldEdit wand tool, to use this command.

#### Case Uses

***Examples***

`/safezone redefine`

### SafeZone:CanIBuild

The CanIBuild command is used as a textual check to see if the player will be able to create their safe zone. This command will return two lines: the first line will contain the number of blocks that the player has left to build with; and the second line will contain the number of blocks in their current selection. The player will not be able to create their safe zone if the number of blocks in their selection is more than the number of blocks that they have left.

#### Case Uses

***Examples***

`/safezone canibuild`

### SafeZone:Update

The Update command will allow the player to change their safe zone using a new selection. This command works by deleting the players current safezone and creating a new safe zone based on their current selection. The Update command will not work if the player doesn't have enough blocks for the new safe zone, or if they have not selected anything.

#### Case Uses

***Examples***

`/safezone update`