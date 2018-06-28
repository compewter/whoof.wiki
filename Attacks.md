# Attacks

After a victim has been [hooked](https://github.com/compewter/whoof/wiki/Hooking) you can target hooked pages for attacks.

To target a page simply toggle the victim in the victims section and select the page(s) you want to attack:
![ss](https://user-images.githubusercontent.com/9021719/42006398-67525108-7a2e-11e8-83a1-7995ea7a3dcd.jpg)

Now select an attack from the attacks section:
![ss](https://user-images.githubusercontent.com/9021719/42006426-9c7dd988-7a2e-11e8-8c51-7b36dc1b3a1a.jpg)

For this example I have selected the attack _Log_. This attack is good for testing and examples as all it does is log your input in the console of the targeted page.

### Attack Inputs
Attacks can have zero or many inputs. In our example, _log_, there is an input for what you would like to pass to console.log() in the victims page.

### Execute Attack
To execute an attack on your targets you click on the button with a bomb icon:  
![ss](https://user-images.githubusercontent.com/9021719/42006615-ba33c824-7a2f-11e8-9065-06fd0c502dd5.jpg)  
When an attack is executed you will likely see information logged in the terminal section of the admin page:
![ss](https://user-images.githubusercontent.com/9021719/42006694-4e687bb6-7a30-11e8-90d5-49cebf96c98e.jpg)  
Note this example attack is particularly verbose as it has instructions to log it's progress.

### Favorite Attack
Attacks can be favorited in the attack section by clicking on the star icon:  
![ss](https://user-images.githubusercontent.com/9021719/42064170-109b529e-7aea-11e8-9a10-14c41013f331.jpg)  
Only favorite attacks will be listed when an admin initially loads the web app. Other attacks can be found using the search bar.

### Edit Attack
To edit an attack you can click on the edit button:  
![ss](https://user-images.githubusercontent.com/9021719/42006785-ca9b972c-7a30-11e8-8065-b902665d367d.jpg)  
For details on this see [Creating Attacks](https://github.com/compewter/whoof/wiki/Creating-&-Modifying-Attacks).

### Export Attack
To export an attack you can click on the export button:  
![ss](https://user-images.githubusercontent.com/9021719/42006863-45790e52-7a31-11e8-9ba4-ccbd35c34a54.jpg)  
This will download the attack in JSON format which can be imported as described in [Importing Attacks](https://github.com/compewter/whoof/wiki/Importing-&-Exporting-Attacks).

### Attacking with the Terminal
Additionally you can use the terminal to execute your commands in target pages. This process is described in detail in [Terminal](https://github.com/compewter/whoof/wiki/Terminal).