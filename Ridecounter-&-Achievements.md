# Ridecounter Component

Ridecounters are a way of tracking how many times a player has ridden a ride.
There are multiple ways of giving someone a ridecounter.

The first way is through commands.

## Commands:

## /ridecounter set (selector) (ride) (amount)
<img width="827" height="41" alt="ridecounter set" src="https://github.com/user-attachments/assets/82c5c84e-50eb-476b-a779-b2d0e05fd71a" />

This command can be put in a command_block or can be ran by a player. This command will force a player's ridecounter to a specific amount.
You can use this command to reset a ridecounter.

This is not the main way of giving a player a ridecounter.

## /ridecounter add (selector) (ride) (amount)
<img width="840" height="46" alt="ridecounter add" src="https://github.com/user-attachments/assets/993cc1a2-05fa-42b0-b191-b663dc293b69" />

This command can be put in a command_block or can be ran by a player. This command will give a player's ridecounter a specific amount.
You can use this command to increase a player's ridecounter.

This is also not the main way of giving a player a ridecounter.

## Signs

The main way of updating a ridecounter is with signs.
This is a TrainCarts extension that allows you to update the ridecounter.

The sign will always increase a Ridecounter by 1

<img width="130" height="165" alt="yes" src="https://github.com/user-attachments/assets/c5837503-25f6-449f-862e-22b0e07ff34c" />

Note: This signs needs to be powered. You can do with on a sign itself.
Use [!train] or [+train]. You can use the 4th line to continue the name
of the ride if it doesn't fit.

Or you can do it by a redstone signal. This option is often used for flatrides. This is
because flatrides doesnt run on a track.

Ridecounters are shown in the attraction menu.

<img width="601" height="406" alt="yes" src="https://github.com/user-attachments/assets/ac3126d4-ffc6-41c9-9e6c-8ee718edc0eb" />


# Achievements Component

Achievements are now the main way of making money for visitors and are a side quest from riding the rides of the themepark.
Setting up achievements can be very tricky, but it leaves room for a lot of customizability.

In this part of the documentation, I'm only talking about how achievements itself work. Not customizing the GUI.

## Category's

First we will start by making a category. A category is a group that will be containing achievements and are shown first in the GUI. 
This is the GUI that contains the categories. See it this way: A category will end up to be named after your themed areas.

<img width="407" height="330" alt="yes" src="https://github.com/user-attachments/assets/8b5496d7-c9e4-47a2-ab6d-d0dbb081ec9a" />

### Commands:

### /tpc achievements category create [name]

<img width="442" height="26" alt="category create" src="https://github.com/user-attachments/assets/92c48f14-ff4c-4f6d-a035-22ec0ca7ecd7" />

This command will create a category.
Tip: Colorcodes are supported. If you want a spacebar in the category,
You can use _ for it. Example: &4China_Town will appear in red: China Town 


### /tpc achievements category delete [name]

<img width="432" height="25" alt="category delete" src="https://github.com/user-attachments/assets/98f4f4a7-54ec-4990-95e9-c4012fefd1a7" />

This command will grant you the ability to delete categories.
