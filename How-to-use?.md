## Quick overview
With StatesEngine you can create StateObjects, add them to states and manage them using special subsystem. For example your game contains 3 states: Menu, Options and GameState. You can create this states using StateObjects. For example:

**Menu**
* MenuUI -- StateObject.
* MenuUIEventsListener -- can be StateObject or part of MenuUI.

**Options**
* OptionsUI -- StateObject.
* OptionsUIEventsListener -- can be StateObject or part of OptionsUI.

**Game**
* GameUI -- StateObject.
* GameUIEventsListener -- can be StateObject or part of GameUI.
* Map -- StateObject that inherits StateObjectsManager or implement StateObjectsHub.
* MapObjects -- StateObjects, will be added to Map.
* GameEventsListener -- StateObject, listens all internal game events (not UI events).

**Required subsystems**
* StatesEngine for managing states.
* Options
* Achievements

**Changing states**

It's two ways to managing states:

* **First** way is to create all states in game Start () and keep them in GameApplication class. It requires much more memory, but you can switch states in one moment.

* **Second** way is to keep only one state in one time and clear and recreate it when state change needed. It is require more time to state changing, but more suitable for bigger games. It can be realized by special state changing functions: InitMenuState, InitOptionsState and InitGameState. On application startup you will create empty StateObjectsManager as current state and in begin of each function clear it:
```c++
StatesEngine::StatesEngine *statesEngine = context->GetSubsystem <StatesEngine::StatesEngine> ();
statesEngine->GetState <StatesEngine::StateObjectsManager> ()->DisposeAll ("any");
statesEngine->GetState <StatesEngine::StateObjectsManager> ()->RemoveAll ("any");
```

Second way is easier to implement and don't use much memory, but in some cases this way can cause some freezes and in this case it will be good to implement special loading screen state.

## StateObject lifecycle.

StateObject has 3 pure virtual methods: Init (), Update (timeStep) and Dispose (). All this methods called automatically by StateObjectsHub and StateObjectsManager, but you can call them manually if you need.
* Init () method called automatically by StateObjectsHub::Add (object) and StateObjectsHub::Create (objectType). In this method you will init your object and set ready_ = true and return true if object initialized successfully, otherways ready_ will be false and Init () will return false! If you prefer to use StateObjectsHub::Create (objectType), but object will be configured before Init (), you can recall Init () after configuring object.
* Update (timeStep) called each frame if object's ready_ setted to true and object's isWillBeUpdated_ setted to true.
* In Dispose () you will dispose object's variables and set them to "clear" state.
* Object can remove itself from parent StateObjectsHub/StateObjectsManager by setting isWillBeDeleted_ = true. After updating of all objects StateObjectsHub/StateObjectsManager will call Dispose () of this object and remove it from objects vector.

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