By default, MCTowns uses an invitation/request system to get players into towns. It's probably easiest to explain by example.

Scenario:
* Alice has a town. 
* Bob wants to join Alice's town.

Method 1:

1. Alice invites Bob to join her town.
2. Bob submits a request to join Alice's town.
3. Now that Alice's invitation has a matching request, both are discarded and Bob is added to Alice's town.

Method 2: 

1. Bob submits a request to join Alice's town.
2. Alice invites Bob to join her town.
3. Now that Bob's request has a matching invitation, both are discarded and Bob is added to Alice's town.

This has two advantages:
* Alice can invite players who are offline to join her town. Then she can log off and sleep easy, knowing that if her friends log on while she is away, they can still join without her.
* Bob can request to join a town whose mayor is offline. Then he can log off and sleep easy, knowing that if the mayor logs in while he is away, they can still add him to the town while he is offline.

# Sending Invitations
Mayors are responsible for sending out invitations.

* To send an invitation, run the command `/town add player <player name>`
* To cancel an invitation, run the command `/town remove invite <player name>`
* To accept the invitation, the player should run `/mct join <town name>`

# Submitting Requests
Players can submit requests to join towns.

* To submit a request, run the command `/mct join <town name>`
* To withdraw a request, run  `</mct cancel <town name>`

# Rejecting Invitations and Refusing Requests
Sometimes things just aren't meant to be.

* To refuse a request (as a mayor), run `/town remove request <player name>`
* To reject an invitation (as a player), run `/mct refuse <town name>`

To leave a town yourself do /town remove self