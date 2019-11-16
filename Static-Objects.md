All static objects in Ex Machinis follow elliptical orbits around the sun or another object.  Static objects specifically refer to planets, moons, asteroids, comets, space stations, and beacons, which never change their orbits. The data for these objects and their orbits are stored in the Objects Table. Drones are not considered static objects because they’re capable of changing orbits. In order to simplify gameplay, drones do not follow their own orbits.  Rather, they shadow the orbits of smaller objects like asteroids, comets, space stations, and beacons.  There is no limit to the number of drones that can shadow another object.

This chapter details the coordinate systems, parameters, and computations required to track and locate static objects, and their adjacent drones in space.  These calculations are necessary to compute the distances between objects at any time.

# The Physics Engine 
The Physics Engine is a C++ application, which runs independently on the server to maintain updated cartesian coordinates on each active orbit. It does so by simply cycling through each spacecraft and static object orbit in the database and calculating its current position in space.  Since most orbits will only require minor positional corrections during the course of the day, the Physics Engine is set to run through the tOrbits table only two to four times a day.  The following sections describe the process by which an object’s cartesian coordinates are computed from it’s orbital parameters.

# Units of Measure
All values will be computed and stored in the database terms of meters, kilograms, and degrees.  However, when distances are reported to players they will generally be given in terms of light seconds where one light second equals 2.998E+8 meters.

# Elliptic Coordinate Systems

## Polar Representation
All orbits in Ex Machinis are described using the same polar ecliptic coordinate system that is commonly applied to celestial orbits (Figure 1).  The latitude of the coordinate system is oriented on the orbital plane of the Earth with north elliptic pole being oriented in the direction of the Earth’s northern hemisphere.  The zero point for the longitude points through the sun when the Earth is at it’s vernal equinox for the northern hemisphere.  The origin (center) of the polar coordinate system changes so that it is always positioned at the central body around which the object is orbiting. 


Figure 1.  Depicts the orientation of the Ecliptic Coordinate System with respect to the Earth’s orbital plane.


## Cartesian Representation
Although the orbits are typically expressed in the polar representation of the elliptic coordinate system,  they frequently need to be converted to a cartesian representation to compute distances between objects.  In the cartesian coordinate system, the xy plane corresponds with the Earth’s orbital plane and the positive z axis points towards the north ecliptic pole.  The positive x axis points towards the sun from the Earth when the Earth is at it’s vernal equinox.

# Orbital Tables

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

### Table: abundancies
All manufacturing starts by harvesting raw materials from planets, moons, asteroids, and comets.  The types of resources that can be harvested depends on the specific object that the spacecraft is orbiting.  

The abundancies table is used to record the availability of harvestable resources at different locations.  Whenever a harvest event occurs (events.event_type = 1), the Event Engine multiplies the events.new_quantity value by the abundancies.multiplier value for the first entry in the abundancies table with the same drone location and resource values as indicated by the event.  If a matching entry is not found in the table, events.new_quantity is set to zero, indicating that the resource cannot be harvested from that location.  In this manner, the abundancies table determines the efficiency with which a resource can be extracted from a location.

The following fields are contained in the abundancies table:
* id [INT(11)] - This is the ID of the abundanies table entry.
* location [INT(5)] - This is the location to which the abundancies.multiplier applies.
* resource [INT(5)] - This is the resource to which the abundancies.multiplier applies.
* multiplier [INT(2)] - This is the amount that the harvested resource is multiplied by.

# The Orbits of Planets and Moons
We’ve created a table of orbital parameters for the planets, moons, and in-game satellites that will be used to initially populate the Objects table of the Central DB.  However, a much larger database of orbital data is available here.  We will eventually need to determine a way for importing this data into the Central DB.

# The Orbital Parameters
The following variables and conversion factors are required to define an elliptical orbit in the database and permit the computation of an object’s position along that orbit at any point in time.

## Gravitational Parameter (μ)
In orbital mechanics, the gravitational parameter can be described as
=GM
Where G is the gravitational constant (6.674×10−11 N·kg–2·m2) and M is the mass of the central body.  This equation assumes that the mass of the central body is much larger than that of the orbiting body. There is a useful table of precisely measured gravitational parameters for the major stellar objects on Wikipedia. The gravitational parameter for all major bodies will be stored in the object data tables with the units of m3/s2.

