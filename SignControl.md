# SignControl Component
Sign control is now the main way to control rides and systems in a themepark. Setting it up is pretty tricky and needs some precision. But when used correctly can unlock alot of possibilities. In this docs we will explain how it works and a few examples at the bottom.

In this section of the documentation, we'll discuss creating and controlling systems this way.

When you created a control sign (Used the tool on it) the sign turns into a special sign.
This sign is able to do alot of stuff when you set it up correctly.

## Basics:
A sign has two states. OFF and ON. On default all signs are OFF. It is its resting state.
With these two states you can control stuff.

## Main Command(s):

### /controlsigns give
<img width="192" height="25" alt="cs give" src="https://github.com/user-attachments/assets/6b4c25a8-c5d0-4214-81f8-93811f1c9fda" />

This provides you with the tools you need to create signs and link them to sign control.

permission: tpc.builder


### /controlsigns rulelist
<img width="226" height="26" alt="cs rulelist" src="https://github.com/user-attachments/assets/20fb5426-007b-43a3-96fc-5a3888aab19c" />

Right-click a sign after running this commands. This will show you a list of the required conditions to activate the sign.

permission: tpc.builder

## The Settings GUI:
After you ran the command **/controlsigns give** you have to right-click a sign. If you did that, this menu will open.
This menu will show you all the options. In this documentation we will discuss every option there is. This menu is used to change all settings of a sign.

<img width="259" height="192" alt="image" src="https://github.com/user-attachments/assets/69aa2577-c2a4-4848-8330-222501786658" />


### Setblock Coords:
The first option that appears in the menu is setblock. The setblock has two different states.
ON = Redstone_block
OFF = Emerald_block

**Note; You can only have one setblock position per sign**

When you click on the item the menu will close automaticly and a message will appear.

<img width="277" height="193" alt="image" src="https://github.com/user-attachments/assets/6f7db048-e42e-415f-9b08-f87688cc36f9" />

You'll now receive a message asking you to click on a block. Right-click on the block you want to control. Once you click on the block, it's connected and 
the chat will indicate that the "setblock" location has been saved.

When you activate the sign and turn it on, you will see it turns into a redstone_block. When you click again to turn it off, you will see it turns into an emerald_block. If you follow the steps, you are now able to use the first option.


### Types:
The second option in the GUI is the Type option.
There are currently three types a sign can be:

- Toggle : 
The sign will act like a lever. Click once to turn it on, click again to turn it off. Examples of why you want to use this type;
- Harnasses of a ride
- Power of a ride
- Gates of a ride

- Pulse  : 
As the name states, this will give a pulse of 5 seconds.
When you click once, the sign will turn into the ON state. I will turn into the OFF state 5 seconds later. Examples of why you want to use this type;
- Dispatch of a ride
- Activate effects

- Timer  :


<img width="370" height="195" alt="image" src="https://github.com/user-attachments/assets/0aaf40c1-cf2e-4134-9832-a4d97bff2c56" />

Again, no idea how this works.

### Placeholders:
#### ON placeholder:
<img width="332" height="194" alt="image" src="https://github.com/user-attachments/assets/9aca6bff-9024-4ce8-ba26-651b6ff76d47" />

This is a placeholder when the sign is active. You can indicate here, for example, that something is on or. You can simply type a text using the usual Minecraft color codes. Example: `&a&lOn`.

#### OFF placeholder:
<img width="375" height="193" alt="image" src="https://github.com/user-attachments/assets/98a692c6-2672-41ed-ad8d-382a5675f438" />

This is a placeholder when the sign is inactive. You can indicate here, for example, that something is off. You can simply type a text using the usual Minecraft color codes. Example: `&c&lOff`.

#### Denied placeholder:
<img width="445" height="191" alt="image" src="https://github.com/user-attachments/assets/d2213036-ff94-458c-858a-00e4d52de6b0" />

You can also add text here if you want to block the sign from functioning. For example, to dispatch your ride when the safety bars are still open. This shouldn't happen, of course. Example: `&c&lRefused`.

### Rules:
### Add rule ON/OFF:
<img width="390" height="193" alt="image" src="https://github.com/user-attachments/assets/354db745-cae2-49f6-bac9-18859c7a9498" />
<img width="407" height="190" alt="image" src="https://github.com/user-attachments/assets/370d5e18-b24e-4e11-9d7e-17ec79c3c164" />

You can now click on a different configured sign and then link its status to the observation. When you select "On," the other sign must be set to the same status as it currently is. If it's denied, the sign must be the incorrect value of what you set to allow it.

### Auto reset:
<img width="564" height="195" alt="image" src="https://github.com/user-attachments/assets/1d54ee40-72e0-418d-a2b2-270328e7fbf8" />

When this is enabled, if the rules are not met, the setblock is switched back to output an inactive signal. This ensures that if a sign is switched off, the output is also switched off.



