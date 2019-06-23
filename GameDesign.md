# Chapter 1. System Overview
This document lays out the plans for developing Ex Machinis, an online space simulation, which promotes the acquisition of programming skills. 
## Plot
Ex Machinis takes place in a parallel universe where technology has advanced to the point where humans are using drones to mine and exploit the riches of the solar system. In an effort to spur extraterrestrial industries, governments are awarding citizens (new players) one-time grants of money and drones to take part in this economic expansion.

Given the high cost and risk of manned spaceflight, economic expansion into the solar system has come to be dominated by fleets of remotely controlled drones. Drones can accelerate and decelerate much faster than manned spacecraft allowing them to move quickly between distant points in space. Furthermore, drones require far less infrastructure than manned missions and fleets of drones can be effectively managed by a single programmer.

Much of the physical labor of drones is accomplished by smaller self-propelled bots which specialize in localized tasks like mining, construction, and repair. Drones are typically outfitted with pods, which launch and control bots that are equipped to perform specific tasks. Fleets of drones drive the modern economy by mining, refining, and manufacturing goods and technologies which benefit a largely Earth-based human population.

Although faster than light communications exist, they are much too expensive and cumbersome to be broadly deployed.  Therefore they are generally only used to span the gaps between the earth and deep space trading hubs.

## Key Concepts
Ex Machinis is an augmented reality space simulation in which players program and control interstellar drones in real time. Consequently, the simulation is able to adhere to several key principles:
* Continuous gameplay. The player’s drones always remain in play and continue to follow their programs even while the owner is offline.
* Realistic time scales.  Although advanced technologies are able to compress the time it takes for drones to travel long distances and complete industrial activities, it is still expected that many activities will span the course of hours and days.
* Communications limited to the speed of light. Communications with distant drones is not instantaneous.

## Functional Components
Ex Machinis has several functional components which operate independently to support gameplay.
  
### Mail Handler
The Mail Handler application runs continuously in the database to process incoming and outgoing emails.
Incoming emails will be entered as new events in the Central Database and directed to the appropriate drones.
Outgoing emails, generally originating from in-game drones, will be pulled from the events log at the appropriate time and forwarded to the owner of the drones.

### Game Engine
The Game Engine is a server based application that runs constantly in the background to retrieve, process, and update game data in the Central Database.  GE activities include:
Processing the compiled FORTH routines that are running in each of the drones.
Resolving the in-game actions taken by each of the drones in response to their programs.
Routinely updating the orbits of celestial data with information with data from a public registry.

### Physics Engine
The Physics Engine is a small C++ application, which runs continuously in the background to compute and record the cartesian coordinates of orbiting bodies. 

### Observation Engine
The Observation Engine is a small C++ application, which runs continuously in the background to identify breaking events and determine which drones will become aware of these events.

### Central Database
The Central Database is a server-side database that holds all game-related data.
The database facilitates communications between the Mail Handler, Game Engine, and other applications that are running on the server.  It is also a rich source of data for players and their drones.

# Chapter 2. General Mechanics

This chapter summarized the key aspects of Ex Machinis game mechanics.  The technical details will be addressed in subsequent chapters. However, this chapter is meant to provide a high level overview of the key design features.

## The all objects are defined by their orbits
Every natural and manmade object in the game will be in orbit around the sun, a planet, or a moon.  Static objects are bodies that are locked in a fixed orbit, which does not change during the game.  Drones are dynamic objects, which can move from one orbit to the next. The Physics Engine routinely updates the cartesian coordinates of static and dynamic objects based on their orbital parameters.

## Information travels at the speed of light
A drone will not know what is happening at a distance until the light or radio transmission actually reaches it.  This can take minutes to hours depending on the drone’s distance from the observed event. Ex Machinis will handle this phenomena via the tEvents and tObservations tables in the Central Database. 

The Observation Engine is responsible for coordinating the discovery of events by distant drones.
Every time something occurs in the game it will be recorded in the tEvents table along with the location and time of the event.  

The following are examples of recorded events:
* Drone departs or arrives in an orbit.
* Drone starts or stops mining an asteroid.
* The owner emails FORTH commands to a drone.
* The drone emails program output to the owner.

Drones will only be aware of those events that directly affect them, events that are directly observable, or events related to other drones that they are specifically monitoring on their scanners.  The links between drones and observable events will be held in the tObservations table and managed by the Observation Engine.

