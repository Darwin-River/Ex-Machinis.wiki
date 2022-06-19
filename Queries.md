# In-Game Queries

This appendix lists the specific in-game queries that are being proposed and developed for Ex Machinis.  These queries are organized in terms of the database structures that they support.

| Category | Query ID | Name | Description | MySQL Script|
|:---------|:---------|:-----|:------------|:------------|
| Companies | 100 | Get company name | Returns the name of the company with the specified Company ID. | SELECT users.name FROM users WHERE (((users.user_id)=[value_1]));
| Companies | 101 | Get company credits | Returns the number of credits owned by the specified Company ID. | SELECT users.credits FROM users WHERE (((users.user_id)=[value_1]));
| Companies | 110 | List company drones | Lists the IDs of the spacecraft owned by company N. | SELECT agents.agent_id FROM agents WHERE (((agents.user_id)=[value_1])) ORDER BY agents.agent_id;
| Spacecraft | 200 | Get drone name | Returns the name of the spacecraft with the specified Spacecraft ID. | SELECT agents.name FROM agents WHERE (((agents.agent_id)=[value_1]));
| Spacecraft | 201 | Get spacecraft owner | Returns the Company ID of the company that owns the specified Spacecraft ID. | SELECT agents.user_id FROM agents WHERE (((agents.agent_id)=[value_1]));
| Spacecraft | 202 | Get drone location | Returns the Location ID of the spacified Spacecraft ID. | SELECT new_location FROM events WHERE event_type=3 AND drone=[value_1] AND outcome=1 ORDER BY timestamp DESC;
| Spacecraft | 203 | Get hull type | Returns the hull type ID for the indicated spacecraft. | SELECT hull_type FROM agents WHERE agent_id=[value_1];
| Spacecraft | 204 | Get cargo mass | Returns the total mass of the resources in the cargo hold of the specified spacecraft. | SELECT  o.new_cargo FROM (SELECT MAX(timestamp) AS maxtime FROM events WHERE drone = [value_1] AND outcome = 1 AND (event_type =1 OR event_type = 2) GROUP BY drone) AS f INNER JOIN events AS o ON o.timestamp = f.maxtime WHERE o.drone = [value_1];
| Spacecraft | 205 | Get my spacecraft ID | Returns the spacecraft ID of the current drone. | SELECT agent_id FROM agents WHERE agent_id  =  [drone_id];
| Spacecraft | 210 | List spacecraft inventory | Returns the resorce ID and unit qantity for each item in the specified drone | SELECT o.resource, o.new_quantity FROM (SELECT resource, MAX(timestamp) AS maxtime FROM events WHERE drone = [value_1] AND outcome = 1 AND (event_type =1 OR event_type = 2) GROUP BY drone, resource) AS f INNER JOIN events AS o ON o.timestamp = f.maxtime AND o.resource = f.resource WHERE o.drone = [value_1] ORDER BY o.new_quantity DESC;
| Spacecraft | 212 | Get resource quantity | Returns the amount of the specified resource ID that is in the cargo hold. | SELECT o.new_quantity AS result, locked FROM (SELECT resource, MAX(timestamp) AS maxtime FROM events WHERE resource = [value_1] AND outcome = 1 AND event_type < 3) AS f INNER JOIN events AS o ON o.timestamp = f.maxtime AND o.resource = f.resource WHERE o.drone = [drone_id] AND o.locked = 0;
| Hulls | 300 | Get hull name | Returns the hull name for the indicated hull type. | SELECT name FROM hulls WHERE id=[value_1];
|Hulls | 301 | Get cargo capacity | Returns the cargo capacity of the indicated hull type. | SELECT cargo_capacity FROM hulls WHERE id=[value_1];
| Resources | 400 | Get resource name | Returns the name of the indicated resource. | SELECT name FROM resources WHERE id=[value_1];
| Resources | 401 | Get resource mass | Returns the unit mass of the resource in kg. | SELECT mass FROM resources WHERE id=[value_1];
| Resources | 410 | List best extraction sites | Returns a list of the best extraction sites abundancies for the specified resource | SELECT location, multiplier FROM abundancies WHERE resource=[value_1] ORDER BY multiplier DESC;
| Protocols | 500	| Get protocol name | Returns the name of the specified protocol | SELECT name FROM protocols WHERE id = [value_1];
| Protocols | 501	| Get protocol duration	| Returns the duration in minutes of the specified protocol | SELECT MAX(time) FROM (SELECT time FROM resource_effects WHERE protocol = [value_1] UNION SELECT time FROM market_effects WHERE protocol = [value_1])  AS combined;
| Protocols | 510	| List consumed resources | Lists resources and their quantities that are consumed by the specified protocol | SELECT resource, quantity FROM resource_effects WHERE protocol=[value_1] AND deplete=1 AND locked=0 ORDER BY quantity DESC;
| Protocols | 511	| List produced resources | Lists resources and their quantities that are produced by the specified protocol |	SELECT resource, quantity FROM resource_effects WHERE protocol=[value_1] AND deplete=0 AND locked=0 ORDER BY quantity DESC;
| Protocols | 512	| List retained resources | Lists resources and their quantities that are used but not consumed by the specified protocol |	SELECT resource, quantity FROM resource_effects WHERE protocol=[value_1] AND deplete=0 AND locked=1 ORDER BY quantity DESC;
| Protocols | 520	| List consuming protocols	| Lists all the protocols that consume the specified resource | SELECT protocol, quantity FROM resource_effects WHERE resource = [value_1] AND deplete = 1 AND locked = 0 ORDER BY quantity DESC;
| Protocols | 521	| List producing protocols	| Lists all the protocols that produce the specified resource | SELECT protocol, quantity FROM resource_effects WHERE resource = [value_1] AND deplete = 0 AND locked = 0 ORDER BY quantity DESC;
| Protocols | 522	| List retaining protocols	| Lists all the protocols that use but don't consume the specified resource | SELECT protocol, quantity FROM resource_effects WHERE resource = [value_1] AND deplete = 0 AND locked = 1 ORDER BY quantity DESC;
| Markets | 600	| List local buy orders	| Return a list of best local buy orders along with price and quantity for the specified resource.
| Markets | 601	| List solar buy orders	| Return a list of best solar system wide buy orders along with price and quantity for the specified resource.
| Markets | 610	| List local sell orders	| Return a list of best local sell orders along with price and quantity for the specified resource.
| Markets | 611	| List solar sell orders	| Return a list of best solar system wide sell orders along with price and quantity for the specified resource.
| Locations | 700 | Get location name | Returns the name of the specified location. | SELECT object_name FROM objects WHERE object_id=[value_1];
| Locations | 701 | Get location type | Returns the type of the specified location. | SELECT object_type FROM objects WHERE object_id=[value_1];
| Locations | 702 | Get location central body | Returns the central body of the specified locaiton. | SELECT central_body_object_id FROM objects WHERE object_id=[value_1];
| Locations | 710 | List orbting bodies | Lists the location IDs of the objects orbiting the specified location. | SELECT object_id FROM objects WHERE central_body_object_id=[value_1];
| Locations | 720 | List local drones | Lists all the drones at the current location | SELECT agent_id FROM agents WHERE object_id =[value_1];
| Locations | 730 | List local resources | Lists the minable resources and their abundancies at the specified location. | SELECT resource, multiplier FROM abundancies WHERE location=[value_1] ORDER BY multiplier DESC;
| Events | 800	| List personal events	| Lists most recent events that affect the specified drone. | SELECT id FROM events WHERE outcome=1 AND drone=[value_1] ORDER BY timestamp DESC;
| Events | 801	| List recent events	| Lists most recent events. | SELECT id FROM events WHERE outcome=1 ORDER BY timestamp DESC;
| Events | 810	| Get event type | Returns the event type ID of the specified event | SELECT event_type FROM events WHERE outcome=1 AND id=[value_1];
| Events | 811	| Get event type name	|
| Events | 820	| Get acting spacecraft	|
| Events | 821	| Get associated protocol	|
| Events | 831	| Get affected spacecraft	| Returns ID of the spacecraft that was affected by the specified event | SELECT drone FROM events WHERE outcome=1 AND id=[value_1];
| Events | 832	| Get affected resource	| Returns the ID and quantity of the resource that was affected by the specified event | SELECT resource, new_quantity FROM events WHERE outcome=1 AND id=[value_1];
| Events | 840	| Get new credits	| Returns the new credit value that results from the specified event. | SELECT new_credits FROM events WHERE outcome=1 AND id=[value_1];
| Events | 841	| Get new location	| Returns the new location that results from the specified event. | SELECT new_location FROM events WHERE outcome=1 AND id=[value_1];
| Events | 842	| Get event time	|
