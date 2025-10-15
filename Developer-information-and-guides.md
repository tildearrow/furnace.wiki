__initial notes__:
- this page is a work in progress!
- the guides assume you are familiar with C++, have an environment set up and can compile furnace from source
- the guides are (currently) written by one person, with minimal proof-checking
# guides
## Adding a UI window


<details><summary>expand...</summary>
Files to modify:

- `CMakeLists.txt`
- `src/gui/doAction.cpp`
- `src/gui/gui.cpp`
- `src/gui/gui.h`
- `src/gui/guiConst.cpp`


***
1. create a C++ source file in `src/gui/` for your window (e.g. `src/gui/myWindow.cpp`)
2. add that file to the CMakeLists (starting from line 889, in alphabetical order with the other windows)
```patch
...
src/gui/mixer.cpp
src/gui/midiMap.cpp
+ src/gui/myWindow.cpp
src/gui/newSong.cpp
...
```
3. in `src/gui/gui.h`:  
    1. add an entry for your window in the `FurnaceGUIWindows` enum (at the end, before `GUI_WINDOW_SPOILER`)

    ```patch
    ...
      GUI_WINDOW_CS_PLAYER,
      GUI_WINDOW_USER_PRESETS,
    + GUI_WINDOW_MY_WINDOW,
      GUI_WINDOW_SPOILER
    };
    ...
    ```

    2. add an entry for your window in the `FurnaceGUIActions` enum (last `GUI_ACTION_WINDOW_*`, before `GUI_ACTION_COLLAPSE_WINDOW`)

    ```patch
    ...
      GUI_ACTION_WINDOW_CS_PLAYER,
      GUI_ACTION_WINDOW_USER_PRESETS,
    + GUI_ACTION_WINDOW_MY_WINDOW,
    
      GUI_ACTION_COLLAPSE_WINDOW,
    ...
    ```
    3. add a boolean for the window open state in the `FuranceGUI` class (last `*Open`)
    ```patch
    ...
      bool subSongsOpen, findOpen, spoilerOpen, patManagerOpen, sysManagerOpen, clockOpen, speedOpen;
    - bool groovesOpen, xyOscOpen, memoryOpen, csPlayerOpen, cvOpen, userPresetsOpen;
    + bool groovesOpen, xyOscOpen, memoryOpen, csPlayerOpen, cvOpen, userPresetsOpen, myWindowOpen;
    ...
    ```
    4. add the function declaration for drawing your window in the `FurnaceGUI` class (last `void draw*()`, before `void drawSystemChannelInfo(const DivSysDef* whichDef);`)
    ```patch
    ...
      void drawXYOsc();
      void drawUserPresets();
    + void drawMyWindow();
      void drawSystemChannelInfo(const DivSysDef* whichDef);
    ...
    ```
4. in `src/gui/doAction.cpp`:  
    1. add the case for your window's action in the switch in the `doAction(int what)` function (last `case GUI_ACTION_WINDOW_*`, before `case GUI_ACTION_COLLAPSE_WINDOW`)
    ```patch
    ...
        case GUI_ACTION_WINDOW_USER_PRESETS:
          nextWindow=GUI_WINDOW_USER_PRESETS;
          break;
    +   case GUI_ACTION_WINDOW_MY_WINDOW:
    +     nextWindow=GUI_WINDOW_MY_WINDOW;
    +     break;
        
        case GUI_ACTION_COLLAPSE_WINDOW:
    ...
    ```
    2. add the case for the action of closing your window in the same function **but** in the nested switch for the `GUI_ACTION_CLOSE_WINDOW` case (last `case GUI_WINDOW_*`, before `default:`)
    ```patch
    ...
        case GUI_ACTION_CLOSE_WINDOW:
          switch (curWindow) {
    ...
            case GUI_WINDOW_USER_PRESETS:
              userPresetsOpen=false;
              break;
    +       case GUI_WINDOW_MY_WINDOW:
    +         myWindowOpen=false;
    +         break;
            default:
    ...
    ```
5. in `src/gui/guiConst.cpp`:
    1. add the action definition for your window in the `guiAction[GUI_ACTION_MAX]` array (last `D("WINDOW_*`, before `D("COLLAPSE_WINDOW...`)
    ```patch
    ...
      D("WINDOW_USER_PRESETS", _N("User Presets"), 0),
    + D("WINDOW_MY_WINDOW", _N("My Window"), 0),
    
      D("COLLAPSE_WINDOW", _N("Collapse/expand current window"), 0),
    ...
    ```
    __note__:
      - the last parameter of the `D()` macro defines the default keyboard bind for the window. its an integer in the `MODIFIER_KEY|REGUALR_KEY` format, where `MODIFIER_KEY` is a `FURKMOD_*` macro and `REGULAR_KEY` is an enumerator from `SDL_KeyCode`.
            for example - <kbd>Ctrl</kbd>+<kbd>Z</kbd> is `FURKMOD_CMD|SDL_z`.
