### House Modes

Check for different House modes using the **[House Modes Plugin](https://apps.mios.com/plugin.php?id=7246)**

***

**Night Mode**
```
local function isNightMode()
     local modeID = 43
     local modeType = "urn:micasaverde-com:serviceId:HouseModes1"
     local mode = luup.variable_get(modeType, "HMode", modeID )
     return (mode == "3")
end
```

**Home Mode**
```
local function isHomeMode()
     local modeID = 43
     local modeType = "urn:micasaverde-com:serviceId:HouseModes1"
     local mode = luup.variable_get(modeType, "HMode", modeID )
     return (mode == "1")
end
```

**Away Mode**
```
local function isHomeMode()
     local modeID = 43
     local modeType = "urn:micasaverde-com:serviceId:HouseModes1"
     local mode = luup.variable_get(modeType, "HMode", modeID )
     return (mode == "2")
end
```

**Vacation Mode**
```
local function isHomeMode()
     local modeID = 43
     local modeType = "urn:micasaverde-com:serviceId:HouseModes1"
     local mode = luup.variable_get(modeType, "HMode", modeID )
     return (mode == "4")
end
```