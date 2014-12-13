# Town Banks

## Overview

MCTowns provides both a bank for blocks and for currency. The currency bank is just a simple holder for currency that anyone can deposit into, and only mayors and assistants can take from. The block bank has both a deposit box, and the actual bank. Anyone can use the deposit box to place items into the bank, but only mayors and their assistants can access the bank itself to view or remove items.

## Commands

Deposit currency: `/town bank deposit currency <amount>`

Withdraw currency: `/town bank withdraw currency <amount>`

Open the deposit box: `/town bank deposit blocks`

Open the bank: `/town bank withdraw blocks`

## Deposit Box

The deposit box provides an easy way for anyone to deposit into their town bank. To bring it up, run `/town bank deposit blocks`. 

![Deposit Box](https://i.imgur.com/UTfxIPH.png)

An inventory opens that allows you to deposit blocks into it just like a chest. When you close the inventory, all the contents will be deposited into the town bank. If any of the items cannot be deposited, you will see a message and the item will remain in your inventory.

![The town bank.](https://i.imgur.com/wZWfOOo.png)

If the mayor then opens the bank itself, they will be able to see all the things people have deposited.