## All ingame events result from actions taken by drones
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

## Players use FORTH to control their drones
FORTH is a compact, efficient, and very powerful programming language that uses stacks and operator-defined words to organize complex programs.  Each user manages her fleet of drones by defining and applying FORTH words (functions) in drone-specific programs. These words reside in dictionaries belonging to each drone.

Generally, a user will test out new routines on a single drone before uploading them to other drones in his fleet.
Programs are usually tested on drone operating nearby to reduce the delay associated with messages traveling long distances through space.

## Players advance by developing more complex codes
A new player starts by sending simple real-time commands to drone that are operating in his vicinity.  However, as the player expands his operation in search of resources and opportunities, the commands necessarily become more complex.  This complexity results from the challenges associated with:
* The demands of simultaneously operating multiple drones.
* Communication delays associated with drone operating light minutes away from the player.
* The need to have drones carry-on activities when the player is not online.

FORTH is well suited for this sort of progressive engagement because the player develops and manages an increasingly complex dictionary of words that she can can use to command her drones. These commands can be very simple at first, requiring constant user intervention to pilot the drone. However, the drone’s vocabulary can quickly expand to include more complex commands as the player becomes a sophisticated operator. In theory, there are no limits to the amount of autonomy and complex decision making the player can off-load onto her drone.

## The Game Engine cycles through player-run virtual machines
Since there will be a rather large number of drones running FORTH programs at any given time, the Game Engine (GE) will need to continuously and efficiently cycle through each of the virtual machines. The GE will do this by systematically inspecting each drone and considering whether it has an active program that needs to be attended to.  This will be apparent by Central Database fields, which indicate the last time the GE attended to a drone and the current state of the drone:
* Inactive: The drone is not currently running a FORTH routine.
* Active: The drone is in the middle of running and active FORTH routine.  When the GE encounters a drone in this state it will automatically upload the VM from the CD and continue processing the routine where it had left off.
* Passive: The drone is actively running a FORTH routine but has paused its operations (via the CatchEvent command) to await an event.  When the GE encounters a drone in this state it will only upload and process the VM if the drone just experienced an event as indicated by the Discovery Table.

The drone’s VM  and Input fields should contain all the data the GE needs to pickup and continue processing a drone’s code from where it last left off.  All the stack items and variables will already be encoded in the VM.  Furthermore, there will be a pointer in the VM indicating the last command that was processed by the drone
.
The GE will process a set number of instructions before updating the VM in the Game Database and moving on to the next drone that requires attention.  The number of processed commands will be empirically set to optimize the overall performance of the GE.

If the GE encounters a command that requires it to perform an ingame activity (change orbits, mine ores, transfer cargos, etc…) it will compute times and resource requirements and log the necessary start and stop events.

## Equipment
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

# Chapter 3. Players and Resources
This chapter covers the datasets used to describe Ex Machinis users, their drones, and ingame resources.

## User and Player Tables
The following tables are used to record basic data about the players, their drones, and the onboard resources.

### Table: users
The Users Table will hold information specific to each player account.
* id [INT(5)] -  This is the table index. Max 65,534 (FFFF).
* email [VARCHAR(255)] - The email that the player uses to communicate with her drones.
* name [VARCHAR(45)] - This is the in-game name that is used by the player.
* password [VARCHAR(255)] - This is the player’s password.
* created_at [TIMESTAMP] - The date that the use first created their account.
* updated_at [TIMESTAMP] - The date that the record was last updated.
* credits [INT(10)] - This is the number of credits that the player has in her bank account.

### Table: agents
This table stores basic information on the ingame drones.  Most information about drone such as their current orbit and the contents of their cargo hold are recorded in the tEvents table, which is described later on.
* id [INT(5)] - Table index. Max 65,534 (FFFF).
* name [VARCHAR(45)] - The name of the user who owns the drone.
* vm [MEDIUMBLOB] - An image of the drone’s virtual machine.
* input [LONGTEXT] - The contents of the last email received from the user.
* output [LONGTEXT] - The contents of the email going back to the user.
* subject [VARCHAR(2048)] - The subject of the email exchange.
* object_id [INT(5)] - The static object where the drone is located.
* hull_type [INT(2)] - The type of hull used by the drone.

