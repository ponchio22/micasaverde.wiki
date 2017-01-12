##Sala

**Last Trip**
```lua
local function getLivingRoomLastTrip()
     return luup.variable_get("urn:micasaverde-com:serviceId:SecuritySensor1", "LastTrip", 15)
end
```

## Pasillo

**Last Trip**
```lua
local function getHallwayLastTrip()
     return luup.variable_get("urn:micasaverde-com:serviceId:SecuritySensor1", "LastTrip", 9)
end
```