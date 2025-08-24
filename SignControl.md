# SignControl Component
Sign control is now the main way to control rides and systems in a themepark. Setting it up is pretty tricky and needs some precision. But when used correctly can unlock alot of possibilities. In this docs we will explain how it works and a few examples at the bottom.

In this section of the documentation, we'll discuss creating and controlling systems this way.

When you created a control sign (Used the tool on it) the sign turns into a special sign.
This sign is able to do alot of stuff when you set it up correctly.

## Basics:
A sign has three states. OFF, ON and DENIED. On default all signs are OFF. It is its resting state.
With these three states you can control stuff. A sign will go into its DENIED state whenever the conditions (rules to activate it) are not met.
A sign cannot be activated in its DENIED state.

## Main Command(s):

### /controlsigns give
<img width="192" height="25" alt="cs give" src="https://github.com/user-attachments/assets/6b4c25a8-c5d0-4214-81f8-93811f1c9fda" />

This provides you with the tools you need to create signs and link them to sign control.

permission: tpc.builder


### /controlsigns rulelist
<img width="226" height="26" alt="cs rulelist" src="https://github.com/user-attachments/assets/20fb5426-007b-43a3-96fc-5a3888aab19c" />

Right-click a sign after running this commands. This will show you a list of the required conditions to activate the sign.
In the rulelist you can check and delete applied rules to the sign.

permission: tpc.builder

# The Settings GUI:
After you ran the command **/controlsigns give** you have to right-click a sign. If you did that, this menu will open.
This menu will show you all the options. In this documentation we will discuss every option there is. This menu is used to change all settings of a sign.

<img width="259" height="192" alt="image" src="https://github.com/user-attachments/assets/69aa2577-c2a4-4848-8330-222501786658" />


## Setblock Coords:
The first option that appears in the menu is setblock. The setblock has two different states.
ON = Redstone_block
OFF = Emerald_block

When you click on the item the menu will close automaticly and a message will appear.
**Note; You can only have one setblock position per sign**

<img width="277" height="193" alt="image" src="https://github.com/user-attachments/assets/6f7db048-e42e-415f-9b08-f87688cc36f9" />

Once you clicked on the option you'll now receive a message asking you to click on a block. Right-click on the block you want to control. Once you click on the block, it's connected and 
the chat will indicate that the "setblock" location has been saved.

When you activate the sign and turn it on, you will see it turns into a redstone_block. When you click again to turn it off, you will see it turns into an emerald_block. If you follow the steps, you are now able to use the first option.


## Types:
The second option in the GUI is the Type option. Types will change the signs behavoir. How it reacts to a click.
There are currently three types a sign can be:

<img width="503" height="261" alt="timer" src="https://github.com/user-attachments/assets/d8cd7796-6b5a-459b-b235-ebabe0a78841" />


### Toggle : 

The sign will act like a lever. Click once to turn it on, click again to turn it off. Examples of why you want to use this type;
- Harnasses of a ride
- Power of a ride
- Gates of a ride


### Pulse  :

As the name states, this will give a pulse of 5 seconds.
When you click once, the sign will turn into the ON state. I will turn into the OFF state 5 seconds later. Examples of why you want to use this type;
- Dispatch of a ride
- Activate effects


### Timer  :

Aa the name states aswell, this sign will enable a timer.
When you set the type to timer, a clock will appear on slot 3.

When you click on the clock, the menu closes and a message will appear.
You can configure the timer by responding in the chat in this format:
- min/sec/milliseconds **Example:** 01:05:00
- min/sec              **Example:** 01:05
- seconds              **Example:** 65

<img width="408" height="96" alt="timer" src="https://github.com/user-attachments/assets/1bb51939-95ed-414e-8d56-ff62322e20e0" />


When you activate the sign, the sign will show you the time thats left. 
The sign will turn into the ON state until the timer ran out.

Reasons why you want to use this sign:
- Preshows
- Flatrides Dispatch Signs





## Placeholders:
Placeholders will always appear on the third row of a sign. They can be used to show the state of the sign or the state of the ride. Every state of a sign has its own placeholder. ON, OFF and DENIED. When the signtype is a timer. The ON placeholder will vanish. The ON placeholder is then overwritten by the remaining time of the timer.

### ON placeholder:
<img width="332" height="194" alt="image" src="https://github.com/user-attachments/assets/9aca6bff-9024-4ce8-ba26-651b6ff76d47" />

This is a placeholder when the sign is active. You can indicate here, for example, that something is on or. You can simply type a text using the usual Minecraft color codes. Example: `&a&lOn`.

### OFF placeholder:
<img width="375" height="193" alt="image" src="https://github.com/user-attachments/assets/98a692c6-2672-41ed-ad8d-382a5675f438" />

This is a placeholder when the sign is inactive. You can indicate here, for example, that something is off. You can simply type a text using the usual Minecraft color codes. Example: `&c&lOff`.

### Denied placeholder:
<img width="445" height="191" alt="image" src="https://github.com/user-attachments/assets/d2213036-ff94-458c-858a-00e4d52de6b0" />

