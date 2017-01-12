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

**lastDoorWindowOpened**
> Contains the last time a door or window was opened
##Scenes

**Check Motion Direction** [id: 29]
>This code should be in a scene that runs everytime any sensor gets tripped and determine the direction of the movement. 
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

>This scene should be triggered by all the sensors and lights of the house (inside including doors)

```lua
lastMovement = os.time()
```

**Monitor For Empty House** [id:]

> The code should run every 5 minutes, it will trigger the away mode once its detected the house is empty (idle for 1 hour, no sensors movement and door or windows closed after)

```lua
-- Maximum idle time (1 hour)
local maxIdleTime = 60 * 60

local function isHomeMode()
     local modeID = 43
     local modeType = "urn:micasaverde-com:serviceId:HouseModes1"
     local mode = luup.variable_get(modeType, "HMode", modeID )
     return (mode == "1")
end

local function setAwayMode()
     local modeID = 43
     local modeType = "urn:micasaverde-com:serviceId:HouseModes1"     
     luup.call_action(modeType ,"SetHMode", {newHModeValue= "2"}, modeID )
end

if ((os.time() - lastMovement) > maxIdleTime) and (lastDoorWindowOpened > lastMovementSensorTrip) then
     if isHomeMode() then
          setAwayMode()
          return true
     end
end
return false
```