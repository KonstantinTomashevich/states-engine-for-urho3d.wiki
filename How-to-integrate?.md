**Requirments**
* Urho3D empty project.
* StatesEngine SDK (See [How to build?](https://github.com/KonstantinTomashevich/states-engine-for-urho3d/wiki/How-to-build%3F)).

**Step 1. Include StatesEngine package.**
```cmake
if (NOT STATES_ENGINE_SDK)
    message (FATAL_ERROR "Please, specify STATES_ENGINE_SDK")
endif ()
set (StatesEngine_DIR ${STATES_ENGINE_SDK}/cmake)
find_package (StatesEngine REQUIRED)
```
**Step 2. Include StatesEngine headers.**
```cmake
include_directories (${STATES_ENGINE_SDK}/include)
```
**Step 3. Link your targets and StatesEngine library.**
```cmake
target_link_libraries (YourTargetName StatesEngine)
```
**Step 4. Init StatesEngine subsystem in your application and add empty state.**
```c++
StatesEngine::StatesEngine *statesEngine = new StatesEngine::StatesEngine (context_);
statesEngine->Init ();
context_->RegisterSubsystem (statesEngine);
statesEngine->SetupState (Urho3D::SharedPtr <StatesEngine::StateObjectsManager> (new StatesEngine::StateObjectsManager (context_)));
```
**It's all! Now you can [use StatesEngine](https://github.com/KonstantinTomashevich/states-engine-for-urho3d/wiki/How-to-use%3F) in your project!**
