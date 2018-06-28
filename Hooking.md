# Hooking Victims
Victims are hooked by causing a browser to load http://{VICTIM_SOCKET_IP}:{VICTIM_SOCKET_PORT}/hook.js. The IP and port of the socket server is configurable as described in [Configuration](https://github.com/compewter/whoof/wiki/Configuration).

If you are attempting to hook a browser over the internet you will need to use your public IP address and have the port forwarded. If you are doing this over a LAN you can use your internal IP but make sure your firewall is not configured to deny requests on that port.

An example page which has the hook included as a script tag can be loaded via http://{VICTIM_SOCKET_IP}:{VICTIM_SOCKET_PORT}/victim-example.html. There is nothing on this page other than a header, but it will allow you to explore what's possible.

When a victim is successfully hooked, you will receive a notification (assuming you allowed notifications with your browser), and you will see a victim pop up in the victims section of the admin page:
![ss](https://user-images.githubusercontent.com/9021719/42006220-6e1d5718-7a2d-11e8-800f-20b5a08037c8.jpg)

You can toggle viewing the current active pages of a victim by clicking on the victim in the victims section:
![ss](https://user-images.githubusercontent.com/9021719/42006306-e518c384-7a2d-11e8-8299-1c7ba38780df.jpg)

Clicking on a page will target that page for attack, as described in [Attacks](https://github.com/compewter/whoof/wiki/Attacks)