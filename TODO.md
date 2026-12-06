Dev TODO

## Already Solved (Don't Waste Time Redoing)
- [x] **Archive & `.def` Pipeline:** [EgoCore](https://github.com/eeeeeAeoN/EgoCore) handles plain-text def parsing (`ego_r.exe`), `FinalAlbion` WAD decompilation, and non-destructive mod loading.
- [x] **Lua Scripting Hook:** [Fable Script Extender (FSE)](https://github.com/eeeeeAeoN/EgoCore) is already integrated into EgoCore (`FSE\quests.lua`), giving us clean Lua hooks for quest states, triggers, and world flags without raw bytecode patching.
- [x] **Entity Spawning & Morphs:** [ermaccer's FableMenu](https://github.com/ermaccer/FableMenu) already mapped out the internal creature/object creation functions, player pointers (HP, Will, Gold, XP, coords), morph sliders, and world time control.
- [x] **MSVC 7.1 Decomp Symbols:** [BuffJesus's FableDecomp](https://github.com/BuffJesus/FableDecomp) has verified startup, rendering, and core engine signatures if we get stuck in Ghidra.
- [x] **Proof-of-Concept Reference:** [EgoMP](https://github.com/98thrxse/egomp


## Phase 1: Project Setup & EgoCore Integration
- [ ] **Dev Environment:** Set up EgoCore's unified debug build of `Fable.exe` (way easier to trace crashes)
- [ ] **Mod Folder Structure:** Package all custom `.def` overrides (custom puppet hero creature defs, etc) as a clean EgoCore mod folder instead of packing `.big` files.
- [ ] **ASI / DLL Entry Point:** Hook into the ASI Loader (`dinput8.dll`) alongside FSE so C++ module loads cleanly at startup without conflicting with FSE's hooks.

## Phase 2: Networking & ImGui Overlay
- [ ] **Transport Layer:** Drop in ENet or Steamworks Networking Sockets (UDP, reliable channel for state/anim/chat).
- [ ] **Host/Client Model:** Host runs authoritative world/AI state; peers connect via IP/port (keep a simple `.ini` config like EgoMP + a quick ImGui connect window).
- [ ] **DX9 ImGui Hook:** Hook `EndScene`/`Present` for a lightweight debug overlay, player list, and chat box. Make sure input capture blocks `Fable.exe` WndProc so typing in chat doesn't trigger flourishes or open the Guild Seal menu.

