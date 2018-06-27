# Configuration
Configurations are made by editing the .env file in the root directory.

**VICTIM_SESSION_SECRET**  
  _Used by express-session to generate a secure session cookie for victims_  
**VICTIM_SOCKET_IP**  
  _IP address for this server as accessed by victims. This is the IP which victim sockets connect to_  
**VICTIM_SOCKET_PORT**  
  _Port used by victim sockets_

**ADMIN_APP_IP**  
  _IP address for this server as accessed by admins. This is the IP which the admin app and sockets will use_  
**ADMIN_APP_PORT**  
  _Port on which the admin web app listens_  
**ADMIN_SOCKET_PORT**  
  _Port used by admin sockets to access attacks and victims_  

**ADMIN_APP_PASSWD**  
  _Setting this will force this password to be provided to access the admin app. Set to an empty string if you don't want to password protect the admin interface_

Example:
```
const vars = {
  "VICTIM_SESSION_SECRET": "SET_ME",
  "VICTIM_SOCKET_IP": "127.0.0.1",
  "VICTIM_SOCKET_PORT": 8080,
  "ADMIN_APP_IP": "127.0.0.1",
  "ADMIN_APP_PORT": 3000,
  "ADMIN_SOCKET_PORT": 1337,
  "ADMIN_APP_PASSWD": ""
}
```