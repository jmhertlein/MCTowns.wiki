## Overview
Since v2.2.0, MCTowns includes the MCT Remote Admin Client, a cross-platform (GNU/Linux, Windows, Mac) desktop application.to manage your towns without logging in to Minecraft. It also lets you view the MCTowns configuration settings, and view towns, territories, plots, and players in a cleaner fashion than can be done in-game.

## Getting Started
### Download
The client can be downloaded from the BukkitDev [file listing](http://dev.bukkit.org/bukkit-plugins/mctowns/files/). 

### Installation
There is none. Similar to minecraft.exe or minecraft.jar that you download from minecraft.net, just double-click the file and it'll launch. A `.desktop` file is also available for GNU/Linux.

### Key Generation
1. Click the ![System Users](http://upload.wikimedia.org/wikipedia/commons/1/1d/Gnome-system-users.svg) icon to open the Identity Manager
2. Click the ![New Identity](http://upload.wikimedia.org/wikipedia/commons/2/2d/Gnome-contact-new.svg) button to cause the New Identity Generation panel to appear.
3. Enter your minecraft username in the "Key Pair Username" field
4. Leave the Key Length as-is (2048 bits).
5. Click ![Go](http://upload.wikimedia.org/wikipedia/commons/2/26/Gnome-emblem-generic.svg) to generate a new identity.
6. Click ![Export](http://upload.wikimedia.org/wikipedia/commons/0/0c/Gnome-document-save-as.svg) in the top-middle of the window.
7. Navigate to your desktop (or wherever you want) and click "Export". This creates a file that is the "public" half of your identity. Get this file to your server owner somehow (copy+paste the contents into chat, email it, upload it to a file-sharing site... whatever you need to do.)
8. Close the identity manager window.

### Connecting
Now, just type in the name of your server and click the green connect button. There you go!

## Setting Up the Server
1. Open the MCTowns plugin config file and set `remoteAdminServerEnabled: false` to be `remoteAdminServerEnabled: true`.
2. Restart your minecraft server.
3. Allow traffic (in and out) on port 3333 (or whatever port you specify in the MCTowns config) through your firewall/NAT system.
4. For each player who will be allowed to use the client, tell them to follow the "Getting Started" steps to generate an identity file. You should place this file in `.../plugins/MCTowns/auth_keys/`.
5. Optionally, edit the file and set their `group:` attribute to whatever permission group you want them to be in. See the page on [Configuring Remote Admin Client Permissions](#) for more information about groups and permissions. By default, they will be able to look at everything, but change nothing.
6. No need to restart the server. Just tell the user it's okay to connect now.