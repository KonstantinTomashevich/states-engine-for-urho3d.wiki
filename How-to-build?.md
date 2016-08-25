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

**Warning: ** it's better to use Urho3D's shell scripts for building.
Cmake build variables.
```
STATES_ENGINE_INSTALL -- enable install target.
STATES_ENGINE_LIB_TYPE -- cmake library type, usually STATIC or SHARED.
STATES_ENGINE_ENABLE_TESTING -- do you want to build StatesEngine test?
STATES_ENGINE_ENABLE_ASSERTION -- enables assert macros, useful in debug.
```
Example:
```
sh cmake_codeblocks.sh build -DSTATES_ENGINE_LIB_TYPE=STATIC -DSTATES_ENGINE_ENABLE_TESTING=1 -DSTATES_ENGINE_ENABLE_ASSERTION=1 -DCMAKE_INSTALL_PREFIX=../SDK -DSTATES_ENGINE_INSTALL=1
```
**Step 3. Build.**
```
cd build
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