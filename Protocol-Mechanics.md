Every physical action in Ex Machinis results from a drone executing a specific protocol. Protocols are procedures that a drone can perform provided they have the required resources, modules, and cargo space.  Most protocols consume and produce a certain amount of resources with the help of installed modules.  Protocols generally take a finite time to complete.  If any of the modules or reagents are missing or currently in use by another protocol, the protocol will not be begin. 

# Executing a Protocol
Each protocol has a unique ID and is invoked from FORTH by placing the process multiplier and protocol ID on the top of the stack and calling the execute function.  Many protocols also have additional parameters, which must be set using values on the stack.

# Process Multiplier
The process multiplier is an integer, which indicates the number of consecutive times a particular protocol will be applied before stopping.  The multiplier will be applied to each of the resources that are consumed and produced by the protocol as well as the corresponding time intervals.  The only thing it will not affect are the number of modules that are required to perform the action.

# Protocol ID
Each protocol has a unique numeric ID, which is used to invoke the specific action via the execute function.  This number is identical to the Protocol ID in the protocols table, described below. The protocols table and other action tables are used by the execute routine to determine the costs and outcomes of each protocol.

# Protocol Parameters
Protocols often require parameters to further define their operations. These parameters are pulled from the stack when the protocol is executed. The parameters are placed in a C++ array according to the order in which they were pulled from the stack. Sometimes the values in this array are modified by the Game Engine prior to use.  Other times they are not.  However, in most cases the array values are used in place of variable markers found in the action tables, which are described below.

# Returned Value
Every time the execute command is called, it returns a value to the stack, which indicates whether or not it succeeded in performing the action.  If the action was successfully initiated, it will place the Action ID (see below) on the stack.  If the drone was unable to initiate the action, it will return a negative value that indicates the source of the error.  The error codes are as follows: 

* -1: Unknown protocol
* -2: Insufficient parameters
* -3: Target drone out of range
* -4: Insufficient resources
* -5: Insufficient cargo capacity
* -6: Insufficient credits
* -7: Invalid destination
* -8: Can’t install resource

# Aborted Actions
Actions can be aborted by the Game Engine, the player, or another ingame event.  In most cases protocols are aborted by the drone before they ever begin because of insufficient resources or cargo space to hold incoming resources.  When aborted, any events that are associated with the action and occuring in the future will be deleted from the tEvents table, which is described below.

# Action Tables
Ex Machinis uses multiple database tables to describe the various protocols that are available to drones, track their outcomes, and regulate how knowledge of these activities propagates outward from their source at the speed of light.  These tables can be divided into static tables, which do not change as the result of gameplay, and dynamic tables, which do change as the game progresses.

Whenever a field in one of the static tables contains a value less than zero, it’s absolute value will be interpreted as a pointer (p) to the C++ variable variable array var(p), which contains values that were pulled from the stack and/or modified by the Game Engine.  Whenever a value in one of the static table fields is greater than or equal to zero, it will be interpreted as a constant value for that particular field.  There is only one exception to this rule. If the Drone ID field in any of the static tables is zero, it will be replaced with the ID of the drone performing that action.

## Static Action Tables
The static action tables are used to describe full range of possible drone actions and their outcomes.  Static tables do not change during gameplay. 

### Table: protocols
This table lists all of the executable protocols that are available in the game.  It’s a static table, which doesn’t change in the course of gameplay.  However it defines the actions that are available to drones and, when taken in conjunctions with the other static tables, proscribes how these actions affect the drone and their surroundings.  The protocols table contains the following fields:
* id [INT(5)] - Table index. Max 65,534 (FFFF).
* name [VARCHAR(45)] - The name of the protocol.
* parameters [INT(1)] - This is the number of parameters that should be pulled from the stack when running the protocol.
* bulk_modifier [INT(2)] - This is the percent time compression that occurs with bulk processes.  A value of 100 or more indicates that there is no advantage in performing bulk actions and they are not permitted.
* description [VARCHAR(256)] - A brief description of the protocol.
* observable [BOOLEAN] - Indicates that the protocol creates an observable event.
* reportable [BOOLEAN] - Indicates that the protocol creates an event that will be recorded in the Central Database and discoverable by other drones.

