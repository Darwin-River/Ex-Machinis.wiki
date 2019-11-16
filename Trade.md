In Ex Machinis, spacecraft can use scripted protocols to add or remove materials from the cargo hold of other spacecraft via the resource_effects table. Other than the obvious inventory and cargo hold constraints, there are no limits on how much material can be transferred between two spacecraft that are owned by the same player.  However, if a drone attempts to access the cargo hold of another player’s spacecraft, the interaction will be governed by the market bids that the targeted spacecraft places against specific resources that are added to or removed from its hold.

These market bids are placed and adjusted by protocols that reference the market_effects table. The market_effects table works by directing the Events Engine to generate buy and sell events that adjust the drone’s criteria for accepting cargo from or releasing cargo to another player’s drones.

By using protocols that evoke the market_effects table, players can set the costs at which the drone will automatically purchase or sell a particular resource from or to another player.  The market_effects table also sets limits on the amount of a resource that the drone will buy or sell.  

Whenever a drone attempts to remove a resource from the hold of another player’s drone, the Event Engine will:
1. For the drone that is losing the materials, look for the most recent “sell” event that sets a price and quantity of the requested item.
2. For the drone that is losing the materials, confirm that removing the requested resource from the cargo bay will not drop the resource amount below that minimal amount indicated by the event.
3. For the drone that is receiving the materials, confirm that the owner has enough credits to cover the price of the requested materials as set by the sell event. If necessary, the Event Engine will adjust the transferred amount to match the available credits.
4. Remove the materials from the cargo hold of the targeted drone and transfer enough credits between players to cover the purchase.

Whenever a drone attempts to deposit a resource into the hold of another player’s drone, the Event Engine will:
1. For the recipient drone, look for the most recent buy event that sets a price and quantity of the requested item.
2. For the recipient drone, confirm that adding the requested resource from the cargo hold will not exceed the capacity of the cargo hold or exceed the upper limit placed on the drone by the buy event.
3. For the recipient drone, confirm that the owner has enough credits to cover the price of the received materials as set by the buy event. 
4. Add materials to the cargo hold of the recipient drone and transfer enough credits to cover the transaction from one player to the next.
