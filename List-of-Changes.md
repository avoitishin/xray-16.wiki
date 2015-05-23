## Core
* **LuaJIT-1.1.8** or   
* **LuaJIT-2+** - see build instructions on how to install and build  
* **Spawn Antifreeze** - less lags when large number of objects switch online. Credits to [alpet](https://github.com/alpet83/) who originally implemented this for SOC. Can be enabled/disabled with `SPAWN_ANTIFREEZE` build define.
* **ECO Render** - restrict FPS in main menu and videos to prevent video card overheating. Credits to [alpet](https://github.com/alpet83/) who originally implemented this for SOC. Can be enabled/disabled with `ECO_RENDER` build define.
* **VSync Fix** - functional R3 and R4 vsync by [avbaula](https://github.com/avbaula)

## Visual
* **sun direction fix** - corrects sun movement direction (East to West)  
* **sun config** - restores ability to control sun movement from configs (see Atmosfear for examples)     
* **skybox stretch fix**
* `r__actor_shadow` - actor shadow on/off.    
* `r__detail_radius` - set detail draw radius (credits to **KD**)  
* `r__detail_density` - expanded range of values to allow denser detail  
* `r2_sun_near` - upper value increased to 150  
* `r__geometry_lod` - upper value increased to 3.0   
* **tree amplitude** - tree sway amount according to wind speed (aka LA). For best visuals, set `tree_amplitude_intensity`, `wind_direction`, and `wind_velocity` parameters for each weather config. Can be completely disabled with `TREE_WIND_EFFECT` define.   

## Scripts

#### Callbacks:  
* `key_press(int key)`  
* `key_release(int key)` - disabled in build_config_defines.h. Only enable if needed  
* `key_hold(int key)` - disabled in build_config_defines.h. Only enable if needed  
* `mouse_move(int x, int y)` - disabled in build_config_defines.h. Only enable if needed  
* `mouse_wheel(int direction)` - direction is 120 for wheel up and -120 for wheel down
* `item_to_ruck(gameobject obj)` - also fires at new game and level changes. TODO: prevent firing on new game and level changes?   
* `item_to_slot(gameobject obj)` - also fires at new game and level changes. TODO: prevent firing on new game and level changes?  
* `item_to_belt(gameobject obj)` - also fires at new game and level changes. TODO: prevent firing on new game and level changes?
* `hit(obj, amount, local_direction, who, bone_index)` - **actor** hit callback. TODO: don't send 0 power hits  
* `actor_before_death(whoID)` - allow scripts to process actor condition and prevent actor's death or kill him if desired. **IMPORTANT**: if you wish to kill actor you need to call `db.actor:kill(db.actor, true)` in `actor_before_death` callback, to ensure all objects are properly destroyed. Can also be used as proper Godmode instead of intercepting hits.    

#### Functions:
**global** namespace  
* `log(string)` - write to log  
* `flush()` - write log file to disk
* `error_log(string)` - will: write string to log, print callstack, and crash the game  
* `print_stack()` - log callstack  
* `CScriptIniFile reload_system_ini()` - reload system ini from scripts  

**level** namespace  
* `CScriptGameObject get_target_obj()` - get the target game_object at crosshair  
* `float get_target_dist()` - get distance to the object at crosshair  
* `void send(NET_Packet& P, bool bReliable = 0, bool bSequential = 1, bool bHighPriority = 0, bool bSendImmediately = 0)` - allow the ability to send netpacket (event) to level (for example: can be used for script level changers). This is very powerful event system used by the engine so please know what you are doing before using, most of the time same results can be achieved by other means.     
* `spawn_item(section, position, level_vertex_id, parent_id, bool return_item)` - can spawn entities like bolts, phantoms, ammo, etc. which normally crash when using `alife():create()`    

**alife_simulator** class
* `void teleport_object(id, game_vertex_id, level_vertex_id, position)` - teleport object; even to a new level. Can not be used to teleport actor  

**net_packet** class  
* `u32 r_begin()` - Works properly now and no longer necessary to use r_seek(2) as a workaround

**game_object** class  
test functions for the game_object class. (eg: `obj:is_stalker()` )
* `bool is_actor()`
* `bool is_ammo()`
* `bool is_anomaly()`
* `bool is_antirad()`
* `bool is_artefact()`
* `bool is_bottle_item()`
* `bool is_custom_monster()`
* `bool is_entity_alive()`
* `bool is_explosive()`
* `bool is_food_item()`
* `bool is_game_object()`
* `bool is_grenade()`
* `bool is_grenade_launcher()`
* `bool is_helicopter()`
* `bool is_hud_item()`
* `bool is_inventory_box()`
* `bool is_inventory_item()`
* `bool is_inventory_owner()`
* `bool is_medkit()`
* `bool is_missle()`
* `bool is_monster()`
* `bool is_outfit()`
* `bool is_physics_shell_holder()`
* `bool is_projector()`
* `bool is_scope()`
* `bool is_script_zone()`
* `bool is_silencer()`
* `bool is_space_restrictor()`
* `bool is_stalker()`
* `bool is_torch()`
* `bool is_trader()`
* `bool is_weapon()`
* `bool is_weapon_gl()`
* `bool is_weapon_magazined()`  
* `set_health_ex(float)` - directly set entity's health instead of going through health property which operates on delta  

**ini_file** class  
* `ini_file(string,bool bReadOnly = true)` -Exposed bReadOnly flag to allow writing
* `remove_line(section,line)`  - Remove a line
* `save_as(filename)`          - Saves ini as filename string
* `save_at_end(bool)`       - Whether file should be saved when deconstructed
* `section_count()`            - Returns the number of existing sections
* `set_override_names(bool)` - Allow overwriting of existing data
* `w_bool(section,line,variable,comment)`
* `w_color(section,line,variable,comment)`
* `w_fcolor(section,line,variable,comment)`
* `w_float(section,line,variable,comment)`
* `w_fvector2(section,line,variable,comment)`
* `w_fvector3(section,line,variable,comment)`
* `w_fvector4(section,line,variable,comment)`
* `w_s8(section,line,variable,comment)`
* `w_s16(section,line,variable,comment)`
* `w_s32(section,line,variable,comment)`
* `w_s64(section,line,variable,comment)`
* `w_string(section,line,variable,comment)`
* `w_u8(section,line,variable,comment)`
* `w_u16(section,line,variable,comment)`
* `w_u32(section,line,variable,comment)`
* `w_u64(section,line,variable,comment)`

#### LUA Libraries and Extensions:
* `debug` - LUA standard debug library. Start program with -dbg key. On by default with LuaJit 2+   
* `lfs` - [lua file system](http://keplerproject.github.io/luafilesystem/) (add `require("lua_extensions")` in your scripts)  
* `marshal` - [lua marshal](https://github.com/richardhundt/lua-marshal) serialization library (add `require("lua_extensions") local marshal = require("marshal")`)    

**string** library extensions (by RVP)

* `trim` - trim whitespaces on both sides  
* `trim_r` - trim whitespaces on right  
* `trim_l` - trim whitespaces on left  
* `trim_w` - first word from a string

**math** library extensions (by RVP). Not needed with LuaJit 2+    

* `random` - better random number generator  
* `randomseed` - seeder for above  

**table** library extensions (by RVP)  

* `keys` - return table keys array   
* `values` - return table values array  
* `size` - table size (for both array and dictionary)  
* `random` - get random value from table  

**bit** library (by RVP). Not needed with LuaJit 2+  

* `tobit` - bit to bit  
* `tohex` - bit to hex  
* `bnot` - bit not  
* `band` - bit and  
* `bor` - bit or  
* `bxor` - bit bxor  
* `lshift` - bit left shift  
* `rshift` - bit right shift     
* `rol` - bit ROL  
* `ror` - bit ROR   

## Engine Tweaks
* First person death camera   
* Restored collision with dead bodies     
* Fix for _"cannot find rank for..."_ crash  
* Fix for _"Error in stalker with visual"_ crash    
* Condition check to see if member is visible_now before transferring enemy through `CAI_Stalker::process_enemies` to prevent omniscient detection  
* Support for `rpm_mode_2` and `cycle_down` variables for weapon configs; used to emulate Abakan/AN-94's 1800 rpm two-shot burst and the cycle down to 600 RPM  
* new weapon classes (`WeaponCustomAuto` and `WeaponRevolver`)  
* new (_optional_) weapon animations (`anm_idle_moving_crouch`, `anm_reload_empty`, `anm_reload_empty_w_gl`, `anm_idle_moving_crouch_g`, `anm_idle_moving_crouch_w_gl`, `anm_reload_misfire_w_gl`, `anm_reload_misfire`)
* new (_optional_) weapon sounds (`snd_reload_empty`, `snd_reload_misfire`)
* re-enabled `zoom_dof`, `reload_dof`
* added `reload_empty_dof` (set in weapon config file, just like `zoom_dof`)
* added ability to define `phantom_section` in configs for psy_dog to allow the possibility to spawn sections other than `phantom_psy_dog`  


## Console Commands
* **fov** - set camera FOV
* **g_god** - Start program with -dbg key
* **g_unlimitedammo** - Start program with -dbg key
* **hud_fov** - set HUD FOV
* **jump_to_level** - Start program with -dbg key
* **ph_gravity** - control gravity. Start program with -dbg key 
* **run_script** - execute script. Start program with -dbg key
* **run_string** - execute LUA code. Start program with -dbg key
* **time_factor** - Start program with -dbg key

## Program Start Keys
* **-dbg** - enable debug features (can be used in release to help debugging)
* **-dbgact** - enable logging for stalker actions (planner)    
* **-skiplogo** - skip NVIDIA and ATI videos  