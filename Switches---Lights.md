List of functions to turn on/off lights 

## Kitchen

**On**
``` lua
local function turnOnKitchenLight()
     luup.call_action("urn:upnp-org:serviceId:SwitchPower1","SetTarget",{ newTargetValue="1" },18)
end
```
**Off**
``` lua
local function turnOffKitchenLight()
     luup.call_action("urn:upnp-org:serviceId:SwitchPower1","SetTarget",{ newTargetValue="0" },18)
end
```

## Living Room
**On**
``` lua
local function turnOnLivingRoomLight()
     luup.call_action("urn:upnp-org:serviceId:SwitchPower1","SetTarget",{ newTargetValue="1" },17)
end
```
**Off**
``` lua
local function turnOffLivingRoomLight()
     luup.call_action("urn:upnp-org:serviceId:SwitchPower1","SetTarget",{ newTargetValue="0" },17)
end
```