### Table: hulls
Drones are defined by their hulls and the materials and equipment contained within them. Both cargo, in the form of consumable resources, and functional modules affect what the drone can do.  The different varieties of hulls and their hold capacities are described in the tHull table and specifically linked to each drone in the agents table.
* id [INT(2)] - Table index  Max 99.
* name [VARCHAR(45)] - The name of the hull design
* description [LONGTEXT] - A brief description of the hull design
* cargo_capacity [INT(10)] - The total cargo capacity of the hull to include equipment and supplies.
* a_slots [INT(2)] - The number of A slots.
* b_slots [INT(2)] - The number of B slots.
* c_slots [INT(2)] - The number of C slots.
* d_slots [INT(2)] - The number of D slots.
* e_slots [INT(2)] - The number of E slots.

### Table: hull_bonuses
Hull bonuses apply to specific modules, further enhancing the the effects of the modules on the specific resources.
* id [INT(5)] - This is the table index. Max 65,534 (FFFF).
* hull_type [INT(2)] - This is the ID of the hull which confers the bonus.
* affected_resource [INT(5)] - This is the ID of the installed module that is affected by the hull bonus.
* multiplier [INT(2)] - This is the percent fraction of the time it takes to complete any protocols involving the referenced ResourceID.

### Table: resources
This is a static table of all the resources that are available in the game.
* id [INT(5)] - Table index. Max 65,534 (FFFF).
* name [VARCHAR(45)] - The name of the resource.
* description [LONGTEXT] - A brief description of the resource.
* mass [INT(10)] - The mass of a single resource unit.
* capacity [INT(10)] - The number of subunits a module can support.
* slot_size [INT(1)] - This indicates the required slot size for the installed.  When this field is set to zero, the resource is not a module and cannot be installed in the ship.

# Chapter 4. Static Objects
All static objects in Ex Machinis follow elliptical orbits around the sun or another object.  Static objects specifically refer to planets, moons, asteroids, comets, space stations, and beacons, which never change their orbits. The data for these objects and their orbits are stored in the Objects Table. Drones are not considered static objects because they’re capable of changing orbits. In order to simplify gameplay, drones do not follow their own orbits.  Rather, they shadow the orbits of smaller objects like asteroids, comets, space stations, and beacons.  There is no limit to the number of drones that can shadow another object.

This chapter details the coordinate systems, parameters, and computations required to track and locate static objects, and their adjacent drones in space.  These calculations are necessary to compute the distances between objects at any time.
The Physics Engine The Physics Engine is a C++ application, which runs independently on the server to maintain updated cartesian coordinates on each active orbit. It does so by simply cycling through each spacecraft and static object orbit in the database and calculating its current position in space.  Since most orbits will only require minor positional corrections during the course of the day, the Physics Engine is set to run through the tOrbits table only two to four times a day.  The following sections describe the process by which an object’s cartesian coordinates are computed from it’s orbital parameters.

## Units of Measure
All values will be computed and stored in the database terms of meters, kilograms, and degrees.  However, when distances are reported to players they will generally be given in terms of light seconds where one light second equals 2.998E+8 meters.

## Elliptic Coordinate Systems

### Polar Representation
All orbits in Ex Machinis are described using the same polar ecliptic coordinate system that is commonly applied to celestial orbits (Figure 1).  The latitude of the coordinate system is oriented on the orbital plane of the Earth with north elliptic pole being oriented in the direction of the Earth’s northern hemisphere.  The zero point for the longitude points through the sun when the Earth is at it’s vernal equinox for the northern hemisphere.  The origin (center) of the polar coordinate system changes so that it is always positioned at the central body around which the object is orbiting. 


Figure 1.  Depicts the orientation of the Ecliptic Coordinate System with respect to the Earth’s orbital plane.


### Cartesian Representation
Although the orbits are typically expressed in the polar representation of the elliptic coordinate system,  they frequently need to be converted to a cartesian representation to compute distances between objects.  In the cartesian coordinate system, the xy plane corresponds with the Earth’s orbital plane and the positive z axis points towards the north ecliptic pole.  The positive x axis points towards the sun from the Earth when the Earth is at it’s vernal equinox.
Orbital Tables

