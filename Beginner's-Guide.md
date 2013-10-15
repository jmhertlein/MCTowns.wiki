## CraftBukkit

CraftBukkit is the reference implementation of the Bukkit API. There are a few other implementations, such as Spout or Spigot, however they are not just the Bukkit API- they extend it to add their own. CraftBukkit is the only implementation that MCTowns is tested against, so it is what we will be using in this tutorial.

### Download

Download the [latest recommended build (the big green button)](http://dl.bukkit.org/).

### Choose a Directory

You need to select a directory to place the server's files in. Where you put it is up to you- we will refer to this folder as `$installPrefix`. Move or copy craftbukkit.jar to this folder. The file structure now looks like this:

    |
    |-$installPrefix
        |-craftbukkit.jar

### Priming Run

You should start the server for the first time, then immediately stop it. This is a 'priming run' and generates configuration files and folder that you will probably want to edit.

Open a shell (UNIX) or Command Prompt/cmd.exe (Windows) and run the following commands:

    cd $installPrefix
    java -jar craftbukkit.jar

The server now starts. Wait for it to say "Done," and stop it with:

    stop

The file structure is now:

    |
    |-$installPrefix
        |-craftbukkit.jar
        |-banned-ips.txt
        |-banned-players.txt
        |-bukkit.yml
        |-help.yml 
        |-ops.txt
        |-permissions.yml
        |-plugins/
        |-server.log
        |-server.properties
        |-white-list.txt  
        |-world/
        |-world_nether/
        |-world_the_end/

The server is now fully prepared.

## MCTowns

### Download

Download the latest 'Release' file from the [MCTowns download page.](http://dev.bukkit.org/bukkit-plugins/mctowns/files/)

### Installation

Move the JAR file into `$installPrefix/plugins/`.

Now, start and stop the server again (as you saw above).

MCTowns is now fully installed and configuration files have been generated in `$installPrefix/plugins/MCTowns/`.

### Configuration and Usage

Refer to these pages for configuration and usage:

* [General Overview](https://github.com/jmhertlein/MCTowns/wiki/Concepts)
* [Using WorldEdit and WorldGuard](http://wiki.sk89q.com/wiki/WorldGuard/Regions)
* [Creating and Managing Towns - Admin](https://github.com/jmhertlein/MCTowns/wiki/Creating-and-Managing-Towns-(Admin\))
* [ Managing Your Town - Mayor](https://github.com/jmhertlein/MCTowns/wiki/Managing-Your-Town-(Mayor\))

Refer to the [rest of the wiki](https://github.com/jmhertlein/MCTowns/wiki) for further help.