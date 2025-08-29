# DoorControl Component

DoorControl grants you the ability to edit the permissions of certain doors or creating accommodations. Allowing specific
ranks or bookings to go through.

## /doorcontrol

<img width="138" height="25" alt="doorcontrol" src="https://github.com/user-attachments/assets/4d8eef6d-1d43-4ab6-892a-e3094aa91f10" />

This command will give you the doorcontrol wand.

Permission: tpc.builder

When you turned on the mode you can right click a door with the wand to open a GUI. This GUI allows you to select or deselect
certain groups from doors. When a group is permitted to open a door, the GUI would show a spruce door. When a player is
prohibited, it shows an iron door.

If you grant permission for a certain groups, all higher ranks can also enter through the door.

When a group can't open a door. The group also can't walk through even when the door is left open.
This gives you the ability to prevent Visitors from walking into backstage area's.

<img width="425" height="262" alt="yes" src="https://github.com/user-attachments/assets/84776cd5-ecf1-4396-a92e-22cde115f285" />
<img width="453" height="261" alt="no" src="https://github.com/user-attachments/assets/1cc57d8f-8a55-4bde-b53b-830c5bc26ad1" />

A very important feature is the redstone torch on slot 9.

## Autoclose
When this mode is turned on, an opened door will automatically close three seconds after it has been opened.
When the mode is turned off, nothing happens to the door.

<img width="537" height="263" alt="screen" src="https://github.com/user-attachments/assets/9dc7d86e-98f6-4556-9b17-bc9531f02aa9" />


# Accommodations

Doorcontrol also grants the themepark owner the ability to create accommodations.

<img width="539" height="262" alt="screen" src="https://github.com/user-attachments/assets/f7d2dbfc-2697-4f17-a7b8-2d2a867f7a3e" />

Clicking the door will enable accommodations mode. When you enable it, the whole GUI will shift into another version.
When in Accommodation mode, the door will deny every player that wants to go through. But, when the door is open it won't prevent players from walking through.

In this GUI, you can setup all your rooms.
When you are building a resort, hotel or camping. You should just place the doors of the rooms you want player to be able to rent.
Then enable Accommodation mode. This will give you options.

**First item:**
name_tag: Enter Hotel Name

When you click on this, a chatprompt will show up. Type the name of your accommodation here. (This will be shown in menu where players can rent)
Example: Berenland Hotel


**Second item:**
 paper: Enter Room Number

When you click on this, a chatprompt will show up. Type the roomnumber in here. The roomnumber will be given to the player when they rent the room in the renting menu. The room number should be visible at the room of your accommodation. This is just a way to let people know where to go.


**Third item:**
golden_ingot: Enter Room Price

When you click on this, a chatprompt will show up. Type the price per night in here. This will be used for renting out rooms.

**Forth item:**

oak_sign: Enter Room Name

When you click on this, a chatprompt will show up. Type the room type here. You can give multiple rooms the same room type example:

- Balcony Room
- Riverside Room
- Lodge

This is all information you need to give the door for the accommodation. If you did this correctly, players are able to rent a room with the ThemeparkMenu.