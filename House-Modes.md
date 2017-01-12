Check for different House modes using the **[House Modes Plugin](https://apps.mios.com/plugin.php?id=7246)**

***

##Home Mode

**Get**
```lua
local function isHomeMode()
     local modeID = 43
     local modeType = "urn:micasaverde-com:serviceId:HouseModes1"
     local mode = luup.variable_get(modeType, "HMode", modeID )
     return (mode == "1")
end
```
**Set**
```lua
local function setHomeMode()
     local modeID = 43
     local modeType = "urn:micasaverde-com:serviceId:HouseModes1"     
     luup.call_action(modeType ,"SetHMode", {newHModeValue= "1"}, modeID )
end
```

##Away Mode

**Get**
```lua
local function isAwayMode()
     local modeID = 43
     local modeType = "urn:micasaverde-com:serviceId:HouseModes1"
     local mode = luup.variable_get(modeType, "HMode", modeID )
     return (mode == "2")
end
```
**Set**
```lua
local function setAwayMode()
     local modeID = 43
     local modeType = "urn:micasaverde-com:serviceId:HouseModes1"     
     luup.call_action(modeType ,"SetHMode", {newHModeValue= "2"}, modeID )
end
```

##Night Mode

**Get**
```lua
local function isNightMode()
     local modeID = 43
     local modeType = "urn:micasaverde-com:serviceId:HouseModes1"
     local mode = luup.variable_get(modeType, "HMode", modeID )
     return (mode == "3")
end
```
**Set**
```lua
local function setNightMode()
     local modeID = 43
     local modeType = "urn:micasaverde-com:serviceId:HouseModes1"     
     luup.call_action(modeType ,"SetHMode", {newHModeValue= "3"}, modeID )
end
```

##Vacation Mode

**Get**
```lua
local function isVacationMode()
     local modeID = 43
     local modeType = "urn:micasaverde-com:serviceId:HouseModes1"
     local mode = luup.variable_get(modeType, "HMode", modeID )
     return (mode == "4")
end
```
**Set**
```lua
local function setVacationMode()
     local modeID = 43
     local modeType = "urn:micasaverde-com:serviceId:HouseModes1"     
     luup.call_action(modeType ,"SetHMode", {newHModeValue= "4"}, modeID )
end
```