## Table: objects
This table stores the parameters of all of all static objects.  These are called static objects because, unlike spacecraft, they never change their orbits.  Figure 1 depicts these parameters with respect to a defined orbit.
* object_id [INT(11)] - This is a unique identifier for the orbiting object.
* object_name [VARCHAR(45)] - The searchable name of the object.
* object_type [VARCHAR(16)] - This classifies the object as a star, planet, moon, asteroid, etc...
* gravitational_parameter [DOUBLE] (μ) - The gravitational parameter of the central body expressed in m3/s2.
* central_body_object_id [INT(11)] -  This is the ID of the object that is being orbited.
* mean_angular_motion [DECIMAL(13,9)]  (n) - This is the average angular motion expressed in degrees per day.  It can be derived from the gravitational parameter as described below.
* epoch [DATETIME] (t0) - The time at which the orbital parameters were defined.  This is typically J2000.
* eccentricity [DECIMAL(10,9)] (e) - Orbital eccentricity between 0 and 1.
* semimajor_axis [DOUBLE] (a) - Half of the major axis of the orbital ellipse expressed in meters.
* inclination [DECIMAL(12,9)]  (i) - Defines the angle in degrees between the orbital plane and the reference plane.
* ascending_node_longitude [DECIMAL(12,9)]  (Ω) - defines the angle in degrees between the reference direction and the upward crossing of the orbit on the reference plane (the ascending node).
* periapsis_argument [DECIMAL(12,9)]  (ω) - defines the angle in degrees between the ascending node and the periapsis.
* mean_anomaly [DECIMAL(12,9)]  (M0) - defines the position of the orbiting body along the trajectory at the epoch, measured in degrees from periapsis.
* computed_on [DATETIME] - This is the time at which the object’s cartesian coordinates were last computed by the Physics Engine.
* x_coord (DOUBLE) - This is the most recent x coordinate of the object in kilometers.
* y_coord (DOUBLE) - This is the most recent y coordinate of the object in kilometers.
* z_coord (DOUBLE) - This is the most recent z coordinate of the object in kilometers.
* The Inclination, Longitude of the Ascending Node, and Argument of Periapsis help orient the orbital plane in space (Figure 2) whereas the other parameters are used to locate the orbital body on the plane.


Figure 2. A diagram of the various parameters that go into describing an orbital plane.  The plane of reference parallels the Earth’s orbital plane with the reference direction paralleling the vector which points from the Earth to the sun during the vernal equinox.



## The Orbits of Planets and Moons
We’ve created a table of orbital parameters for the planets, moons, and in-game satellites that will be used to initially populate the Objects table of the Central DB.  However, a much larger database of orbital data is available here.  We will eventually need to determine a way for importing this data into the Central DB.

## The Orbital Parameters
The following variables and conversion factors are required to define an elliptical orbit in the database and permit the computation of an object’s position along that orbit at any point in time.

### Gravitational Parameter (μ)
In orbital mechanics, the gravitational parameter can be described as
=GM
Where G is the gravitational constant (6.674×10−11 N·kg–2·m2) and M is the mass of the central body.  This equation assumes that the mass of the central body is much larger than that of the orbiting body. There is a useful table of precisely measured gravitational parameters for the major stellar objects on Wikipedia. The gravitational parameter for all major bodies will be stored in the object data tables with the units of m3/s2.

### Semimajor Axis (a)
The semimajor axis (a) is half the distance between the furthest points on the ellipse. This value is expressed in meters.

### Semiminor Axis (b)
The semiminor axis is half the distance of the minor axis, which runs through the center of the ellipse, perpendicular to the major axis. This value is expressed in meters.

### Eccentricity (e)
The eccentricity (e) is a measure of the elongation of an ellipse and can be related to semimajor (a) and semiminor (b) axis as follows:
e=1-ba2

### Mean Angular Motion (n)
The mean angular motion (n) provides the average velocity of the object as it transits the orbit.  It is expressed in radians per second and can be computed from the semimajor axis (a) as expressed in meters and the gravitation parameter () for the body which the object is orbiting.  In the case of the planets, this will be the gravitational parameter of the sun (1.327E20).  
n=a3

Once, computed, the mean angular motion needs to be converted to degrees/day first by multiplying by 57.2958 degrees/radian and then by dividing by 86,400 seconds/day.  This value can be stored in the DB for the orbital object so that it doesn’t need to be computed again.  In the case of moons, the mean angular motion is already provided in the data set.

### The orbital period (T)
The orbital period (T) is the time required for the object to complete a single orbit.
T=2n

## Key Orbital Functions
These are the main functions that need to be created and used to compute the x, y, and z coordinates for any object at time t.  