You can also add text here if you want to block the sign from functioning. For example, to dispatch your ride when the safety bars are still open. This shouldn't happen, of course. Example: `&c&lRefused`.

## Rules:
Rules are the most complicated part of using SignControl.
The rule option is the most important feature of creating a ridesystem. In rules you can protect rides. Example of why you want
to use rules: Imagine you have a rollercoaster thats very fast and tall. You don't want to let the operator dispatch the train without the 
harnasses being closed. This is where rules come in.

------------------------------------
Example situation of how this works:

Sign A: 
- type = pulse
- ON Placeholder = &2Dispatching.._
- OFF Placeholder = &2Permitted
- DENIED Placeholder = &4Denied

Sign B: 
- type = toggle
- ON Placeholder = &2Opened
- OFF Placeholder = &4Closed

The player has clicked the OFF-rule in the menu opened on sign A. It then asked to right-click another sign what needs to be OFF.
The player then clicked sign B. Now Sign A has a OFF-rule applied with the requirement that sign B has to be off. If it isn't Sign A will go into DENIED MODE.

Situations:

Situation A:
In this situation, sign A is OFF and sign B is OFF.

<img width="350" height="170" alt="1" src="https://github.com/user-attachments/assets/32fa05d6-2c9e-4086-b6ed-6f9963c1d777" />





Situation B:
You will see that sign B = ON and sign A is now in DENIED MODE.
This is because the player added the OFF-rule. Sign B has to be off. If not: Sign A will go into DENIED mode.

<img width="350" height="170" alt="2" src="https://github.com/user-attachments/assets/a1442fdc-3940-4f1c-8727-34a6cf42d927" />



Situation C:
Here sign B is OFF and the player activated sign A

<img width="350" height="170" alt="3" src="https://github.com/user-attachments/assets/4f80eb12-3a28-46f3-a053-a3e4644e4889" />


------------------------------------


### Add rule ON/OFF:
<img width="390" height="193" alt="image" src="https://github.com/user-attachments/assets/354db745-cae2-49f6-bac9-18859c7a9498" />
<img width="407" height="190" alt="image" src="https://github.com/user-attachments/assets/370d5e18-b24e-4e11-9d7e-17ec79c3c164" />

Right-click a sign with the wand. You can now click on a different configured sign and then link its status to the observation. When you select "On," the other sign must be set to the same status as it currently is. If it's denied, the sign must be the incorrect value of what you set to allow it.

### Auto reset:
<img width="564" height="195" alt="image" src="https://github.com/user-attachments/assets/1d54ee40-72e0-418d-a2b2-270328e7fbf8" />

When this is enabled, if the rules are not met, the setblock is switched back to output an inactive signal. This ensures that if a sign is switched off, the output is also switched off.

Example of why you want this:
You have a ridesystem with rules so you need to turn it on with a "Power" sign.
If the power is ON, you can control the ride.

If you opened the gates and harnasses and then decide to turn OFF the power. Normally
The ControlSigns will be blocked and the harnasses and gates will stay OPEN.

If you enable this feature and turn off the power. The Harnasses and Gates will be blocked.
But, if Auto-Reset is on, and the rules are not met. They will automaticly turn off. 
Result: Gates and harnasses will close when you turn off the power.

### Extra rule example:

Sign A:
- Show
- Type = Timer
- ON  Placeholder = Shows time
- OFF Placeholder = &cInactive
- DENIED Placeholder = &aDoors are open
- **OFF-RULE: SIGN B**

Sign B:
- Doors to show
- Type = Toggle
- On Placeholder = &aOpened
- Off Placeholder = &cClosed
- Denied Placeholder = &cShow Running
- **OFF-RULE: SIGN A**

**Situation A:**
Sign-A = OFF & Sign-B = OFF

Player is able to control both.

<img width="350" height="170" alt="1" src="https://github.com/user-attachments/assets/e77bd57f-1927-4c84-8389-1a1b86dc2845" />


**Situation B:**
Sign-A = OFF & Sign-B = ON

As the doors are open. The player can't turn on the show.

<img width="350" height="170" alt="2" src="https://github.com/user-attachments/assets/c97666ce-9214-40e3-b8d2-effc49210eab" />


**Situation C:**
Sign-A = ON & Sign-B = OFF

As the show is running. The player can't open the doors.

<img width="350" height="170" alt="3" src="https://github.com/user-attachments/assets/46c28f36-5be2-4e6a-a652-bcf1f208fc5f" />

## Forced DENIED Sign

You can also use another way to force a sign into its denied state. That is by creating this sign:

<img width="200" height="220" alt="3" src="https://github.com/user-attachments/assets/4a98ab11-9e88-4bab-9edc-28ec99a13022" />

For the creation of the sign you can simply type the first two lines: [cs] > block. If you typed that and close the sign a message will appear in chat. You can then right-click the sign that you want to force into the denied state.

Why would you want this?
- You can force deny a Dispatch sign if the next block isn't free.
- You can force deny a Dispatch / Harnass / Gates sign if there isn't a train in the station.
