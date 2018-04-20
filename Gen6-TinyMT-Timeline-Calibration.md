# Why and when do we need this?
Synchro, encounter slots, held item, hidden ability of horde and triggering battle are all determined by TinyMT (one of Pseudorandom Number Generators, which is also used for gen7 eggs). The IVs spread frames we found in the main window are determined by MT(Mersenne Twister, the Main RNG of gen6). They are both evolving in time. If we want to hit that desired frame, we have to align these two time-based RNG systems.

Note that these two system evolve independently so
1. Synchro will NOT affect the IVs spread of main RNG frames 
2. We can hit **EVERY** main RNG frames with successful synchronize by adjusting the TinyMT.

# How does TinyMT Change?
- When your character's movement is freezed (X menu is opened), the TinyMT will get called by your character's blink: `blink(+2)`,`blink(+1)`
- When your character is free to move and being idle for a while, another movement will advance the RNG: The character will stretch himself/herself inconsistently: `Fidget`
- When your are soaring in the sky, the tiny frame is advancing constantly: `Soaring`
- If you make turns on the map, TinyMT will advance by 1 or 3 frames (in grass).
- In some cases, when a new event is triggered, such as battling with legends, the memories of party Pokemon will advance frames. See details [here](https://github.com/wwwwwwzx/3DSRNGTool/blob/master/Data/Memories.md)

# How to calibrate the timeline
Click the `Tiny Timeline Tool`(TTT) on the tool. Open X menu or talk to the portal ring/clouds to freeze the character's movement, pause your game.

![Imgur](https://i.imgur.com/KmiI9Z1.png)

Put your Tiny seeds in the 4 boxes on the left. 
- If this tool is connected to the console, double click the number label, `[3]` for example, the tool will fetch those seeds for you.
- If you have used `One Click` function for initial seed, breakpoints were set up for auto-calibration, you can hit the `Calibrate` and let the tool does the whole job for you.

![Imgur](https://i.imgur.com/HRUJ03P.png)

Click Select/Start on your console until you see the tiny seeds change (Oops the character closed her eyes LOL)    
![Imgur](http://i.imgur.com/v1VP3Hb.png) => ![Imgur](http://i.imgur.com/qW8P1Et.png)  

Put your frame number **BEFORE** change (738398 in my case) in the first box of `Main RNG Frame`. **DO NOT** change tiny seeds, i.e keep the original seeds before change. Press `Create` on TTT. 

Now you will see the TinyMT seeds will advance as TTT predicted.

Sometimes TinyMT will only advance by 1, that happens when character blink twice. Select `blink(+1)` to align the timeline.  
![Imgur](https://i.imgur.com/Um2Pc14.png) => ![Imgur](https://i.imgur.com/uFlo09N.png)  
![Imgur](https://i.imgur.com/89dmZLo.png)

In the most case, there is only one advance type. You may not need the 3 extra rows of controls below, keep them disabled. If you are at a situation where there are multiple advance types like npc blinks, calibrate them as what you see. i.e. Locate all Main RNG Frames that will advance Tiny frames but are not being predicted by the TTT.

# Auto-Calibration Usage
- Make sure you disabled the PSS system. The proper lower screen should be like this:  
![](https://i.imgur.com/xtoP5Nq.png)
- Hold left key and use `One Click` function to set breakpoints with NTR debugger.
- Choose the proper `Method`, and hit `Calibrate`.