### Mean Anomaly (M(t))
The mean anomaly with respect to time (M(t)) is the angular distance at time t that an object would have from the periapsis if it moved in a circular orbit at a constant speed as described by the mean angular motion (n).
M=M0+n(t-t0)

Here, t0 is the Epoch for the orbit.  The difference in times (t - t0) should be expressed in days.
The mean anomaly can be used to compute the true anomaly of the orbiting body at a specific point in time (Figure 3).


Figure 3. This diagram depicts the relationship between the mean and true anomalies.


### Eccentric Anomaly (E)
The eccentric anomaly (E) defines the angular position of an object that is moving in an elliptical orbit.  It is related to the mean anomaly (M) as follows:
M=E-esin E

Unfortunately, the eccentric anomaly can only be computed via an iterative algorithm known as the Newton-Raphson iteration.
Ei+1=Ei-Ei-M+esin Ei1-ecos Ei

Here Ei+1 is the result of the current iteration and Ei is the result of the previous iteration.  The process should start by setting the first guess E0 to M.  The iteration is complete when the second term is sufficiently small.

### True Anomaly (ν)
The true anomaly (ν) represents the orbital objects actual angular position and can be computed from the orbit’s eccentric anomaly (E) and eccentricity (e) using the following equation:
=2arg1-ecos E2, 1+esin E2

Where arg(x,y) is the polar argument for the vector (x,y).  This function is available in many programming languages as atan2(y,x).

## Solving Kepler’s Equation with JavaScript
I found an online resource that provides a JavaScript routine for deriving the eccentric (E) and true (v) anomalies using an orbit’s eccentricity (e) and mean anomaly (M): 
http://www.jgiesen.de/kepler/kepler.html

### Radius at the True Anomaly (r)
The distance (r) of the orbital object from the central body at the true anomaly (ν) can be computed using the following equation:
r=a1-e21+ecos 

Here, both the semi-major axis (a) and the resulting radius (r) should be expressed in km.  Also, e is the orbital eccentricity.

## Converting the orbital position to cartesian coordinates
Using the above variables, you can derive the cartesian coordinates of the orbital object.  Each of the coordinates will be expressed in terms of km.

x = r (cos Ω cos (ω + ν) - sin Ω sin (ω + ν) cos i)

y = r (sin Ω cos (ω + ν) + cos Ω sin (ω + ν) cos i)

z = r (sin i sin (ω + ν))

This provides the cartesian position of the orbital object with respect to the central body.  However, the central body may could be a moon that is orbiting around a planet, which is in orbit around the sun.  Therefore, the position of the orbital object with respect to the sun is the sum of the cartesian vectors for the planet, moon, and spacecraft.

# Chapter 5. Protocols
Every physical action in Ex Machinis results from a drone executing a specific protocol. Protocols are procedures that a drone can perform provided they have the required resources, modules, and cargo space.  Most protocols consume and produce a certain amount of resources with the help of installed modules.  Protocols generally take a finite time to complete.  If any of the modules or reagents are missing or currently in use by another protocol, the protocol will not be begin. 

## Executing a Protocol
Each protocol has a unique ID and is invoked from FORTH by placing the process multiplier and protocol ID on the top of the stack and calling the execute function.  Many protocols also have additional parameters, which must be set using values on the stack.

## Process Multiplier
The process multiplier is an integer, which indicates the number of consecutive times a particular protocol will be applied before stopping.  The multiplier will be applied to each of the resources that are consumed and produced by the protocol as well as the corresponding time intervals.  The only thing it will not affect are the number of modules that are required to perform the action.

## Protocol ID
Each protocol has a unique numeric ID, which is used to invoke the specific action via the execute function.  This number is identical to the Protocol ID in the protocols table, described below. The protocols table and other action tables are used by the execute routine to determine the costs and outcomes of each protocol.

## Protocol Parameters
Protocols often require parameters to further define their operations. These parameters are pulled from the stack when the protocol is executed. The parameters are placed in a C++ array according to the order in which they were pulled from the stack. Sometimes the values in this array are modified by the Game Engine prior to use.  Other times they are not.  However, in most cases the array values are used in place of variable markers found in the action tables, which are described below.

## Returned Value
Every time the execute command is called, it returns a value to the stack, which indicates whether or not it succeeded in performing the action.  If the action was successfully initiated, it will place the Action ID (see below) on the stack.  If the drone was unable to initiate the action, it will return a negative value that indicates the source of the error.  The error codes are as follows: 