6. in `src/gui/gui.cpp`:  
    1. declare your window's metric in the `loop()` function (last `DECLARE_METRIC(*)`, before `DECLARE_METRIC(popup)`)
    ```patch
    ...
      DECLARE_METRIC(userPresets)
    + DECLARE_METRIC(myWindow)
      DECLARE_METRIC(popup)
    ...
    ```
    2. add the `IMPORT_CLOSE` for your window <!--CHANGE THIS--> in the `if (pendingLayoutImportStep==0) {` statement (last `IMPORT_CLOSE(*)`)
    ```patch
    ...
            IMPORT_CLOSE(csPlayerOpen);
            IMPORT_CLOSE(userPresetsOpen);
    +       IMPORT_CLOSE(myWindowOpen);
          } else if (pendingLayoutImportStep==1) {
    ...
    ```
    3. add the menu item for your window  
      __notes__:
          - depending on the type of your window, this may be optional, even unnecessary  
          - the location of the menu item also may depend on your window type. for this guide the entry is added at the end, in the "window"         menu, not belonging to any category)
    ```patch
    ...
            if (ImGui::MenuItem(_("piano/input pad"),BIND_FOR(GUI_ACTION_WINDOW_PIANO),pianoOpen)) pianoOpen=!pianoOpen;
    +       if (ImGui::MenuItem(_("my window"),BIND_FOR(GUI_ACTION_MY_WINDOW),myWindowOpen)) myWindowOpen=!myWindowOpen;
            if (spoilerOpen) if (ImGui::MenuItem(_("spoiler"),NULL,spoilerOpen)) spoilerOpen=!spoilerOpen;
    ...
    ```
    4. add the metric measurement macros for your window (last `MEASURE(*)`)  
      __note for mobile ui__:
          - if your window belongs to a scene, the `MEASURE(...)` statement should be inside the case for that scene. for this guide, it does not
    ```patch
    ...
        if (mobileUI) {
    ...
          MEASURE(userPresets,drawUserPresets());
          MEASURE(patManager,drawPatManager());
    +     MEASURE(myWindow,drawMyWindow());
    ...
    ```

    ```patch
    ...
        } else {
    ...
          MEASURE(effectList,drawEffectList());
          MEASURE(userPresets,drawUserPresets());
    +     MEASURE(myWindow,drawMyWindow());
    ...
    ```
    5. get the state of your window from the config (last `*Open=e->getConfBool("*Open",false);`
    ```patch
    ...
      spoilerOpen=e->getConfBool("spoilerOpen",false);
      userPresetsOpen=e->getConfBool("userPresetsOpen",false);
    + myWindowOpen=e->getConfBool("myWindowOpen",false);
    ...
    ```
    6. set the state of your window in the config (last `conf.set("*Open",*Open);`)
    ```patch
    ...
      conf.set("spoilerOpen",spoilerOpen);
      conf.set("userPresetsOpen",userPresetsOpen);
    + conf.set("myWindowOpen",myWindowOpen);
    ...
    ```
    7. initialize the bool for your window state in the class constructor (last `*Open(...)`)
    ```patch
    ...
      cvOpen(false),
      userPresetsOpen(false),
    + myWindowOpen(false),
    ...
    ```
7. in `src/gui/myWindow.cpp`:  
    1. add this template code for a generic Furnace window
    ```c++
    /**
     * Furnace Tracker - multi-system chiptune tracker
     * Copyright (C) 2021-2025 tildearrow and contributors
     *
     * This program is free software; you can redistribute it and/or modify
     * it under the terms of the GNU General Public License as published by
     * the Free Software Foundation; either version 2 of the License, or
     * (at your option) any later version.
     *
     * This program is distributed in the hope that it will be useful,
     * but WITHOUT ANY WARRANTY; without even the implied warranty of
     * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
     * GNU General Public License for more details.
     *
     * You should have received a copy of the GNU General Public License along
     * with this program; if not, write to the Free Software Foundation, Inc.,
     * 51 Franklin Street, Fifth Floor, Boston, MA 02110-1301 USA.
     */
    
    #include "gui.h"
    
    void FurnaceGUI::drawMyWindow() {
      if (nextWindow==GUI_WINDOW_MY_WINDOW) {
        myWindowOpen=true;
        ImGui::SetNextWindowFocus();
        nextWindow=GUI_WINDOW_NOTHING;
      }
      if (!myWindowOpen) return;
      if (ImGui::Begin("My Window",&myWindowOpen,globalWinFlags,_("My Window"))) {
        // your window code here
      }
      if (ImGui::IsWindowFocused(ImGuiFocusedFlags_ChildWindows)) curWindow=GUI_WINDOW_MY_WINDOW;
      ImGui::End();
    }
    ```
    2. modify it to add your stuff!
</details>

## Adding a system effect


<details><summary>expand...</summary>

Files to modify:
- `src/engine/dispatch.h`
- `src/engine/playback.cpp`
- `src/engine/sysDef.h`
- `src/gui/guiConst.cpp`
- the engine platform file(s) for the chip(s) the effect applies to


***
1. in `src/engine/dispatch.h`, add the dispatch command for the effect in the `DivDispatchCmds` enum (last `DIV_CMD_*`, before `DIV_CMD_MAX`)
```patch
...
  DIV_CMD_FM_FMS2,
  DIV_CMD_FM_AMS2,
+
+ DIV_CMD_MY_EFFECT,

  DIV_CMD_MAX
...
```
2. in `src/engine/playback.cpp`, add the name of the new dispatch command in the `cmdName` array
```patch
...
  "FM_FMS2",
  "FM_AMS2",
+
+ "MY_EFFECT"
};
...
```
3. pick an appropriate effect number (TODO: elaborate?)
4. in `src/engine/sysDef.h`, add the effect handler map in the system definition(s) of the chip(s).

    an effect handler map is defined as `std::unordered_map<unsigned char,const EffectHandler> EffectHandlerMap`

    e.g. `{0x10, {DIV_CMD_MY_EFFECT, "10xx: does my effect"}}`

    __note__:
      - if the chip has many effects which are shared with many other chps, the vector of the handler maps may be defined externally (e.g. `fmOPNPostEffectHandlerMap`)


    a typical effects definition in a system definition may look like
```patch
...
    {
+     {0x10, {DIV_CMD_MY_EFFECT, "10xx: does my effect"}},
    }
...
```
5. in the dispatch platform code of the chip(s), in the `dispatch(DivCommand c)` function, add the case for the effect's command.

    this really depends on the chip, and the effect.

    a typical case may look like:
```patch
...
    case DIV_CMD_MACRO_ON:
      chan[c.chan].std.mask(c.value,false);
      break;
+   case DIV_CMD_MY_EFFECT:
+     chan[c.chan].myParameter=c.value;
+     // extra command handling code here...
+     break;
    default:
      break;
...
```
6. if the effect has an undesired color, in `src/gui/guiConst.cpp`,  change it in the `fxColors` array

    this step may not be necessary, as some effect number ranges have valid colors <!--TODO: reword-->
</details>

## Adding a new chip


<details><summary>expand...</summary>

note: **this guide will not teach you how to write an emulator**

Files to modify:

- `CMakeLists.txt`
- `src/engine/dispatch.cpp`
- `src/engine/dispatchContainer.cpp`
- `src/engine/song.h`
- `src/engine/sysDef.cpp`
- `src/gui/guiConst.cpp`
- `src/gui/presets.cpp`
- (optional) `src/gui/sysConf.cpp`
- (optional) `src/gui/sysMiscInfo.cpp`

***

<!--
1. add the emulator code of the chip in `src/engine/plaform/sound`. if you wish to add it as a submodule, add it in `extern/`.
2. add the dispatch source file for the chip in `src/engine/platform` (for this guide: `src/engine/platfrom/myChip.cpp`)
3. in `CMakeLists.txt`:
    1. TODO: FINISH
-->
1. Add the source code for your sound chip's emulation in `src/engine/platform/sound/` for your sound chip. If it's meant to be a folder, add the original folder with the source code.
2. The easiest way of making a DivDispatch is to copy `src/engine/platform/pce.cpp` and rename the duplicate to something like `namehere.cpp`. Rename the duplicated `DivPlatformPCE` to something different that starts with `DivPlatform`.
3. Update `src/ending/song.h` to add the chip name as starting with `DIV_SYSTEM_`.
4. Update `src/engine/dispatch.cpp` to support the new chip and create the instance of the new DivDispatch when used.
5. Update `src/engine/sysDef.cpp` to define the new chip, its channels, effects, and description.
6. Update `src/gui/guiConst.cpp` to add the new chip to the list, and update `src/gui/presets.cpp` as well.
</details>