## Overview

Town banks are a convenient way for members of a town to collaborate on a building project. Residents can open a town's bank and deposit things into it, and mayors and assistants can check and remove them. 

Each town's bank has two parts- One is currency-based and just holds currency, and has the commands:

* `/town bank withdraw currency <amount>`
* `/town bank deposit currency <amount>`
* `/town bank check currency`

They work like you would expect them to. The other part of a town's bank holds blocks, and is basically just a chest that only mayors and assistants can remove from, but anyone can deposit into. 


## Depositing Into Your Town's Bank (Resident)

To deposit blocks into your town's bank, simply type `/town bank deposit blocks`. This will open a chest interface. Put your blocks into it, and close the 'chest.' You will see some messages about whether or not your items fit into the bank. If they did not fit, it will return them to you. The Deposit Box is 'smart' in that it will do whatever it can to cram your items into the bank- either by maxing out existing stacks or creating new ones. If it's possible for it to go into the chest, the deposit box will be able to handle it.

## Viewing, Withdrawing from, and Depositing into Your Town's Bank (Mayor) 

You have a few options here. If you are so inclined, you can just use the above method to deposit into the bank via a deposit box. However, if you want to view the contents or remove stuff, you can use `/town bank check blocks` or `/town bank withdraw blocks` - Both do exactly the same thing: They open up the town's actual bank (NOT a deposit box). Here, you can add, remove, or just look at the contents and manage them just like you would any other chest.