### Table: event_types
This is a static table, which describes the different types of events that can arise from a protocol.
* id [INT(2)] - Table index.
* name [VARCHAR(45)] - A name for the event type.

### Table: resource_effects
This is a static table, which is used to indicate how specific protocols affect the depletion or accumulation of resources in a drone’s hold and credits in a player’s bank account.
* id [INT(5)] - Table index. Max 65,534 (FFFF).
* protocol [INT(5)] - The protocol that affects this resource.
* event_type [INT(2)] - This is the Event Type ID of the particular event.
* local [BOOL] - If true, the affected drone must be in the same location.
* drone [INT(5)] - The drone that is affected by the protocol.
* resource [INT(5)] - The resource that is used, consumed, or produced by the protocol.
* installed [BOOL] - Is true if this activity applies to installed resources.
* locked [BOOL] - This field is true if the change applies to locked resources.
* deplete [BOOL] - If true, this indicates that the resource is being depleted. Otherwise the resource is being accumulated.
* quantity [INT(5)] - The number of resources depleted or accumulated during the event.
* time [INT(5)] - How much time in minutes elapses after the start of the protocol before the item is affected.

### Table: market_effects
This static table is used to set upper and lower limits on the quantity and price of a particular resource on the market.  The limit is used to constrain the amount of the resource that are sold or purchased by a ship.  In Ex Machinis, drones will be permitted to purchase from or sell to other drones provided the prices and quantities of the resources fall within the market limits set by the other drones.
* id [INT(5)] - Table index. Max 65,534 (FFFF).
* protocol [INT(5)] - This is the protocol that affects the market order.
* event_type [INT(2)] - This is the EventType ID of the particular event.
* resource [INT(5)] - This is the resource whose limits are being set.
* upper_limit [BOOL]  - If true, this effect places an upper limit on the quantity and price of the resource.  If false, it establishes a lower limit for the quantity and price.
* quantity [INT(5)] - This is the upper or lower limit of the resource in the ship’s cargo hold.
* price [INT(5)] - This is the upper or lower limit that is being offered (upper) or asked (lower) for the specified resource.
* time [INT(5)] - How much time in minutes elapses before the item is affected.

### Table: location_effects
The static tLocationEffects table describes protocol-induced changes in the drone’s location.  It’s generally associated with propulsion protocols, which begin by setting the drone’s location to zero, indicating it is transit between two points, and end by setting the location to the target destination after the transit has been completed.
* id [INT(5)] - Table index. Max 65,534 (FFFF).
* protocol [INT(5)]  - This is the protocol that affects the location.
* event_type [INT(2)] - This is the EventType ID of the particular event.
* location [INT(5)] - This is the ID of static object where the drone is currently located.  A zero indicates that the drone is in transit between locations.
* time [INT(5)] - How much time in minutes elapses before the item is affected.

## Dynamic Action Tables

### Table: actions
Every time a protocol is executed, an action entry is created to track the outcome.  The dynamic actions table contains basic information about the action which, is helpful in tracking its costs and outcome.
* id [INT(10)] - Table index
* drone [INT(5)] - This is the drone that initiated the action.
* protocol [INT(5)] - This is the protocol that was performed.
* multiplier [INT(5)] - This is the number of times that the process is run concurrently.
* aborted [BOOLEAN] - This is a boolean value which indicates that a particular action has been aborted.

### Table: events
The dynamic events table is used to track what has and will happen in the game.  Most events represent either the beginning or end of a particular action and have specific effects on the drone and their environments.  In general, each resource_effects, market_effects, and location_effects entry will be converted to an event when the corresponding protocol is executed by the drone. The fields in the events table can be grouped according to whether they describe the event, the affected object, or the effect.

The fields which describe the event itself are:
* id [INT(10)] - This is the ID of the current event.
* event_type [INT(2)] - This is the type of event (see table).
* time (DATETIME) - This is the time at which the event occurs.
* action [INT(10)] - This is the action that caused the event. 
* logged [BOOLEAN] - This field is true if the Observation Engine has already logged the event as an observation.

