# CLI Commands List (Comprehensive)
This section will list and explain the purpose of each command MCTowns uses.

## /mct
* /mct info player <player name>

    >Prints information about the specified player.

* /mct info town <town name>

    >Prints information about the specified town.

* /mct addtown <town name> <mayor name>

    >Creates a new town. The specified mayor is the only inhabitant, and the mayor must be online.

* /mct removetown <town name>

    >Permanently removes the specified town. This command has no undo and no confirmation or warning. Be careful!

* /mct list towns (page)

    >Lists the towns which are present on the server. Page is an optional argument for switching between pages if there are lots of towns.

* /mct list invites

    >Lists all pending town join invites issued for the player who executes the command.

* /mct list requests

    >Lists all the town join requests that have been issued by the player who executes the command.

* /mct join <town name>

    >Accepts (if an invitation has already been issued) or requests to be allowed to join the specified town.

* /mct refuse <town name> (all)

    > Refuses the specified town's join invitation. If "all" is appended, all the pending invitations for the player will be refused at once.

* /mct cancel <town name>

    >Cancels a request that the executing player has issued with "/mct join".

* /mct confirm

    >Confirms the purchase of a plot.

* /mct convert <town name> <parent region name> <desired district name>

    >Attempts to convert a given WorldGuard region into a Territory. The given WG region will be made the Territory, a District with the same region as the Territory will be made, and all child plots of the WG region will be transferred to the new District region. Applies all special MCTowns-specific naming conventions.

* /mct purge

    >Attempts to release as much memory that MCTowns is using as is possible. Anything that would be lost on a reload will be lost (will NOT mess up regions or your Towns).

## /town