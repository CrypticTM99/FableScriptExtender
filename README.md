# Fable Script Extender (FSE)

A DLL-based script extender and Lua runtime for **Fable: The Lost Chapters** (*Steam x86 executable*). FSE injects a full Lua environment directly into the game engine, allowing modders to write custom quests, dynamic world events, entity behaviors, and game logic without wrestling with legacy compiled C++ script limitations.

> **Compatibility Notice:** Currently targets the **Steam version** of `Fable.exe` (hardcoded hook at `0xCDB355`). GOG/retail disk builds are not supported out of the box without offset updates.

---

## Features & Architecture

### 1. Engine Injection & Custom Allocators
* **Hook Entry (`dllmain.cpp`):** Installs a `JMP` hook at `0xCDB355` during the game's native script registration phase to trigger `InjectCustomScripts`.
* **Native Memory Integration:** Registers custom allocators (`g_questAllocatorPool` and `g_entityAllocatorPool`) backed by `Game_malloc`, tricking the engine into instantiating FSE's Lua-backed script hosts inside Fable's own memory pool.
* **VTable & RefCount Safety:** Reconstructs internal VTables (`g_pCScriptThingVTable`, etc.) and wraps `CScriptThing` pointers in `std::shared_ptr` with custom deleters tied to Fable's internal `RefCount` system to prevent dangling pointer crashes on map/quest unloads.

### 2. Isolated Lua Runtime (Sol2)
* Managed by the `LuaManager` singleton using **Sol2**.
* Enforces **state isolation**—each scripted entity and quest runs in its own sandboxed Lua state so global variable collisions don't break unrelated quests.
* Reads `quests.lua` at startup to map internal Game Script IDs and Entity Definitions to external `.lua` files (`g_questDefinitions`).

### 3. Hybrid Host Proxies
* **`LuaQuestHost`:** Replaces native quest hosts, initializes a `LuaQuestState` interface, and drives the quest's `Main` loop.
* **`LuaEntityHost`:** Attaches directly to individual `CScriptThing` instances (NPCs/objects) and binds the `this` context to that specific entity.

### 4. Frame-Yielding & Blocking Support
Fable runs on a cooperative, frame-based script execution model. FSE bridges linear Lua scripts with asynchronous engine tasks via `CScriptGameResourceObjectScriptedThingBase`:
* Calling blocking helpers (e.g., `SpeakAndWait`, `MoveToPosition` with wait flags) enters a yield loop polling `IsPerformingScriptTask` while calling `NewScriptFrame_API`.
* Scripts pause cleanly until the in-game action finishes without locking up the main render thread.

---

## Exposed Lua API Highlights

### Global & World API (`LuaQuestState`)
Wraps `CWorld`, `CThingManager`, `CHero`, and global state tables:
* **World & Environment:** `SetTimeOfDay`, `TransitionToTheme`, `CreateCreature`, `CreateObject`
* **Hero Manipulation:** `GiveHeroGold`, `GiveHeroExperience`, `SetHeroAge`, `GiveHeroRenownPoints`
* **UI & Cutscenes:** `ShowMessage`, `PlayCutscene`, `StartMovieSequence`, `FadeScreenOut`
* **Flags & Quest Control:** `SetGlobalBool`, `GetGlobalInt`, `IsQuestActive`, `FailAllActiveQuests`

### Entity API (`LuaEntityAPI` via `this`)
Context-aware methods for controlling scripted NPCs and interactive objects:
* **Movement & AI:** `MoveToPosition`, `FollowThing`
* **Combat & Animation:** `PlayAnimation`, `PlayCombatAnimation`, `UnsheatheWeapons`, `FireProjectileWeaponAtTarget`
* **Interactions & Events:** `Speak`, `SpeakAndWait`, `Converse`, `OpenChest`, `MsgIsHitByHero`

---

## Installation & Setup

1. Ensure you are running the **Steam release** of *Fable: The Lost Chapters*.
2. Place an ASI loader (such as **Ultimate ASI Loader** renamed to `dinput8.dll`) in your root Fable installation directory (`...\Fable The Lost Chapters\`).
3. Copy the compiled `FableScriptExtender.dll` (or `.asi`) and the `FableLUAScripts/` directory into your game folder.
4. Register your custom scripts inside `FableLUAScripts/quests.lua`.

---

## Building from Source

1. Open `FableScriptExtender.sln` in **Visual Studio** (configured for **x86 / Win32** builds—do not build as x64).
2. Ensure the included `Lua` and `Vendor` (Sol2) include paths are intact.
3. Build in `Release | Win32` (or `Debug | Win32` if attaching a debugger to `Fable.exe`).

---

## Credits & Acknowledgements
* Forked from [eeeeeAeoN/FableScriptExtender](https://github.com).
* Built with [Sol2](https://github.com) and Lua.

Added Dec 5th 2026
This fork is maintained by CrypticTM99
