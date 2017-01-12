##Global Variables

These can be accessed from any scene

**movementDirection**
> Indicates the direction of the last detected walk pattern
- **"0"** No motion
- **"1"** Moving to Hallway
- **"2"** Moving to Kitchen

**lastMovementSensorTrip**
> Contains the last trip time of any of the movement sensors

**lastMovement**
> Contains the last trip of any of the sensors, doors or switches

##Scenes

**Check Motion Direction** [id: 29]

This code should be in a scene that runs everytime any sensor gets tripped and determine the direction of the movement. 
Logs the last movement and set the direction of the movement in a variable

```lua
-- Functions declaration
local function getLivingRoomLastTrip()
     return luup.variable_get("urn:micasaverde-com:serviceId:SecuritySensor1", "LastTrip", 15)
end
local function getHallwayLastTrip()
     return luup.variable_get("urn:micasaverde-com:serviceId:SecuritySensor1", "LastTrip", 9)
end
-- Variables
local tNow = os.time()
local salaSensorLastTrip = getLivingRoomLastTrip()
local pasilloSensorLastTrip = getHallwayLastTrip()
local within10Seconds =  (math.abs((tNow  - salaSensorLastTrip )  -  (tNow  - pasilloSensorLastTrip )) < 10 )
-- Logic
if within10Seconds then
     -- Movement to hallway
     if  (tNow  - salaSensorLastTrip )  > (tNow  - pasilloSensorLastTrip )  then 
          movementDirection = "1"
     -- Movement to kitchen
     else
          movementDirection = "2"
     end
else
     movementDirection = "0"
end
lastMovementSensorTrip = os.time()
```

**Register Any Movement** [id:30]

This scene should be triggered by all the sensors and lights of the house (inside including doors)

```lua
lastMovement = os.time()
```