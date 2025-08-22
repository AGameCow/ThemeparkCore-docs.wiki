# Basic Commands

## /setprefix [prefix]
<img width="203" height="22" alt="setprefix" src="https://github.com/user-attachments/assets/57f31eb9-79ad-4792-9ca2-ed8d8bab0c7d" />

Use this command to change the general prefix of your themepark.

## /rank [playername]
<img width="202" height="25" alt="rankplayername" src="https://github.com/user-attachments/assets/6ac07446-0c2f-405e-b199-9f55b5cfc49b" />

Use this command to change the rank of a player. You can use the GUI to select the correct rank.

<img width="352" height="268" alt="rankgui" src="https://github.com/user-attachments/assets/9219c55a-c7ce-4666-9fff-7b256807733e" />

You can also change the ranks that are in there. You have to run /lp editor.
This will lead you to a web window. You can edit ranks in the themepark track. This can
be found under "tracks". If you add or remove a group and apply its settings. This will be updated to 
your themepark instantly.

## /tagcreate [name]
<img width="190" height="21" alt="tagcreate" src="https://github.com/user-attachments/assets/79e2fdde-a9f5-45dd-8bf3-599b0d6f2bc4" />

Running this command give you the ability to create displayboards containing ride info.
This command will spawn a textdisplay on the players location. You can modify the position or scale with /eas give.
You can edit the text on the display with the **/tagset [name]** command. 

## /tagset [name]
Tip: Put the /tagset command in a command_block to manipulate the text automaticly.

<img width="192" height="108" alt="2025-08-22_21 06 18" src="https://github.com/user-attachments/assets/1b537bd1-6b56-4860-ab39-57c6dad23659" /> This textdisplay will spawn after running **/tagcreate [name]**

<img width="330" height="27" alt="tagset" src="https://github.com/user-attachments/assets/f9e37a1a-44a4-4ebc-9cdb-e4a858a3cb75" />
Manipulating a tag

<img width="192" height="108" alt="2025-08-22_21 06 33" src="https://github.com/user-attachments/assets/759fc2f1-467d-4fa1-ab59-4d52be020b0a" /> This textdisplay will show the player or command_block's input.

# Entrance component

The entrance component is made to replace the spawnsystem.
You are able to setup multiple entrances and select one for the main spawn.

On-join:
A player is positioned to the main entrance of the themepark.

## /setentrance

<img width="217" height="26" alt="setentrance" src="https://github.com/user-attachments/assets/e6aede39-258e-4c66-ab43-222a17dfe728" />

Run this command to create an entrance-point at your location.
This command does not support color-codes and should be carefully placed.

## /delentrance

<img width="213" height="27" alt="delentrance" src="https://github.com/user-attachments/assets/3256dccf-a851-4d78-b692-acbce802d6b3" />

Run this command to delete an existing entrance.

## /entrance [name]

<img width="182" height="23" alt="entrance tp" src="https://github.com/user-attachments/assets/da0888b0-f6c0-4bb5-be3b-e1ab876589b1" />

Every player that visits your themepark is able to run this command.
This command is used to teleport to existing entrances.

## /entrance setmain [name]

<img width="263" height="25" alt="entrance setmain" src="https://github.com/user-attachments/assets/9b87d500-1ef3-46f0-883c-ed4747c45f6c" />

Use this command to change the main entrance of your park. You need to create an entrance before executing this command.
You can check what your main entrance is with /entrance list

## /entrance list

<img width="150" height="20" alt="entrance list" src="https://github.com/user-attachments/assets/dfbc0e42-fc31-4c90-94d3-d37a61da43d1" />

Execute this command to view the list of all existing entrances. It will also show you your main entrance. 

<img width="242" height="56" alt="entrance list2" src="https://github.com/user-attachments/assets/05bbabb4-e488-41cd-b467-1ec1335a591c" />












