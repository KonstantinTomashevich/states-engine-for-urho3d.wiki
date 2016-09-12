### List of used CMake variables:
* **URHO3D_HOME** -- path to Urho3D SDK, same as for all other Urho3D downstream projects.
* **STATES_ENGINE_ENABLE_TESTING** -- build tests or not? Tests can be runned using _make test_.
* **STATES_ENGINE_ENABLE_ASSERTION** -- enable _assert_ macros in StatesEngine code. Useful for debugging.
* **STATES_ENGINE_LIB_TYPE** -- type of StatesEngine library, same as for all library targets.
* **STATES_ENGINE_INSTALL** -- enables _install target_/
* **STATES_ENGINE_LUA** -- enables Lua bindings. If _STATES_ENGINE_ENABLE_TESTING_ enables Lua bindings test too.
* **TOLUAXX_EXECUTABLE** -- path of _tolua++_ executable. By default used bin/tool/tolua++ from Urho3D SDK. Used only if _STATES_ENGINE_LUA_.
* **STATES_ENGINE_DONT_REGENRATE_LUA_API** -- if enabled, vendors/tolua_AllStatesEngine.cpp will be used instead of generating new tolua_AllStatesEngine.cpp at each CMake run.
* **TOLUA_DEBUG** -- print tolua++ debug information, useful for debugging.
* **CMAKE_INSTALL_PREFIX** -- path to install StatesEngine SDK. _Used only when STATES_ENGINE_INSTALL_ equal to 1.