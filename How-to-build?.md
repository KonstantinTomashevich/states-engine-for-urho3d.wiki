**Requirments.**
* Git.
* CMake.
* Urho3D SDK.

**Step 1. Clone repo and go to repo directory.**
```
git clone https://github.com/KonstantinTomashevich/states-engine-for-urho3d.git
cd states-engine-for-urho3d
```
**Step 2. Run cmake. Don't forget to set URHO3D_HOME environment variable and to set CMAKE_INSTALL_PREFIX.**

**CMake build variables**: [wiki page.](https://github.com/KonstantinTomashevich/states-engine-for-urho3d/wiki/CMake-build-variables)

**Warning:** Lua bindings don't work with **shared** Urho3D libraries.

Example:
```
mkdir build
cd build
cmake .. -DSTATES_ENGINE_LIB_TYPE=STATIC -DSTATES_ENGINE_ENABLE_TESTING=1 -DSTATES_ENGINE_ENABLE_ASSERTION=1 -DCMAKE_INSTALL_PREFIX=../SDK -DSTATES_ENGINE_INSTALL=1 -DSTATES_ENGINE_LUA=1 -DTOLUA_DEBUG=1
```
**Step 3. Build.**
```
make
```
**Step 4. Run test.**
```
make test
```
**Step 5. Generate SDK.**
```
make install
```
**It's all! Now you ready to [integrate StatesEngine to your project!](https://github.com/KonstantinTomashevich/states-engine-for-urho3d/wiki/How-to-integrate%3F)**