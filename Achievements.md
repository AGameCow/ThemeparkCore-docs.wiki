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

## Achievements

This is the guide of making the achievement itself. 
For starts, you first have to create one under the right category name.
Then you can customize it by adding a reward and a lore.

**Please set a reward before setting the position of the achievement.**

### Commands:

### /tpc achievements achievement create [name] [category]
<img width="583" height="23" alt="achievement create" src="https://github.com/user-attachments/assets/aef32d08-2711-49ba-a118-1578066ff72c" />

This command allows you to create an achievement under a specific category.

### /tpc achievements achievement delete [name]
<img width="451" height="27" alt="achievement delete" src="https://github.com/user-attachments/assets/6378df55-6a48-489f-b8e4-18cd3a80a65d" />

This command allows you to delete an achievement.


### /tpc achievement achievement setreward [name] [amount in $]
<img width="645" height="25" alt="achievement setreward" src="https://github.com/user-attachments/assets/e693b5aa-8f5c-405e-aed1-5370b5a9d88e" />

Execute this command to set a economy reward to the achievement. Please do this before setting the achievement.

### /tpc achievement achievement setlore [line number] [name] [lore]
<img width="668" height="28" alt="achievement setlore" src="https://github.com/user-attachments/assets/766dafe5-5f84-44b0-9b57-82ce8ea2d0a9" />

Notes: 
- Line 0 is the first line of the lore.
- Line 1 is the second line of the lore... ect.

Line 0 is shown in the message when you get the achievement. 
Note: You have to set a reward for the message to pop up.
 
**If you change the lore after you got the achievement, you have to revoke all your achievements for it to update.**
Colorcodes works in the lore. You don't have to use _ for spacebars.

### /tpc achievements achievement triggerdistance [blocks]
<img width="642" height="25" alt="achievement triggerdistance" src="https://github.com/user-attachments/assets/95aab6d1-ca27-481b-8a05-13b1eb2d1872" />

Using this command you can setup the radius of an achievement trigger.
If you want to make an achievement for entering an themed area, this is the way for you.
You can set the achievement's location at the middle and use a large radius like 50 or even 100.

When a player walks into the area, the achievement gets triggered.

### /tpc achievements achievement setlocation [name]
<img width="508" height="27" alt="achievement setlocation" src="https://github.com/user-attachments/assets/68f11c7d-902f-4908-8aa0-442fc052426b" />

Executing this command will allow you to set its position.
**Please only set its position after you configured every part of it.**

### /tpc achievements revoke [playername]
<img width="407" height="25" alt="achievement revoke" src="https://github.com/user-attachments/assets/90b777bf-ee9e-4ae1-b789-a2eebc42aa45" />

Executing this command can strip away all achievements of a player. You can use this command to
test all of your achievements before making your themepark public.

# Setting up achievements for your rides.

If you want to grant a player an achievement after riding a specific ride. You can use the achievement sign.
The sign needs redstone power for it to work. So put [!train] or [+train] in the sign or activate it manually.

The manually activation with redstone comes in handy for flatrides, you want to grant the achievement at the end of the ride so just give it a
redstone pulse before the ride ends.

The sign:

<img width="188" height="218" alt="yes" src="https://github.com/user-attachments/assets/ff06cbb5-2bb6-4837-ac96-f52e3a82d4a5" />

You can use the 4th line if your achievement name doesn't fit on the 3rd. Just use it as a overflow line.