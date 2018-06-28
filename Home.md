# whoof (Web-Browser Hooking Framework)
whoof is an early stage lightweight web browser hooking framework. A web browser hook can be thought of as a backdoor in a web page allowing an attacker to execute commands in the page with or without the visitor noticing.

![ss](https://user-images.githubusercontent.com/9021719/42063428-75a3dae8-7ae6-11e8-98cb-9e11c58d10be.jpg)

whoof is written with Node.js and uses WebSockets (via [socket.io](https://socket.io)) to create channels between admins and hooked pages.  
There are three different ports used by whoof:  
1. Victim Sockets
2. Admin Sockets
3. Admin Web App

These are configurable as described in [Configuration](https://github.com/compewter/whoof/wiki/Configuration).

To get started follow the instructions in the [Installation](https://github.com/compewter/whoof/wiki/Installation) and [Configuration](https://github.com/compewter/whoof/wiki/Configuration) wiki pages before going through the [Getting Started](https://github.com/compewter/whoof/wiki/Getting-Started) page.

Once you're up and running you will be able to access the admin web app:
![ss](https://user-images.githubusercontent.com/9021719/42005904-aad7d7b6-7a2b-11e8-8c07-cb254deb06c0.jpg)

From here you can explore:
* [Hooking](https://github.com/compewter/whoof/wiki/hooking)
* [Attacking](https://github.com/compewter/whoof/wiki/Attacks)
* [Creating and Modifying Attacks](https://github.com/compewter/whoof/wiki/Creating-&-Modifying-Attacks)
* [Importing and Exporting Attacks](https://github.com/compewter/whoof/wiki/Importing-&-Exporting-Attacks)
* [Using the Terminal](https://github.com/compewter/whoof/wiki/Terminal)

If you've got ideas or notice bugs please feel free to open an issue.