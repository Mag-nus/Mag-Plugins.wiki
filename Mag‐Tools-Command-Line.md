/mt logoff and /mt logout (same function) logs out via command  
/mt quit  
/mt exit (same as /mt quit)  
/mt client minimize
  
/mt send [enter,pause,space]  
/mt send cntrl+[C]  
/mt send [f4,f12]  
/mt send [del]  
/mt send msg [keys to press]  
/mt click [ok,yes,no]  
/mt click [X] [Y]  
/mt get xy (gets the current cursor x y coordinates)  
  
/mt face [degrees]  
/mt [s]jump[w,z,x,c] [milliseconds] (s - shift, w - forward key)  
/mt movement [movement_key] [milliseconds_to_hold_key]
  
/mt fellow create [name]  
/mt fellow [open,close,disband,quit]  
/mt fellow recruit [name]  
  
/mt cast[p] [#,name] [on [target]]  
  
/mt select[p] [item]  
/mt use[p] [item] [on [target]]  
/mt use [closestnpc,closestvendor,closestportal]  
/mt usei[p] [item] [on [target]] (limits search to inventory items only)  
/mt usel[p] [item] [on [target]] (limits search to landscape items only)  
/mt give[p] [item] to [target]  
/mt loot[p] [item]  
/mt drop[p] [item]  
  
/mt trade add[p] [item]  
/mt trade [accept,decline,reset,end]  
  
/mt vendor addbuy[p] [item] [count]  
/mt vendor addsell[p] [item]  
/mt vendor [buy,clearbuy,sell,clearsell]  
  
/ mt equip[p] [item]  
/ mt dequip[p] [item]  
  
/mt combatstate [magic,melee,missile,peace]  

/mt attack_melee [closest]
  
/mt autopack  
  
/mt dumpspells (writes to c:\mt spelldump.txt)  
  
/mt opt list  
/mt opt get [option]  
/mt opt set [option] [value]  
/mt opt remember [option]  
/mt opt restore [option]  
   
   
## Notes:
* p postfix on command indicates partial matching on [item] [and [target]]
* [on [target]] limits [item] to inventory only
* For all /mt click events:
  * When an Asherons Call client window performs these actions, it will semi-regain focus in a way that doesn't take your screen focus/cursor, but will return to normal focus CPU % even if you're using the FPS Manager of Mag-Tools. This is observable using windows task manager. Simply clicking the client and then off of the client again will kick back in the idle fps manager feature of mag-tools (or the default 10 fps that AC normally runs at when not focused).
   
   
## Examples:
/mt useip mote on mote  
/mt uselp key on door  
/mt usel Colloseum Key on Colosseum Chest  

/mt opt remember InventoryManagement.KeyRinger  
/mt opt set InventoryManagement.KeyRinger false  
/mt opt restore InventoryManagement.KeyRinger  