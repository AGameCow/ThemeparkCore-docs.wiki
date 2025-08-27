# Luckperms Guide

This part of the docs will show you how to make custom groups for your Themepark.

## Commands:

### /lp editor
<img width="107" height="26" alt="lpeditor" src="https://github.com/user-attachments/assets/9f22208f-a33c-4e06-ba81-fd76e7b86ac5" />

This command can only be executed by a player with operator.
This command will open a web-browser where you can edit the ranks.


### /lp trusteditor (code)
<img width="286" height="26" alt="lptrusteditor" src="https://github.com/user-attachments/assets/93aaa462-c10c-437a-bb3b-177c3f7232f4" />

You only need to run this command when the webbrowser asks you to.
This is a security system that allows you to edit, while it prevents people to edit things that aren't online.

This pop-up will show up when you need to run this command:

<img width="752" height="467" alt="trusteditor" src="https://github.com/user-attachments/assets/92c83de6-cdc2-4668-826a-cdf1c896abad" />

### /lp applyedits (code)
<img width="268" height="26" alt="applyeditsl" src="https://github.com/user-attachments/assets/e223de8b-ecf0-408b-82b5-c3cd5475ea29" />

This command can be executed when you want your changes in the webeditor to be applied in-game.
This pop-up will show up after you pressed "save" in the webeditor:

<img width="747" height="462" alt="applyedits" src="https://github.com/user-attachments/assets/0835e22e-e7f5-498d-899b-51264fdc4deb" />



These are all the commands you need.

## Creating or changing ranks.

Your themepark will come in preloaded ranks, but you might want to customize that to your
own needs and taste.

This guide will help you do that!

### Group structure

A group is a simple concept. Its basicly the same as a rank. But here you can configure it.
To configure groups, go to the left side of the editor and open up the window groups.

<img width="405" height="366" alt="step1" src="https://github.com/user-attachments/assets/c38b0d2a-475c-4952-a87e-de1d5f693ef9" />

The group window will show you all current groups. You can change them, but you can also create new onces.
Now we will focus on changing them.

Once you clicked on one of the groups, the middle window will all information about the group.
<img width="750" height="350" alt="step3" src="https://github.com/user-attachments/assets/d82887c5-ac1b-48ec-a7c2-d825aec9e3ca" />

As you can see, there are multiple lines that all carries information for the group.

**The first line:**
group.achitect: 

This line feels off, the group is called director. Why does it say group.achitect?
Well, this actually makes alot of sense.
The architect group is second in line of the director. Putting this group there will copy all the permissions the achitect rank has directly into the director group.

**The second line:**
prefix.100.&cDirector

This is the prefix shown in-game. The 100 is the weight of the prefix meaning: If a player is in two groups: Default (Visitor) and Employee and the default prefix has a weight of 10 and the employee prefix has a weight of 20. The employee prefix will show up in-game. This is because employee has a higher weight.

Because Director is the highest rank, it has a weight of 100.

**The third line:** 
suffix.100.&r

This is the suffix shown in-game. The weight system works the same. A Suffix is a message that is pasted right infront of a player's chatmessage.
This will result in controlling the chatcolor.
This works with normal mc color formatting.

**The forth line:**
tpc.director

This is just a permission that gives the people in director group certain abilities.
This permission will only give the director its director commands, not the commands of the other ranks. This is why you need
a parent group. A parent group is just like I explained before: group.architect.

This is all you need to know of the structure of groups.

### Creating a group

Creating a group is pretty simple aswell. You have to click on the "+" sign right next to "Groups" in the left side of the editor.
Clicking this will pop-up a menu like this.

<img width="761" height="476" alt="creategroup" src="https://github.com/user-attachments/assets/bc9aef6a-2f09-4dfe-a738-7c4d1e0151ac" />

You can fill in:

Group_name (As shown in luckperms)

Prefix (As shown in-game)

Suffix (As shown in-game)

Parent (Just select one group lower in line).

If you created the group and gave it its permissions, you will find out its not in the /rank command yet.
This is because ThemeparkCore only looks at a "track"

** Tracks

A track is just a ladder of promotions. Its how the ranks are sorted.

When you created a new rank, you have to put it into the track.

You can find the track "themepark" at the left side of the editor under the name "Tracks".

<img width="380" height="362" alt="tracks" src="https://github.com/user-attachments/assets/bcf44de7-d52f-4850-90c6-1d406738167b" />

Click on the little pencil icon next to "Themepark"
(It only appears when you hover your mouse at Themepark)

This will open a menu where you can drag and change the order of the track.

Save the track, then save the editor and you're good to go.
