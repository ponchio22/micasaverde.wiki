List of functions to turn on/off lights 

## Kitchen

**On**
``` lua
local function turnOnKitchenLight()
     local kitchenLightID = 18
     local kitchenLightType = "urn:upnp-org:serviceId:SwitchPower1"
     luup.call_action(kitchenLightType ,"SetTarget",{ newTargetValue="1" },kitchenLightID )
end
```
**Off**
``` lua
local function turnOffKitchenLight()
     local kitchenLightID = 18
     local kitchenLightType = "urn:upnp-org:serviceId:SwitchPower1"
     luup.call_action(kitchenLightType ,"SetTarget",{ newTargetValue="0" },kitchenLightID )
end
```