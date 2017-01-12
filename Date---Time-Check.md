Functions to check if current time is in the required range of times

***

**Time Range**
```lua
local function allowedTime()
     local pStart = "23:00"   -- Start of time period
     local pEnd = "03:00"     -- End of time period
     local allow = true       -- true runs scene during period, false blocks it
     local hS, mS = string.match(pStart,"(%d+)%:(%d+)")
     local mStart = (hS * 60) + mS
     local hE, mE = string.match(pEnd,"(%d+)%:(%d+)")
     local mEnd = (hE * 60) + mE
     local tNow = os.date("*t")
     local mNow = (tNow.hour * 60) + tNow.min
     if mEnd >= mStart then
          return (((mNow >= mStart) and (mNow <= mEnd)) == allow)
     else 
          return (((mNow >= mStart) or (mNow <= mEnd)) == allow)
     end
end
```