The fields, which describe the affected drone or object, are as follows.  These are the fields that are generally used to group event queries.
* drone [INT(5)] - This is the drone that was affected by the event.
* resource [INT(5)] - This is the resource that was affected by the event.
* installed [BOOLEAN] - This is true if the outcome applies to installed resources.
* locked [BOOLEAN]  - This is true if the outcome applies to locked resources.

The following fields describe the outcome of the event.  They are used to set new resource quantities, market prices, or drone locations.
* new_quantity [INT(5)] - Depending on the event type, this is either the new quantity of a resource or the max or min quantity of market transaction. Note, that while the resource_effects table describes a change in quantity, the tEvents table provides the absolute quantity at the time of the event.
* new_credits [INT(10)] - Depending on the event type, this either the current value of the player’s bank account or the max or min price of a transaction set by a market effects event.
* new_location [INT(5)] - This is the new Orbit ID of a drone as set by an orbit effect.
* new_transmission [INT(10)] - This is the ID of the transmission text addressed by the event.

### Table: transmissions
The dynamic transmissions table is an adjunct to the events table that is used to store the data contained in drone communications with the drone. 
1. id [INT(10)] - Table index
1. content [VARCHAR(256)] - The text being transmitted

# The Execute Function
The execute function applies a general algorithm, which uses the action tables, in conjunction with stack-supplied values to implement a broad range of in-game actions. It does so by implementing the following procedure whenever it is called: 
* When the execute function is called, it pulls the first number from the stack and use that to look up the corresponding Protocol ID in the Protocols Table.  The function aborts the protocol and returns an error if the protocol is not available.
* The execute function pulls the second value off the stack for use as a process multiplier. This determines how many times the process is performed in a row without stopping.  Many protocols have bulk modifiers, which reduce the amount of time it takes to perform repeating actions. 
* Create a new tActions table entry for the executed protocol.  Set the Aborted field to false unless the action is aborted as the result of an error at some point during the following procedure.
* Next, use the tProtocol table’s Parameter field to determine how many additional values need to be pulled from the stack and stored in a parameter array for future reference. Abort the protocol and return and error if there are not enough values on the stack.
* Use the ProtocolID to determine whether a particular activity needs any special treatment.  For example, you may need to call a custom C++ routine to determine the travel time between two locations and correct the time parameter accordingly.  These routines will generally make situation-specific changes to some of the values stored in the parameter array.  They will be hard coded into the C++ execute routine.
* When performing a multiplexed action, multiply all consumed and produced resources by the process multiplier.  Similarly multiply the time offsets for each of the events by the process multiplier and then by the bulk modifier to account for bulk process efficiencies.
* Sequentially search for the Protocol ID in each of the effects tables. Apply variable parameters were indicated (fields with negative numbers), and check for error generating conditions. If the protocol detects an error, the drone will abort the script and return the appropriate error code.  If no errors are encountered, the routine will generate a corresponding tEvent table entry and continue to search for more protocol-related effects.  Here are the conditions that will generate an error:
** The resource, drone, or static object does not exist in the game.
** The local field is set to true but the affected drone is not local.
** The affected ship contains insufficient resources of the indicated state to accommodate a depletion event.
** There affected ship contains insufficient cargo space to accommodate the accumulation event.
** The depletion event will violate the affected drone’s self imposed lower limit for the resource. This only applies to cases in which the acting and affected ships are different.
** The accumulation event will violate the affected drone’s self imposed upper limit for the resource. This only applies to cases in which the acting and affected ships are different.
** The Depletion Price for items being removed from the cargo bay of a non-allied ship is equal to or greater than the price the player has set on those items.
** The Accumulation Price for items being added to the cargo bay of a non-allied ship is less than or equal to the the price the player has set for those items.
* If an error has been detected in any of the above protocol-related parameters, the execute routine will end and return the appropriate error code.  It will also set the aborted field for the corresponding action to true and deletes all Events Table entries associated with that action.  
* If no errors are detected the registered events will remain in place and the execute routine will end by placing the Action ID of the corresponding action on the stack. 