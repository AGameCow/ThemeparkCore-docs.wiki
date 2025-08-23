# Shop Component

You can make your very own shops with this component.
This page is a step by step guide how the Themepark shop component works.
Shops are the main way to spend money in-game.

## Commands:

## /shop create [name]
<img width="195" height="26" alt="shop create" src="https://github.com/user-attachments/assets/e864c2e4-90b4-46ed-ade0-9960e610ba31" />

Execute this command to create a shop.

permission: tpc.builder

## /shop delete [name]
<img width="187" height="26" alt="shop delete" src="https://github.com/user-attachments/assets/6202f142-41f0-40ae-8b30-360e42637c79" />

Execute this command to delete a shop.

permission: tpc.builder

## /shop open [name]
<img width="172" height="27" alt="shop open" src="https://github.com/user-attachments/assets/acea8f0d-f863-4237-8713-48462a1aea0a" />

There are two ways to open a shop, this command is just the test version of it only executeble by your themepark staff.

permission: tpc.builder

## /shop edit [name]
<img width="162" height="26" alt="shop edit" src="https://github.com/user-attachments/assets/a5ad2ec7-ba53-499e-80ac-2ae1e689868d" />

This is the command that allows you to actually build your shop.
Building a shop needs to precision, but is very easy.
When executing this command an empty GUI will pop up.

You can drag any item into the GUI. Modeldata / Displaynames and lore will work.

Example:

<img width="356" height="444" alt="yes" src="https://github.com/user-attachments/assets/120f0654-5b09-41f3-8afd-61e8006366f3" />

Close the menu to save it.
Re-open it if you want to setup price or category.

### Setting up the price

Open the menu with /shop edit (name)

Shift + leftclick the item that you want to give a pricing.
A chatprompt will pop-up. Type your desired price in the chat to apply.

Note: If you just put in the item, you have to re-open the menu first.

<img width="433" height="33" alt="lol" src="https://github.com/user-attachments/assets/92f6e7a8-a051-45de-a79d-bb1a1a6cabb9" />

permission: tpc.builder

### Changing the category.

Open the menu with /shop edit (name)

Rightclick the item that you want to give a category.
A chatprompt will pop-up. Type your desired category in the chat to apply.

Note: If you just put in the item, you have to re-open the menu first.

<img width="456" height="37" alt="lol" src="https://github.com/user-attachments/assets/38e91f2f-6cba-455d-9172-f5863aa770ca" />

As you can see there are 4 categories.
- Hats
- Items
- Collector Items
- Food

**Hats:** 
When an item is in the hats category and a player buys it. The hat isn't given to 
the players inventory. It will end up in their backpack. In their backpack they get equip it
by clicking on the item in the hat category.

**Items**
When an item is in the items category and the player buys it. The item isn't given to
the players inventory. It will end up in their backpack. In their backpack they can drag it
into their inventory. This category is for regular items.

**Collector Items**
When an item is in the collector items category and the player buys it. The item isn't given to
the players inventory. It will end up in their backpack. In their backpack they can drag it
into their inventory. This category is for rare or expensive items.

**Food**
When an item is in the food category and the player buys it. The item will be put into the players inventory.
This is the only category that does it.

When the player rightclicks the item, the player will eat it.

**The fooditem is the only item that can be bought multiple times!**

permission: tpc.builder

### /shop addregister (name) x y z

<img width="386" height="22" alt="shop addregister" src="https://github.com/user-attachments/assets/ff05f701-aa58-40fc-95a8-676cddb3a2df" />

This is the second way to open a shop, this is the main way for players.
A register is a interaction entity. When a player interacts with it, it opens the shop.
The coords is the location of the interaction entity.

If you put a head or register model, you can simply use the same x y z value to let it work.
Example:

<img width="854" height="480" alt="2025-08-23_17 07 19" src="https://github.com/user-attachments/assets/b80bf4a5-b6d0-4722-8c37-1730768e35bb" />

I ran a command that puts the register at the location of the red circle.
Whenever a player rightclicks the skull at the register table, the shop will open letting people buy it contents.
You can also make multiple registers for the same shop. So when you have multiple stands, you don't have to make multiple shops containing the same
items.

permission: tpc.builder

### /shop resetregisters (name)
<img width="272" height="25" alt="shop resetregister" src="https://github.com/user-attachments/assets/3478b02d-e841-48a6-8e83-412484502984" />

When executing this command all registers of the named shop will be removed.

permission: tpc.builder



