## Using StatesEngine from Lua
Because Lua does not support Object Oriented Design, StatesEngine Lua API has some changes.

**How to get StatesEngineSubsystem?**
```lua
-- This function returns StatesEngineSubsystem same as context_->GetSubsystem <StatesEngineSubsystem> () in C++.
GetStatesEngine ()
```

**How to create StateObject using only lua code?**
```lua
-- Firstly we will create our class using 'Class' function, our class will inherit '_G.StatesEngine_LuaStateObjectInstance'
_G.TestLuaObjectClass = Class (_G.StatesEngine_LuaStateObjectInstance)

-- Add constructor function
function _G.TestLuaObjectClass:Construct (firstValue, secondValue)
    _G.StatesEngineUtils.LuaStateObjectInstance.Construct (self)
    self.firstValue_ = firstValue
    self.secondValue_ = secondValue
end

-- Implement StateObject's Init, Update and Dispose
-- You object can access to this vars:
--     self.ready_ -- access to ready_ of LuaStateObject.
--     self.isWillBeUpdated_ -- access to isWillBeUpdated_ of LuaStateObject.
--     self.isWillBeDeleted_ -- !writeonly! access tp isWillBeDeleted_ of LuaStateObject.
--     self.parent_ -- !readonly! access to parent_ of LuaStateObject.
--     self.cxxObject_ -- !readonly! pointer to your LuaStateObject, which handles this lua state object instance.

function _G.TestLuaObjectClass:Init ()
    -- do what you need
    self.lastInitReturn_ = true -- C++ will recieve this as return
    return true
end

function _G.TestLuaObjectClass:Update (timeStep)
    -- do what you need
    self.lastUpdateReturn_ = true -- C++ will recieve this as return
    return true
end

function _G.TestLuaObjectClass:Dispose ()
    -- do what you need
    self.lastDisposeReturn_ = true -- C++ will recieve this as return
    return true
end

-- There are 3 ways to create LuaStateObject.

-- Way 1, create using StateObjectsManager function
local myObject1 = GetStatesEngine ():GetState ():CreateLuaStateObject ("_G.TestLuaObjectClass", "\"Hello, world!\", {\"val1\" = 427, \"val2\" = 759}")

-- Way 2, create LuaStateObject using StateObjectsManager::Create and configure it.
local myObject2 = GetStatesEngine ():GetState ():Create ("LuaStateObject")
myObject2:CreateObject ("_G.TestLuaObjectClass", "\"Hello, world!\", {\"val1\" = 427, \"val2\" = 759}")
myObject2:Init ()

-- Way 3, do all manually
local myObject3 = StatesEngine.LuaStateObject:new (context)
myObject3:CreateObject ("_G.TestLuaObjectClass", "\"Hello, world!\", {\"val1\" = 427, \"val2\" = 759}")
GetStatesEngine ():GetState ():Add (myObject3)
```
**How to get lua table of my LuaStateObject?**
```lua
-- All lua state object instances stored to _G.StatesEngineUtils.LuaStateObjects.
_G.StatesEngineUtils.LuaStateObjects [myObject:GetObjectName ()]
```

**Some additional StateObjectsManager functions for easier work from Lua.**
```lua
-- Because StatesEngine uses Urho3D::SharedPtrs, but Lua does not support them, second bool parameter added to this functions:
StatesEngineSubsystem:SetupState (state, isKeepPrevious)
StatesObjectsManager:Remove (stateObject, isKeepThisStateObject)
StatesObjectsManager:RemoveAll (cxxTypeName, isKeepThem)
SceneContainer:Set (urho3dScene, isKeepPrevious)
-- By default this second parameter is false, but if it true, objects !will not! be deleted. It can be used if your LuaStateObject used only in Lua, but you want to save it from deleting.

-- Added StateObjectsManager functions for getting LuaStateObject by typeName of it's lua instance, for example by _G.TestObject.
StateObjectsManager::GetByLuaTypeName (luaTypeName)
StateObjectsManager::GetAllByLuaTypeName (luaTypeName)
StateObjectsManager::RemoveAllByLuaTypeName (luaTypeName, isKeepThem)
```