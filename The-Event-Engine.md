The Event Engine (EE) is a C++ application that runs continuously in the background and monitors the Events Table for events that have occurred but have not yet been processed (outcome = 0).  When it finds such an event, the EE makes sure the event can still take place (i.e. the required conditions and resources exist), converts changed quantities to total quantities, determines if and when other spacecraft will observe the event, and cleans up expired events.  

The Events Engine takes the following steps when evaluating events:

1. The EE scans the events table for any unprocessed events (outcome = 0) that occurred earlier than the current game time and are not associated with an aborted action.

2. Whenever the EE processes a harvest event (events.event_type = 1), the it multiplies the events.new_quantity value by the abundancies.multiplier value for the first entry in the abundancies table with the same drone location and resource values as indicated by the event.  If a matching entry is not found in the table, events.new_quantity is set to zero, indicating that the resource cannot be harvested from that location.

3. When it finds such an event, the EE will update the resource, credit, and cargo quantities so they represent total values rather than changes in the total value.  Important: This adjustment will NOT be performed on events associated with market actions.  Depending on the affected quantity, the EE will compute the totals as follows:
* new_quantities. The EE will search for the last processed event with the same drone, resource, installed, and locked values (if such an event exists) and add that quantity to the new_quantities field of the current event.  If the resulting value is less than zero the event will not occur.
* new_cargo.  The EE will search for the last processed event with the same drone and add that quantity to the new_cargo field of the current event.
* new_credit.  The EE will search for the last processed event for any drone belonging to the owner of the current drone and add the quantity of the new_credit field of the current event. 

4. Next, the EE will ensure that the conditions are sufficient for the event to take place.  It will do so by checking for the following errors:
* The local field is set to true but the affected drone is not local. The outcome will be set to -1 if this error is detected.
* The affected ship contains insufficient resources of the indicated state (identical resource, locked, and installed values) to accommodate a depletion event. This happens when the newly computed new_quantity field is less than zero. The outcome will be set to -2 if this error is detected.
* There affected ship contains insufficient cargo space to accommodate the accumulation event. This happens when the recently computed new_cargo value is greater than the cargo capacity of the drone (found in hull table).  The outcome will be set to -3 if this error is detected.
* The player has insufficient credits to cover the purchase price of transferred items.  The outcome will be set to -4 if this error is detected.
* The depletion event will violate the affected drone’s self imposed lower limit for the resource. This only applies to cases in which the acting and affected ships are different. The outcome will be set to -5 if this error is detected.
* The accumulation event will violate the affected drone’s self imposed upper limit for the resource. This only applies to cases in which the acting and affected ships are different. The outcome will be set to -6 if this error is detected.
* The Depletion Price for items being removed from the cargo bay of a non-allied ship is equal to or greater than the price the player has set on those items. The outcome will be set to -7 if this error is detected.
* The Accumulation Price for items being added to the cargo bay of a non-allied ship is less than or equal to the price the player has set for those items. The outcome will be set to -8 if this error is detected.

5. If any of these errors are detected, the EE will update the event’s outcome with the indicated value and flag the corresponding action in the action table as aborted. 

6. Removing Old Data. Otherwise, the event’s outcome will be set to 1 and any events (processed or otherwise) with the same event type, drone, resource, installed, and locked values that are older than the game’s data lifespan will be deleted.  Any observation table entries that are associated with a deleted event will also be deleted.  This helps ensure that the database size does not grow beyond limits.

7. Then, the EE creates a new observations table entry for the acting and affected drones and sets the observation time to that of the event plus the distance in light minutes between the acting and affected drones (observation time = current time + distance between drones).  For drones that are local to the event (meaning they are orbiting the same static object), the observation time is identical to the event time.

8. If the event is reportable (i.e. the reportable field is true), then the EE creates an observations table entry for the Central Database (Drone ID = 0) and sets the observation time to the event time plus the distance of the affected drone from the Earth in light minutes (observation time = current time + distance to Earth).  This is because the event is being reported to the Earth from the spacecraft.

9. If the event is observable and the event was successfully processed  (i.e. the observable field is true and status = 1), the EE also creates observation table entries for each local drone and sets the observation time to the event time (observation time = current time).

## Table: observations
Since evidence of each in-game event travels between distant points at the speed of light, it may be hours before a drone on the other side of the solar system is aware that an event has occurred. The Observations Table tracks what each drone knows and when it learns it. The table directly links drones to the events they observe or experience using the following fields:
* id [INT(10)] - This is the ID of the current observation.
* drone [INT(5)] - This is the ID of the drone that observed the change.
* event [INT(10)] - This is the ID of the observed event.
* time [DATETIME] - This is the time at which the drone observed the state change.