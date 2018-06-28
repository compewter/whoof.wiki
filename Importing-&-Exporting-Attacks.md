# Importing & Exporting Attacks
whoof comes with a small sqlite3 database of attacks which can be found in _/db_. In addition to [creating attacks](https://github.com/compewter/whoof/wiki/Creating-&-Modifying-Attacks), you can import and export attacks.

### Importing
To import attacks click on the import button:  
![ss](https://user-images.githubusercontent.com/9021719/42055157-28e47dc2-7acb-11e8-9855-2cda74f7f84f.jpg)  
This will prompt you with an open file dialog where you can select one or many attacks to import.

Check the terminal for logs indicating the attack was successfully imported and saved.  
![ss](https://user-images.githubusercontent.com/9021719/42057633-d965fc46-7ad2-11e8-8710-bb4dbcddd0b7.jpg)

### Exporting
To export an attack select it from the attack section and click the export button:  
![ss](https://user-images.githubusercontent.com/9021719/42057750-26be00d8-7ad3-11e8-85e4-6ae311a35276.jpg)  
Your browser will download a .json file of the attack named "{attack_name}_whoof_export.json". This file can then be used for importing.

**WARNING!** Be careful when importing attacks, as these functions are parsed and executed in your browser. Open the json file in a text editor and make sure you understand what it is doing before running it in your browser. For details on how to build and edit attacks, see [Creating & Modifying Attacks](https://github.com/compewter/whoof/wiki/Creating-&-Modifying-Attacks). 