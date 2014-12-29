## Core
* **LuaJIT-1.1.8**  

## Visual
* **sun direction fix**   
* **skybox stretch fix**  

## Scripts

#### Callbacks:  
* `key_press(int key)`  
* `key_release(int key)` - disabled in build_config_defines.h. Only enable if needed  
* `key_hold(int key)` - disabled in build_config_defines.h. Only enable if needed  
* `mouse_move(int x, int y)` - disabled in build_config_defines.h. Only enable if needed  
* `mouse_wheel(int direction)` - direction is 120 for wheel up and -120 for wheel down
* `item_to_ruck(gameobject obj)` - also fires at new game and level changes  
* `item_to_slot(gameobject obj)` - also fires at new game and level changes  
* `item_to_belt(gameobject obj)` - also fires at new game and level changes
* `hit(obj, amount, local_direction, who, bone_index)` - **actor** hit callback  

#### Functions:
* `log1(string msg)` - write msg to log
* `flush()` - write log file to disk

#### Libraries:
* `debug` - LUA standard debug library. Start program with -dbg key  

## Engine Tweaks
* **first person death camera** - can be turned of in build_config_defines.h  
* **"cannot find rank for" fix**   
* **"Error in stalker with visual" fix**

## Console Commands
* **fov** - set camera FOV
* **hud_fov** - set HUD FOV  
* **g_god** - Start program with -dbg key  
* **g_unlimitedammo** - Start program with -dbg key   
* **jump_to_level** - Start program with -dbg key  
* **run_script** - execute script. Start program with -dbg key   
* **run_string** - execute LUA code. Start program with -dbg key  
* **time_factor** - Start program with -dbg key  
* **ph_gravity** - control gravity. Start program with -dbg key 

## Program Start Keys  
* **-skiplogo** - skip NVIDIA and ATI videos  
* **-dbg** - enable debug features (can be used in release to help debugging)   