Table of protocol error codes
Code
Protocol Error
-1
Unknown protocol
-2
Insufficient parameters
-3
Target drone out of range
-4
Insufficient resources
-5
Insufficient cargo capacity
-6
Insufficient credits
-7
Invalid destination
-8
Can’t install resource

## Aborted Actions
Actions can be aborted by the Game Engine, the player, or another ingame event.  In most cases protocols are aborted by the drone before they ever begin because of insufficient resources or cargo space to hold incoming resources.  When aborted, any events that are associated with the action and occuring in the future will be deleted from the tEvents table, which is described below.

## Action Tables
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
* Dynamic Action Tables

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

## The Execute Function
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

# Chapter 6. The Observation Engine

## The Observation Engine
The Observation Engine is an independent C++ application that continuously monitors the Events Table for events that have just occurred but have not yet been logged in the Observations Table.  When it finds such an event, it determines which drones will observe the event and when they will see it.  These projections are recorded in the Observations Table.  
The Observation Engine takes the following steps when identifying and recording observations:
* The OE scans the Events Table for any events that occurred earlier than the current game time and have not yet been logged (i.e. the Logged field is false).
* The OE creates a new Observation Table entry for the acting and affected drones and sets the observation time to that of the event plus the distance in light minutes that the drone is away from the event.  For drones that are local to the event, the observation time is identical to the event time.
* If the event is observable (i.e. the Observable field is true), the OE creates Observation Tables for each local dones and sets the observation time to the event time.
* If the event is reportable (i.e. the Reportable Field is true), then the OE creates and Observations Table entry for the Central Database (Drone ID = 0) and sets the observation time to the event time plus the distance of the drone from the Earth in light minutes.

## Table: observations
Since evidence of each in-game event travels between distant points at the speed of light, it may be hours before a drone on the other side of the solar system is aware that an event has occurred. The Observations Table tracks what each drone knows and when it learns it. The table directly links drones to the events they observe or experience using the following fields:
* id [INT(10)] - This is the ID of the current observation.
* drone [INT(5)] - This is the ID of the drone that observed the change.
* event [INT(10)] - This is the ID of the observed event.
* time [DATETIME] - This is the time at which the drone observed the state change.

# Chapter 7. Database Searches
Each drone has access to an internal database, which contains information on events that directly affected the drone, were observed by the drone, or were reported to the Earth-bound central database and uploaded to the drone.  Therefore, a collection of words that can be used to query the onboard database will be a key part of the FORTH lexicon. 
Drones can access the ingame database via predefined queries to individual or linked tables. The queries will serve to organize the data for player consumption as well as limit the information that the players have access to. Each query will be assigned a unique number that drone can use to access it.

## Performing a Query  
Drones can evoke any one of the predefined ingame queries with the query command.  The query command pulls five values off the stack. These values are as follows:
* The unique ID assigned to the Ingame Query. 
* A pointer to a user-defined Selection Array, which provides the names and order of the query fields to provided by the query. 
* A pointer to a user-defined Filter Array, which contains a SQL WHERE statement.
* A pointer to a user-defined Results Array, which provides a location for the returned results. 
* A value to limit number of results to be returned from the query and placed in the Results Array.

## Ingame Queries
Three query tables are used to define the queries that are available to players through the FORTH interface.  These are static tables, which do not change as the result of gameplay.  However, the can be edited by the system administrator to change the type and scope of queries that are available to the players.

### Table: queries
This table provides a name and description for each of the possible queries. It also contains a field to accept the SQL script for the query, which need only be generated once using the the parameters listed in the other two query tables.
* Id [INT(5)] - This is the table index.  This is the value that the FORTH query routine uses to identify the query.  Max 65,534 (FFFF).
* name  [VARCHAR(45)] - This is the name of the query.
* description [VARCHAR(255)] - This is brief description of the query.
* script  [VARCHAR(255)] - This is the SQL query script.  It is initially blank, but filled in with a C++ generated SQL script after the program parses the data contained in the table_joins and query_fields tables.

### Table: table_joins
This table defines that joins, if any, that are used for each query.
* Id [INT(5)] - This is the table index.  Max 65,534 (FFFF).
* query [INT(5)]- This is the ID of the query where this join is applied.
* left_table_name [VARCHAR(45)] - This is the name of the left table in the join.
* left_table_field [VARCHAR(45)] - This is the field that is used to join the left table to the right.
* right_table_name [VARCHAR(45)] - This is the name of the right table in the join.
* right_table_field [VARCHAR(45)] - THis is the field that is used to join the right table to the left.
* join_type [VARCHAR(45)] - This is the type of the join (ie. inner join, outer join, left outer join, or right outer join).

