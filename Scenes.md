Basic code to run scenes, just change the variable sceneId to the desired scene id

``` lua
local function runScene()
     local sceneId = 1
     luup.call_action("urn:micasaverde-com:serviceId:HomeAutomationGateway1","RunScene",{ SceneNum=sceneId },0)
end
```