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

If you want to use StatesEngine from Lua, [read article about this.](https://github.com/KonstantinTomashevich/states-engine-for-urho3d/wiki/Using-StatesEngine-from-Lua)