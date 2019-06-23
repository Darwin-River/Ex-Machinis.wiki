# The all objects are defined by their orbits
Every natural and manmade object in the game will be in orbit around the sun, a planet, or a moon.  Static objects are bodies that are locked in a fixed orbit, which does not change during the game.  Drones are dynamic objects, which can move from one orbit to the next. The Physics Engine routinely updates the cartesian coordinates of static and dynamic objects based on their orbital parameters.

# Information travels at the speed of light
A drone will not know what is happening at a distance until the light or radio transmission actually reaches it.  This can take minutes to hours depending on the drone’s distance from the observed event. Ex Machinis will handle this phenomena via the tEvents and tObservations tables in the Central Database. 

The Observation Engine is responsible for coordinating the discovery of events by distant drones.
Every time something occurs in the game it will be recorded in the tEvents table along with the location and time of the event.  

The following are examples of recorded events:
* Drone departs or arrives in an orbit.
* Drone starts or stops mining an asteroid.
* The owner emails FORTH commands to a drone.
* The drone emails program output to the owner.

Drones will only be aware of those events that directly affect them, events that are directly observable, or events related to other drones that they are specifically monitoring on their scanners.  The links between drones and observable events will be held in the tObservations table and managed by the Observation Engine.

# All ingame events result from actions taken by drones
Drones use onboard resources to perform actions that result in recorded events.  Each action that is performed by a drone will generally:
* Require a particular piece of onboard equipment (an installed resource) to perform;
* Consume a certain quantity of resources at the start of the action (ie. burn fuel, consume minerals, use up ammunition);
* Take a defined amount of time to perform;
* Change a drone’s location and/or inventory when complete.

The Game Engine will respond to specific FORTH commands by recording events associated with the beginning and end of an action in the Events and Observation Tables, respectively.  These events will dictate changes in a drone’s status that occur at the start and stop of the activity.

Examples of some FORTH initiated activities activities that can be performed by drone include:
* Moving to another orbit
* Transferring cargo from one drone to another
* Mining and enriching ores
* Using refined metals to produce components for new drone

# Players use FORTH to control their drones
FORTH is a compact, efficient, and very powerful programming language that uses stacks and operator-defined words to organize complex programs.  Each user manages her fleet of drones by defining and applying FORTH words (functions) in drone-specific programs. These words reside in dictionaries belonging to each drone.

Generally, a user will test out new routines on a single drone before uploading them to other drones in his fleet.
Programs are usually tested on drone operating nearby to reduce the delay associated with messages traveling long distances through space.

# Players advance by developing more complex codes
A new player starts by sending simple real-time commands to drone that are operating in his vicinity.  However, as the player expands his operation in search of resources and opportunities, the commands necessarily become more complex.  This complexity results from the challenges associated with:
* The demands of simultaneously operating multiple drones.
* Communication delays associated with drone operating light minutes away from the player.
* The need to have drones carry-on activities when the player is not online.

FORTH is well suited for this sort of progressive engagement because the player develops and manages an increasingly complex dictionary of words that she can can use to command her drones. These commands can be very simple at first, requiring constant user intervention to pilot the drone. However, the drone’s vocabulary can quickly expand to include more complex commands as the player becomes a sophisticated operator. In theory, there are no limits to the amount of autonomy and complex decision making the player can off-load onto her drone.

# The Game Engine cycles through player-run virtual machines
Since there will be a rather large number of drones running FORTH programs at any given time, the Game Engine (GE) will need to continuously and efficiently cycle through each of the virtual machines. The GE will do this by systematically inspecting each drone and considering whether it has an active program that needs to be attended to.  This will be apparent by Central Database fields, which indicate the last time the GE attended to a drone and the current state of the drone:
* Inactive: The drone is not currently running a FORTH routine.
* Active: The drone is in the middle of running and active FORTH routine.  When the GE encounters a drone in this state it will automatically upload the VM from the CD and continue processing the routine where it had left off.
* Passive: The drone is actively running a FORTH routine but has paused its operations (via the CatchEvent command) to await an event.  When the GE encounters a drone in this state it will only upload and process the VM if the drone just experienced an event as indicated by the Discovery Table.

The drone’s VM  and Input fields should contain all the data the GE needs to pickup and continue processing a drone’s code from where it last left off.  All the stack items and variables will already be encoded in the VM.  Furthermore, there will be a pointer in the VM indicating the last command that was processed by the drone.

The GE will process a set number of instructions before updating the VM in the Game Database and moving on to the next drone that requires attention.  The number of processed commands will be empirically set to optimize the overall performance of the GE.

If the GE encounters a command that requires it to perform an ingame activity (change orbits, mine ores, transfer cargos, etc…) it will compute times and resource requirements and log the necessary start and stop events.

# Equipment
The following types of modules can be added to drone hulls and used to perform various activities.  Each of class of module consists of variants which perform differently.
* Power plants generate the energy used by the ship’s modules. 
* Fuel tanks contain the reactants that are consumed by power plants.
* Propellent tanks store the gases that are energized and expelled by the engines to accelerate the drone.
* Engines energize and release the propellant to accelerate the ship.
* Fuel scoops skim the atmospheres of planets to fill the fuel and propellant tanks.
* Transfer bots shuttle cargo between adjacent drones.
* Mining bots are used to extract ores from asteroids and comets.
* Refineries process ores in to minerals.
* Forges turn raw materials into functional parts by following blueprint instructions.
* Construction bots are required to install modules in drone hulls.