## Semimajor Axis (a)
The semimajor axis (a) is half the distance between the furthest points on the ellipse. This value is expressed in meters.

## Semiminor Axis (b)
The semiminor axis is half the distance of the minor axis, which runs through the center of the ellipse, perpendicular to the major axis. This value is expressed in meters.

## Eccentricity (e)
The eccentricity (e) is a measure of the elongation of an ellipse and can be related to semimajor (a) and semiminor (b) axis as follows:
e=1-ba2

## Mean Angular Motion (n)
The mean angular motion (n) provides the average velocity of the object as it transits the orbit.  It is expressed in radians per second and can be computed from the semimajor axis (a) as expressed in meters and the gravitation parameter () for the body which the object is orbiting.  In the case of the planets, this will be the gravitational parameter of the sun (1.327E20).  
n=a3

Once, computed, the mean angular motion needs to be converted to degrees/day first by multiplying by 57.2958 degrees/radian and then by dividing by 86,400 seconds/day.  This value can be stored in the DB for the orbital object so that it doesn’t need to be computed again.  In the case of moons, the mean angular motion is already provided in the data set.

## The orbital period (T)
The orbital period (T) is the time required for the object to complete a single orbit.
T=2n

# Key Orbital Functions
These are the main functions that need to be created and used to compute the x, y, and z coordinates for any object at time t.  

## Mean Anomaly (M(t))
The mean anomaly with respect to time (M(t)) is the angular distance at time t that an object would have from the periapsis if it moved in a circular orbit at a constant speed as described by the mean angular motion (n).
M=M0+n(t-t0)

Here, t0 is the Epoch for the orbit.  The difference in times (t - t0) should be expressed in days.
The mean anomaly can be used to compute the true anomaly of the orbiting body at a specific point in time (Figure 3).


Figure 3. This diagram depicts the relationship between the mean and true anomalies.


## Eccentric Anomaly (E)
The eccentric anomaly (E) defines the angular position of an object that is moving in an elliptical orbit.  It is related to the mean anomaly (M) as follows:
M=E-esin E

Unfortunately, the eccentric anomaly can only be computed via an iterative algorithm known as the Newton-Raphson iteration.
Ei+1=Ei-Ei-M+esin Ei1-ecos Ei

Here Ei+1 is the result of the current iteration and Ei is the result of the previous iteration.  The process should start by setting the first guess E0 to M.  The iteration is complete when the second term is sufficiently small.

## True Anomaly (ν)
The true anomaly (ν) represents the orbital objects actual angular position and can be computed from the orbit’s eccentric anomaly (E) and eccentricity (e) using the following equation:
=2arg1-ecos E2, 1+esin E2

Where arg(x,y) is the polar argument for the vector (x,y).  This function is available in many programming languages as atan2(y,x).

# Solving Kepler’s Equation with JavaScript
I found an online resource that provides a JavaScript routine for deriving the eccentric (E) and true (v) anomalies using an orbit’s eccentricity (e) and mean anomaly (M): 
http://www.jgiesen.de/kepler/kepler.html

## Radius at the True Anomaly (r)
The distance (r) of the orbital object from the central body at the true anomaly (ν) can be computed using the following equation:
r=a1-e21+ecos 

Here, both the semi-major axis (a) and the resulting radius (r) should be expressed in km.  Also, e is the orbital eccentricity.

# Converting the orbital position to Cartesian coordinates
Using the above variables, you can derive the Cartesian coordinates of the orbital object.  Each of the coordinates will be expressed in terms of km.

x = r (cos Ω cos (ω + ν) - sin Ω sin (ω + ν) cos i)

y = r (sin Ω cos (ω + ν) + cos Ω sin (ω + ν) cos i)

z = r (sin i sin (ω + ν))

This provides the Cartesian position of the orbital object with respect to the central body.  However, the central body may could be a moon that is orbiting around a planet, which is in orbit around the sun.  Therefore, the position of the orbital object with respect to the sun is the sum of the Cartesian vectors for the planet, moon, and spacecraft.