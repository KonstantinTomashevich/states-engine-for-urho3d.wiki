## Quick overview
With StatesEngine you can create StateObjects and add them to states. For example you have 3 game states: Menu, Options and GameState. You can create this states using StateObjects. For example:

**Menu**
* MenuUI -- StateObject.
* MenuUIEventsListener -- can be StateObject or part of MenuUI.

**Options**
* OptionsUI -- StateObject.
* OptionsUIEventsListener -- can be StateObject or part of OptionsUI.
* Options will be stored to special global subsystem.

**Game**
* GameUI -- StateObject.
* GameUIEventsListener -- can be StateObject or part of GameUI.
* Map -- StateObject that inherits StateObjectsManager or implement StateObjectsHub.
* MapObjects -- StateObjects, will be added to Map.
* GameEventsListener -- StateObject, listens all internal game events (not UI events).

## StateObject lifecycle.