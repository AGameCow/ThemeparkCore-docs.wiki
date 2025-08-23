# Basic Commands

## /setprefix [prefix]
<img width="203" height="22" alt="setprefix" src="https://github.com/user-attachments/assets/57f31eb9-79ad-4792-9ca2-ed8d8bab0c7d" />

Use this command to change the general prefix of your themepark.

permission: tpc.director

## /rank [playername]
<img width="202" height="25" alt="rankplayername" src="https://github.com/user-attachments/assets/6ac07446-0c2f-405e-b199-9f55b5cfc49b" />

Use this command to change the rank of a player. You can use the GUI to select the correct rank.

<img width="352" height="268" alt="rankgui" src="https://github.com/user-attachments/assets/9219c55a-c7ce-4666-9fff-7b256807733e" />

You can also change the ranks that are in there. You have to run /lp editor.
This will lead you to a web window. You can edit ranks in the themepark track. This can
be found under "tracks". If you add or remove a group and apply its settings. This will be updated to 
your themepark instantly.

permission: tpc.director

## /tagcreate [name]
<img width="190" height="21" alt="tagcreate" src="https://github.com/user-attachments/assets/79e2fdde-a9f5-45dd-8bf3-599b0d6f2bc4" />

Running this command give you the ability to create displayboards containing ride info.
This command will spawn a textdisplay on the players location. You can modify the position or scale with /eas give.
You can edit the text on the display with the **/tagset [name]** command. 

permission: tpc.builder

## /tagset [name]
Tip: Put the /tagset command in a command_block to manipulate the text automaticly.

<img width="192" height="108" alt="2025-08-22_21 06 18" src="https://github.com/user-attachments/assets/1b537bd1-6b56-4860-ab39-57c6dad23659" /> This textdisplay will spawn after running **/tagcreate [name]**

<img width="330" height="27" alt="tagset" src="https://github.com/user-attachments/assets/f9e37a1a-44a4-4ebc-9cdb-e4a858a3cb75" />
Manipulating a tag

<img width="192" height="108" alt="2025-08-22_21 06 33" src="https://github.com/user-attachments/assets/759fc2f1-467d-4fa1-ab59-4d52be020b0a" /> This textdisplay will show the player or command_block's input.

permission: tpc.builder

## /resourcepack setlink
<img width="287" height="22" alt="setlink" src="https://github.com/user-attachments/assets/cf209bfb-5002-46f2-a358-41386c2cf1ba" />

This command allow you to add a server-resourcepack to your themepark.
Note: This link needs to be a direct link to your pack.

permission: tpc.architect

## /resourcepack force
<img width="302" height="72" alt="resourcepack force" src="https://github.com/user-attachments/assets/35694cab-c513-420a-b363-f5489e93792e" />

This command allows to you toggle force mode.
Force mode will force a resourcepack to a minecraft client. If the player denies the pack, the player will be kicked
out of your themepark.

permission: tpc.architect