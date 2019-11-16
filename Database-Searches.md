# Database Searches
Each drone has access to an internal database, which contains information on events that directly affected the drone, were observed by the drone, or were reported to the Earth-bound Central Database and uploaded to the drone.  Therefore, a collection of words that can be used to query the onboard database will be a key part of the FORTH lexicon. 
Drones can access their internal database (a subset of the Game Database) via predefined SQL queries. The queries will serve to organize the data for player consumption as well as limit the information in the Game Database that the players have access to.  Available queries are defined via the queries table, which is described below.
The drone’s internal database and the much larger Central Database are virtual constructs, which consist of a subset of the data contained in the Game Database.  Basically, each drone will be able to search the Game Database for any events that are linked to the drone’s ID or the Central Database ID (Drone ID = 0) via the links formed by the observations table.  In addition to using the observations table to search event data, the drones will also be able to search data contained in many of the static tables such as the objects and protocols tables.

## Running a Query  
Drones can evoke any one of the predefined ingame queries with the FORTH-based query command.  Depending on the specific query, the query command pulls three or more values from the stack as follows:
The number of the query that the player is invoking
1. A pointer to a Results Array that will receive the query results
2. A value that indicates the size of the Results Array in bytes
3. Any additional parameters that are required by the specific query

## The Queries Table
A single table is used to define the queries that are available to drones through the FORTH query interface.  This is a static table, which does not change as the result of gameplay.  However, the table can be edited by the system administrator to change the type and scope of queries that are available to the players. 

### Table: queries
The queries table provides a name and description for each of the possible drone-invoked queries. It also has a field that contains the SQL script for the query, which is written by the system administrator when the query is defined.
id [INT(5)] - This is the table index.  This is the value that the FORTH query routine uses to identify the query.  Max 65,534 (FFFF).
* name  [VARCHAR(45)] - This is the name of the query.
* description [VARCHAR(255)] - This is a brief description of the query.
* parameters [INT(1)] - This is the number of query-specific parameters that are pulled from the stack.
* script  [VARCHAR(255)] - This is the SQL-formatted query script for the particular query. The script is created by the * system administrator using standard SQL syntax.  The system administrator can add variables to the script, which will be replaced by user-supplied parameters or environmental variables when the query is executed

## Query Variables
When writing a script for the queries.script field, the system administrator will use SQL syntax to indicate how data will be selected, sorted, and reported back to the drone.  In addition to naming specific tables, fields, joins, and search terms in the query script, the system administrator can include variables, which will be replaced with player or Game Engine supplied values when the query is actually performed,  The variables that the system administrator will be able to use in the query script are as follows:
* [value_1] will be replaced by the first query specific parameter that is pulled from the stack and rendered as a decimal integer. [value_2], [value_3], and [value_4] will do the same with the second, third, and fourth query-specific parameters that are pulled from the stack.
* [string_1] will be replaced by the string that is pointed to by the first query-specific parameter on the stack.  The ASCII string will be pulled from the drone’s memory location pointed to by the user supplied address. [string_2], [string_3], and [string_4] will do the same for the second, third, and fourth user-supplied values found on the stack.
* [drone_id] will be replaced by the integer ID of the drone that is performing the query.
* [time_delay] will be replaced by the distance in light minutes that the drone is from Earth.

## The Query Algorithm
The query command provides a general mechanism for players to query portions of the Game Database from within the FORTH programming environment.  As mentioned above, the query command pulls three or more values off the stack, which are used to define the query and its output.  Whenever the FORTH VM executes a query command, the Game Engine performs the following steps:
1. The Game Engine begins by pulling the first value off of the stack and using it to look up the player-evoked query in the queries table via queries.id.  This entry will tell the Game Engine how many query-specific parameters to pull off the stack and what SQL script to run when executing the query.
2. Next, the Game Engine retrieves the Results Array Pointer from the stack. This pointer tells the Game Engine where to report the query results.  
3. The Game Engine will also pull a value off the stack that lists the maximum size of the Results Array in bytes. The Game Engine will not write to the Results Array beyond this point.
4. The Game Engine will likely also retrieve query-specific values from the stack. The number of values that are pulled from the stack is specified in queries.parameters.  If there aren’t enough values on the stack to complete the query, the Game Engine will place a -1 on the stack and end the query routine.
5. Once it has retrieved all the required parameters from the stack, the Game Engine replaces each of the variables in a copy of the queries.script string with the corresponding user and Game Engine supplied values as indicated in the preceding Query Variables section.
6. The Game Engine executes the resulting SQL query.  If the query call produces an error, the Game Engine places -2 on the stack and ends the FORTH-invoked query routine.  Otherwise, it places a 1 on the stack and parses the query results into the VM, starting at the location indicated by the pointer it pulled from the stack in Step 2.
7. When parsing the results, the Game Engine will step through each returned value and determine the data type (as defined by the specific SQL DB filed ).  Integers will be placed in memory as 16-bit values.  Text will be imported into the VM as strings equal in length to the size allocated for the text in the SQL database.  Times will be placed in memory as two 16-bit values.  The first value will count the number of days from 1 January 2000,  The second value will count the number of even seconds (every other second) since midnight. These data will be placed one after another in the VM until all the columns and rows have been processed or the Game Engine reaches the end of the Results Array as indicated by the value collected in step 3.

