# First things first
Install the module through Foundry's module marketplace or by using the manifest URL. There are no dependencies for Emissary, so don't worry about installing anything else. Make sure you turn on the module!

Next, the most important part to ensure full functionality of the module is to make sure each player has claimed their character. To do this, right click the player in the user panel (default bottom-left of the screen) and open the user configuration.

<img width="292" height="94" alt="image" src="https://github.com/user-attachments/assets/4d432cd4-4ea0-4520-83b2-a3efd35502a9" />

Near the bottom of the window, select a character that you own in the "Player Character" drop-down box.

<img width="432" height="160" alt="image" src="https://github.com/user-attachments/assets/96bc5e2e-81f8-4e2e-9739-3f8ada5681a1" />

Save the configuration. Your character's name should appear to the right of your player name.

<img width="192" height="79" alt="image" src="https://github.com/user-attachments/assets/226098ed-29be-489c-b898-a0cf7e381901" />

It is important to have each player claim a character - this is how the "Notoriety" tab knows who to allow for reputation. More on that in another page.

# Settings
The next part of configuring Emissary is to head over to the "Configure Settings" menu on the "Game Settings" tab.

<img width="349" height="333" alt="image" src="https://github.com/user-attachments/assets/d597eed2-7492-4f21-a34e-485665b54af4" />

Head to the Emissary section, and then click on "Emissary Reputation Settings" to open the settings menu.

<img width="777" height="220" alt="image" src="https://github.com/user-attachments/assets/d9753ec9-4ef9-4813-821b-009e5eb2a1cc" />

<br>
<hr>
<img width="644" height="888" alt="image" src="https://github.com/user-attachments/assets/326a118a-e4f2-4daa-b34a-b0ccaed6fb29" />

Emissary works on the concept of three different types of reputation tracking:
- Faction: The relationship between an entity and the entire party
- Interpersonal: The relationship between a person and the entire party
- Notoriety: The relationship between individual party members and an entity

The way that you decide to implement these types of tracking are largely irrelevant, for example you can use "Faction" reputation to track people and "Interpersonal" to track cities, or whatever you want. However, there are some defaults that expect that the reputation trackers are used in a certain way. The only one that truly works differently is the "Notoriety" reputation, which tracks the reputation of individual party members with an entity.

The settings for each of the types of reputation are largely the same:
<hr>
<img width="602" height="132" alt="image" src="https://github.com/user-attachments/assets/6a487c0e-27a5-4ac5-b26c-5d533f51f5b4" />

- Reputation Range:
  - This is where you can set what the upper and lower bounds of a reputation can be. For example, if the maximum is set to 100, the group can never get 101 reputation.
<hr>
<img width="615" height="349" alt="image" src="https://github.com/user-attachments/assets/d73b984e-550b-42af-ac65-aaa50949a048" />

- Reputation Increments:
  - This is where you can set the breakpoints where the "disposition" changes.
  - You can set the label, the minimum and maximum thresholds, and the color that represents each increment. 
  - If you want more or less increments, you can use the Delete Row ( - ) and Add Row ( + ) buttons on the right side of each row.

<hr>

<img width="605" height="279" alt="image" src="https://github.com/user-attachments/assets/ee65225a-a636-4626-9441-10a5a9d3207b" />

- Reputation Controls:
  - This is where you can set what each of the add/remove reputation buttons do.
  - You can set the label, the amount changed with each click, and the icon that represents the control.
  - When changing the icon, visit https://fontawesome.com/ to find an icon you like, then only put the classes within the box, without the `<i>` tags. For example, if you want the smile icon, only enter `fa-regular fa-face-smile`.
  - If you want more or less controls, you can use the Delete Row ( - ) and Add Row ( + ) buttons on the right side of each row.

<hr>

<img width="608" height="98" alt="image" src="https://github.com/user-attachments/assets/2c072b7a-5c04-4eea-a4f3-21420aadeda3" />

- Hidden Elements:
  - This section allows you to choose which elements are hidden from players.
  - You can choose to hide the increment color, increment name, image, linked journal entry, and/or the current reputation.

<hr>
<img width="610" height="36" alt="image" src="https://github.com/user-attachments/assets/16e4fcd1-afc8-4854-bd43-c25ab738f05e" />


There may be a situation where you make a lot of changes, and then hate the changes you made to a section. You can press the "Reset Defaults" button to the right of each setting to reset them to their default values.

<hr>
<img width="604" height="299" alt="image" src="https://github.com/user-attachments/assets/0ca1ef85-d59c-4510-a5a3-9ad01d33c0f9" />


There is also a preview section at the bottom of the settings menu. This way, you can see what an entry in the reputation tracker will look like before you apply the settings. The buttons are non-functional, but clicking on an element will cycle through each of the increments, showing you what a player will see. The only exception, for ease of the GM, is that the reputation control and meta control buttons at the bottom of the entity can only be viewed by the GM and not the players.

Once your settings are to your liking, you can continue to learn about the reputation tracker and begin creating your entities.