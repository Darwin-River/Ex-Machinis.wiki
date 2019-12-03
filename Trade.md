In Ex Machinis, spacecraft can use scripted protocols to add or remove materials from the cargo hold of other spacecraft via the resource_effects table. Other than the obvious inventory and cargo hold constraints, there are no limits on how much material can be transferred between two spacecraft that are owned by the same player.  However, if a drone attempts to access the cargo hold of another player’s spacecraft, the interaction will be governed by market bids, which the targeted spacecraft places against specific resources that are added to or removed from its hold.

# Placing Market Bids
These market bids are placed and adjusted by protocols that reference the market_effects table, which is addressed in the Protocols Section of this manual. The market_effects table works by directing the Events Engine to generate buy and sell events that adjust the drone’s criteria for accepting cargo from or releasing cargo to another player’s drones.

By using protocols that evoke the market_effects table, players can set the costs at which the drone will automatically purchase or sell a particular resource from or to another player. The market_effects table also sets limits on the amount of a resource that the drone will buy or sell.  

# Acting on Market Bids
One player's drone can act on the bids of another player's drone by adding or removing resources from the drones's cargo hold in accordance with existing buy or sell bids. Buy bids permit another player's drone to add a specific resource to the bidder's cargo hold in exchange for money. Similarly, sell bids allow another player's drone to remove resources from the cargo hold at a price that its set by the bid.  

A drone can only **add** a resource to the cargo hold of another player's drone if:
1. The affected drone has placed a buy order for the resource. 
2. The added resource doesn't exceed the amount of material permitted by the buy order or the cargo capacity.

If materials are successfully added to the cargo hold, the Event Engine automatically creates two new concurrent events that are associated with the action:
1. The first event deposits the correct amount of credits in the acting drone's bank. This amount is set based on the amount of material successfully added to the hold and the unit price set by the buy order.
2. The second event removes the same amount of credits from the affected drone's  bank. It is possible for the number of credits to go negative.

A drone can only **remove** a resource from the cargo hold of another players drone if:
1. The affected drone has placed a sell order for that resource, and
2. The depletion event doesn't drop the amount of resource in the affected drones cargo below zero or below the limit set in the sell order.

If the materials are successfully removed from the cargo bay, the Event Engine automatically creates two new events associated with the action:
1. The first event deposits the correct amount of credits in the affected drone's bank. This amount is set based on the amount of material removed from the hold and the unit price set by the buy order.
2. The second event removes the same amount of credits from the depleting drone's  bank. It is possible for the number of credits to go negative.

# Example 1

If a player decides to sell iron ore from one of his drones, he will invoke a protocol, which pulls three values from the stack.  The first value is the Resource ID of the material he wants to sell, the second value is minimum amount of the resource he wants to maintain in the drone's cargo hold (ie. a quantity of iron ore that is NOT for sale), and the third value indicates the unit price that he is requiring for the ore.  The Game Engine uses this information to create a sell-type event, which sets minimums for quantity and cost on the indicated resource via the events.new_quantity and events.new_redits fields.  When the Event Engine processes this event, it simply marks it as complete (events.outcome=1). It doesn't need to make any checks on the availability of resources because no resources are being created or depleted.

When another player wants to buy iron ore he will search the database for sell events and discover that the drone described above is selling some amount of ore (ore for sale = total amount in cargo - minimum amount in sell event) for a certain price (indicated in the sell event's new_credits field).  Consequently, the buyer will send one of his drones to the location of the drone that's selling the resource and invoke a transfer protocol, which moves cargo from the hold of the selling drone to the hold of his own drone. This transfer protocol will use resource_effects table entries to deplete a specified amount of the ore from the selling drone's cargo and add an equivalent amount of the resource to its own cargo.  

When the Event Engine processes the resulting depletion event (removing the ore from the seller's cargo), it will ensure that the indicated amount of resources are available for sale and that the player who is initiating the transfer has enough credits in his bank to pay for the materials.  If both conditions are satisfied the depletion event will occur and the Event Engine will remove the required money from the buyer's account and place it in the seller's account.  Otherwise the event will be blocked and the other events associated with that action will be aborted.