## First Query Example
One query, which will be available to players, reports the most recent events that were experienced by a drone.  This query will be defined with the following queries table entry:

> id=1; name=”Recent Events”; parameters=1; script=”SELECT events.id, events.time FROM observations INNER JOIN events ON observations.event =events.id WHERE observations.drone=[drone_id] AND observations.time BETWEEN CURRENT_TIMESTAMP AND CURRNET_TIMESTAMP - INTERVAL [value_1] MINUTE ORDER BY events.time DESC;”

The player will evoke this query by sending something like the following instruction to his drone:

> <run> 
>   variable results_array ( create a variable to accept the query result )
>   200 allot ( allocate 200 bytes of memory for use with the variable )
>   120 200 results_array 1 query ( retrieves all events up to two hours old )
>   results_array @ . ( prints the ID of the most recent event )
>   results_array 2 + @ . ( prints the date value of the most recent event )
>   results_array 4 + @ . ( prints the time value of the most recent event )
>   results_array 6 + @ . ( prints the ID of the second most recent event ) 
> </run>

When the Game Engine process the query command it will use the first number on the stack (1) to look up the query that’s being invoked by the drone (queries.id = 1).  This will tell the Game Engine that it should pull one additional parameter-specific value from the stack (queries.parameters = 1).

Then, the Game Engine will pull the pointer to the Results Array from the stack (placed on the stack by results_array) and the value that indicates the maximum size of the array (200).  These values will tell the Game Engine where it should report the results.

Finally, the Game Engine will pull the one query-specific value from the stack (120).  It will replace [value_1] with “120” in the script.  It will also replace [drone_id] with the ID of the drone that’s running the script.

Having replaced the variables in the SQL script with real values, the Game Engine will execute the query via a C++ SQL database call.  It will then parse the returned values into the VM at the location that’s pointed to by the results_array.  Since, in this case, the returned results are integers, the Game Engine will record a series of 16 bit values in the VM.  It will do this until it reaches the end of the search results or the upper bound placed on the Results Array (results_array + 200).  The 16-bit values will be arrayed in memory this particular query as follows:

> [First Event ID - 2] [First Date Value - 2] [First Time Value - 2] [Second Event ID - 2] [Second Date Value - 2] [Second Time Value - 2] …

In the above memory map, each value is accompanied by a number that indicates how many bytes it occupies.

## Second Query Example
Another query would allow players to look up the ID of a specific orbital object.  This query would be defined in the queries table as follows:

> id=2; name=”Get Object ID”; parameters=1; script=”SELECT objects.id FROM objects WHERE objects.name=”[string_1]” ”

The player would likely invoke this query as follows:

> <run>
>   : earth $“ Earth” ; ( create a named search string ) 
>   earth 2 results_array 2 query ( retrieves the object ID for Earth )
>   results_array @ . ( prints the ID of the most recent event )
> </run>

As with the other example, the Game Engine will begin by pulling values for the query ID, Results Array pointer, and Results Array size off the stack.  It will use the query ID to look up the query script in the queries table and determine whether it needs to grab additional values from the stack.  In this case, the queries table entry indicates that it needs to pull one query-specific parameter from the stack.  This will be the value placed on the stack by the FORTH word “earth”.

When the word earth is called, it places an address on the stack that points to the string “Earth” in the VM.  However, since $” creates a counted string, the first byte at this location contains an 8-bit value, which indicates the length of the string in bytes.  The Game Engine will use this pointer and the byte to pull the search string “Earth” from memory and replace [string_1] with the “Earth” in the query script.

After implementing the query, the Game Engine will place the results in the Results Array.  In this case, the query should only return one integer value, which will occupy the first two bytes of the array.  The player will access this value by fetching (@) the 16-bit value from the address provided by results_array.
