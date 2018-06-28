# Getting Started
This page assumes you have already [installed](https://github.com/compewter/whoof/wiki/Installation) and [configured](https://github.com/compewter/whoof/wiki/Configuration) whoof.

### Starting the Server
cd to the root of the project.  
`$ npm start`

You will see some logging as the server gets started. After a few seconds you should see something like:
```sh
  Starting the development server...

  Compiled successfully!

  The app is running at:

    http://127.0.0.1:3000/
```

The IP and port listed there are for the admin web app. These are read from the .env file you should have modified as described in [Configuration](https://github.com/compewter/whoof/wiki/Configuration)

### Admin Page
Open your web browser and load the URL logged by the server. If you set the environment variable for an admin app password you will be prompted to provide that password. Otherwise you should see the admin interface:
![ss](https://user-images.githubusercontent.com/9021719/42005904-aad7d7b6-7a2b-11e8-8c07-cb254deb06c0.jpg)

From here you can explore:
* [Hooking](https://github.com/compewter/whoof/wiki/hooking)
* [Attacking](https://github.com/compewter/whoof/wiki/Attacks)
* [Creating and Modifying Attacks](https://github.com/compewter/whoof/wiki/Creating-&-Modifying-Attacks)
* [Importing and Exporting Attacks](https://github.com/compewter/whoof/wiki/Importing-&-Exporting-Attacks)
* [Using the Terminal](https://github.com/compewter/whoof/wiki/Terminal)