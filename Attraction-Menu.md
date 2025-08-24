# Attraction Menu Component
<img width="403" height="486" alt="2025-08-24_14 15 14" src="https://github.com/user-attachments/assets/60b35f20-cc53-4282-8c8a-bc9ae288cb68" />

This guide will explain how you can setup the ride menu.

## Categories

A Category is the main way of sorting your rides out. You have to see it like Disneyland.
The rides in Disneyland are sorted into themed areas:
- Discoveryland 
- Fantasyland
- Frontierland
- Adventureland

A category can be a themed area or you can sort it with types like:
- Family Rides
- Thrill Rides
- Darkrides
- Flatrides

When you created a category, it will show up in the first slot of a row in your menu.

### Commands:
### /tpc attractions category create [name]
<img width="417" height="23" alt="category create" src="https://github.com/user-attachments/assets/5190ae0b-8001-48bd-bc49-5ad9341aff21" />

This command will allow you to create a category. A category name supports colorcodes and 
you can use spaces by using _. Example: &4China_Town will turn into: China Town in red.

You first have to create a category before you can create rides.
permission: tpc.builder

### /tpc attractions category delete [name]
<img width="412" height="25" alt="category delete" src="https://github.com/user-attachments/assets/81174b61-8815-40df-baca-c1c2f61ab1c6" />

This command will allow you to delete categories. 

Themeparks Plus will have a max of 6 categories. 
Themepark Premium will have a max of 12 categories.

permission: tpc.builder

### /tpc attractions category item [category] hand
<img width="485" height="23" alt="category item" src="https://github.com/user-attachments/assets/7c0f3dd5-4052-44a0-adf1-af63090479e6" />

This command let you customize the menu even further. You can change the item in the menu to whatever you want. This supports custom displaynames
and even custom models.
permission: tpc.builder


# Rides

This is the part of the docs explaining you how to create rides.

## Commands:
### /tpc attractions ride create [ridename] [categoryname]
<img width="522" height="23" alt="ride create" src="https://github.com/user-attachments/assets/aabf814a-f213-4122-8ab2-0ac90d2c4a62" />

With this command you are able to create a ride. Colorcodes are supported and you can use _ as spaces.
Example: &cDe_Vliegende_Hollander will turn into a red: De Vliegende Hollander

When you created a ride under a specific category it will show up in the menu automatically.
When a category has more then 8 rides. It will overflow in the row underneath. This will set your max categories to 5.

permission: tpc.builder

### /tpc attractions ride delete [ridename]
<img width="401" height="25" alt="ride delete" src="https://github.com/user-attachments/assets/0812c6ec-d095-4b26-88cc-c858f0a19283" />

This allows you to delete rides from your themepark.

permission: tpc.builder

### /tpc attractions ride item [ridename] hand
<img width="428" height="23" alt="ride item" src="https://github.com/user-attachments/assets/f9395bc0-a343-4588-ae85-052851210d6c" />

This allows you to customize the icon of a ride in the attractions menu.
This supports custom models aswell. You need to hold the wanted item in your hand.

permission: tpc.builder

### /tpc attractions setcategory [ridename] [categoryname]
<img width="625" height="22" alt="ride setcategory" src="https://github.com/user-attachments/assets/9a663635-6edc-4dfc-bebf-f57845757bc5" />

If you want to change the category of a ride. You can do this with this command.
It will move a ride between categories.

permission: tpc.builder

### /tpc attractions setlocation [ridename]
<img width="447" height="25" alt="ride setlocation" src="https://github.com/user-attachments/assets/441ce435-f4f1-4332-b73b-147f25902fad" />

This command will allow you to set a location for a ride. Clicking on a ride in the menu will teleport the player to
the location you installed for the ride. If you don't have a location installed a chatprompt will show up telling the
player that there isn't a location set for the ride.

permission: tpc.builder

# Status Command

The status command will allow you to change the status of a ride. There are currently three different types:

- Open
- Closed
- Maintenance

The command:
### /status [ridename]
<img width="563" height="45" alt="status" src="https://github.com/user-attachments/assets/8c7de58a-f19f-4c21-a860-1d55aed33efe" />

When you execute this command with the status types: open or closed.
A chatmessage will appear telling visitors the new status of the rides.

Setting a ride in maintenance will not give a message.

Tip: Put the statuscommand in a commandblock to control you statusses with more automation.

Example of statusses:

<img width="736" height="72" alt="statusses" src="https://github.com/user-attachments/assets/a65739e7-0f2a-4214-8218-058834bbc858" />