### Table: query_fields
This table names and defines the fields that can be filtered and/or returned from each query.  It also indicates if and how the field is sorted as a result of the query.  Finally, the table indicates the size of the outputted data in terms of bytes.  This information will be used to arrange the results in the Results Array.
* id [INT(5)] - This is the table index.
* query [INT(5)] - This is the ID of the query that this field is associated with.
* name [VARCHAR(45)] - This is the name assigned the the field (via AS) in the query.
* description [VARCHAR(255)]- This is a brief description of the field.
* source_table [VARCHAR(45)] - This is the name of the table from which the field is derived.
* source_field [VARCHAR(45)] - This is the name of the table field from which the query field is derived.
* sort_order [INT(1)] - This is the order and direction in which the field is sorted in the query.  A zero indicates that this field is not sorted.  A negative value indicates that the field is sorted in descending order while a positive value indicates that it is sorted in ascending order.  The absolute value gives order in which the field is sorted compared to other fields in the query.
* field_size [INT(3)] - This the size in bytes of the returned value.  It is used to position and size the output into the FORTH array.

## The Selection String
The user-defined Selection String contains a comma-delimited list of query fields in the order they will be provided in the results table.  The names must be available in the designated query.  Furthermore, if any of the field names are enclosed in parentheses, they will be interpreted as grouped fields and used to create a GROUP clause in the resulting query.  If grouped fields are specified, all ungrouped fields will be interpreted as being the first entry of the grouped set.  This means that they will be explicitly listed as First(FieldName) in the SELECT,  WHERE, and ORDER fields of the resulting SQL query.  The display array will be ended by a period or when it exceeds 200 characters.  Errors in the syntax or listed field names will terminate the query and return an error.

## The Filter String
The user-defined Filter Array contains a string which is treated as a SQL WHERE statement. An error will be generated if there is an error in syntax or any of the listed fields are not available in the query.  If any of the fields have been grouped using parentheses in the Select array, then the C++ code will expand all non-grouped fields in the Filter Array as First(FieldName) before plugging the filter into the WHERE statement of the SQL query.

## The Results Array
The user-defined results array R(m, n) is an appropriate sized portion of the VM memory that can accept the formatted results of the query.  Each row (m) of the results array must be long enough to accept all the data returned from a single query entry.  For example, a query that returns a short integer (2 bytes), two long integers (8 bytes) and a 20 character string (20 bytes) must be 30 bytes in length (i.e. n = 0 to 29).  This value must then be multiplied by the number of anticipated results to obtain the total size of the array.  If the query is expected to return nine results, the total array must be 300 bytes long (30 x (9 +1) = 300).

## The Query Algorithm
The query command provides a general mechanism for players to design flexible and powerful queries within the FORTH programming environment.  As mentioned above, the query command pulls five values off the stack, which are used to define the query and its output.  Whenever the FORTH VM places a query command, the Game Engine must perform the following steps:
Use the first value on the top of the stack to identify the specific ingame query that is being performed.
If a SQL script hasn’t already been generated for the ingame query, use the the table_joinds and query_filters tables to construct the appropriate script and store it in the queries.query_script field for future use.
Use place the name of the previously or recently-created ingame query to populate the FROM field of the user-defined query.

Use the second item on the stack to pull the Selection String from the FORTH VM and parse this for the fields that will be used in the query.  This will involve confirming that each of the listed fields are available via the query, using parenthetical fields names to create grouped results, as necessary identifying ungrouped fields that will display results from the first entry in the grouped output.  This step will generate script for the SELECT and GROUP clauses of the SQL query.

Use the third item on the stack to retrieve the Filter String from the drone’s VM.  If there are grouped fields in the user-defined query, make sure that Filter String specifies any non-grouped fields as First(FieldName).  Use the modified Filter String to generate the WHERE phrase in the user-defined query.

Combine the SELECT, FROM, WHERE, and GROUP clauses into a SQL query call and capture the results in properly defined C++ arrays before parsing the results into the user-defined Results Array in the drones VM.  
Use the fourth item on the stack to locate the Results Array in the VM and the fifth value on the stack to limit the number of returned results.


# Chapter 8. Implementation

