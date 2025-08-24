# SignControl Component
Sign control is now the main way to control rides and systems in the theme park. Setting it up is easy and can be used for anything. 

In this section of the documentation, we'll discuss creating and controlling systems this way.

## Main Command(s):
```
/controlsigns give
```
This provides you with the tools you need to create signs and link them to sign control.

```
/controlsigns rulelist
```
This will give you something with text in your screen, no idea what, Mike needs to add this.

## The management menu:
<img width="259" height="192" alt="image" src="https://github.com/user-attachments/assets/69aa2577-c2a4-4848-8330-222501786658" />

### Setblock Coords:
<img width="277" height="193" alt="image" src="https://github.com/user-attachments/assets/6f7db048-e42e-415f-9b08-f87688cc36f9" />

You'll now receive a message asking you to click on a block. Right-click on the block you want to control. Once you click on the block, it's connected, and 
the chat will indicate that the "setblock" location has been saved.

<img width="476" height="246" alt="image" src="https://github.com/user-attachments/assets/3b11c8f7-316c-4423-90fc-21196b1e6e47" />

### Type:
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



