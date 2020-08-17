**When using a Mac:**

1. Sign into VPN (https://its.uiowa.edu/vpn)
* Enter hawkid for username, and sms for password
* The GUI will appear again. Enter your password in the first field and sms code that was texted to you in the password field

2. Open your Finder app, and then click Go -> Connect to server...
* Enter this server address: `smb://itf-rs-store15.hpc.uiowa.edu/vosslabhpc/`
* For name enter hawkid and password enter hawkid-password

3. You should then see the server in your Finder viewer, and in the terminal it should show up under `/Volumes/` like:
```
(base) PSYC-M095:~ mwvoss$ cd /Volumes
(base) PSYC-M095:Volumes mwvoss$ ls
Macintosh HD	vosslabhpc
(base) PSYC-M095:Volumes mwvoss$ 
```