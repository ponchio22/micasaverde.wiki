##Global Variables

These can be accessed from any scene

**movementDirection**
> Indicates the direction of the last detected walk pattern
- **"0"** No motion
- **"1"** Moving to Hallway
- **"2"** Moving to Kitchen

**lastMovementSensorTrip**
> Contains the last trip time of any of the movement sensors

##Scenes

**Check Motion Direction**

This code should be in a scene that runs everytime any sensor gets tripped and determine the direction of the movement. 
Logs the last movement and set the direction of the movement in a variable

```lua
local tNow = os.time()

local function getLivingRoomLastTrip()
     return luup.variable_get("urn:micasaverde-com:serviceId:SecuritySensor1", "LastTrip", 15)
end

local function getHallwayLastTrip()
     return luup.variable_get("urn:micasaverde-com:serviceId:SecuritySensor1", "LastTrip", 9)
end

local salaSensorLastTrip = getLivingRoomLastTrip()
local pasilloSensorLastTrip = getHallwayLastTrip()
local within10Seconds =  (math.abs((tNow  - salaSensorLastTrip )  -  (tNow  - pasilloSensorLastTrip )) < 10 )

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