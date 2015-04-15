# Overview

It's not uncommon that you will want players to be able to purchase plots from your town. This is usually used in conjunction with players joining your town by purchasing a plot. This article will detail the steps required to achieve this.

# Configuration

**Please make sure you have both Vault and a Vault-compatible economy plugin installed.**

In `/plugins/MCTowns/config.yml`, you need to change the following line:

    economyEnabled: false

to

    economyEnabled: true

# Usage

In our example, the blue blocks are the outline of the territory, and the yellow outline is the plot. 
![Example Town](https://i.imgur.com/JyLm4LQ.png)

First, we need to enable "buyableplots" for the town.

    /town economy buyableplots true

![Setting buyable plots to true](http://i.imgur.com/nelowvC.png)

Then we need to set the specific plot as buyable.

    /plot economy forsale true

![Setting the plot for sale](http://i.imgur.com/AZHN6Gc.png)

Finally, we need to put up the sign announcing its sale.

    /plot sign build

![Building the sign](http://i.imgur.com/Qlcmwo6.png)

`/plot sign build` is a bit of a special command. It constructs a sign in where it thinks the "middle" of the plot is. This is usually pretty reliable, but if you have a plot that has an unusual shape or multiple levels (i.e. if the plot is for a pre-build house and you want the sign inside the house, instead of on the roof) you may need to run `/plot sign setpos` to set the sign's position- simply look at the block you want the sign to be *on top of* and run the command. 

Beyond this, when you actually run `/plot sign build`, the sign will be pointed so it is facing you. So if you want the sign to point a different direction, simply move yourself and run `/plot sign demolish` and `/plot sign build` again.

![Move your character to change the direction the sign faces.](https://i.imgur.com/RaLdPLT.png)

## Buying the Plot

For a player to buy the plot, they simply have to punch it, then run `/mct confirm`. If they have enough money, the plot will now be theirs! And if the town uses the "economyJoins" method, then players can do this even if they are not a member of the town and they will automatically join the town.