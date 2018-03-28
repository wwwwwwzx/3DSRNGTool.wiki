# Why and when do we need this?
Synchro, encounter slots, held item, hidden ability of horde and triggering battle are all determined by TinyMT (one of Pseudorandom Number Generators, which is also used for gen7 eggs). The IVs spread frames we found in the main window are determined by MT(Mersenne Twister, the Main RNG of gen6). They are both evolving in time. If we want to hit that desired frame, we have to align these two time-based RNG systems.

Note that these two system evolve independently so (1)Synchro will NOT affect the IVs spread of main RNG frames (2) We can hit every main RNG frames by adjusting the TinyMT.

# How does TinyMT Change?
- When player movement is freezed, the TinyMT will advance by your character's blink. (`blink(+2)`,`blink(+1)`)
- When player is free to move, another movement will advance the TinyMT in time: The character will stretch himself/herself inconsistently. (Predictable but not recommended, `Stretch`)
- When player is soaring in the sky, the tiny frame is advancing constantly. (`Soaring`)
- If you make turns at one position, TinyMT will advance by 1 or 3 frames(in grass).
- When scene changes, battle starts, Tiny will advance a lot.

# How to calibrate the timeline
Click the `Tiny Timeline Tool`(TTT) on the tool. Open X menu or talk to the portal ring/clouds to freeze the character stretch moves, pause your game.

![Imgur](http://i.imgur.com/HI9G0TF.png?1)

Put your Tiny seeds in the 4 boxes on the left. (If this tool is still connected to the console, double click the number label, `[3]` for example, the tool will fetch those seeds for you.)  

![Imgur](http://i.imgur.com/ocNW0Ki.png)

Click Select/Start button on your console until you see the tiny changes (Oops the character closed her eyes LOL)    
![Imgur](http://i.imgur.com/v1VP3Hb.png) => ![Imgur](http://i.imgur.com/qW8P1Et.png)  

Put your frame number before change (738398 in my case) in the first box below, also keep the tiny seeds before change as starting point , press `Create` on TTT. (You may not need the two rows of controls below in this case, keep them unchanged)  

Now you will see the TinyMT seeds will advance as TTT predicted.

Sometimes TinyMT will only advance by 1, that happens when character blink twice. Select `blink(+1)` to align the timeline.  
![Imgur](http://i.imgur.com/Um2Pc14.png) => ![Imgur](http://i.imgur.com/uFlo09N.png)  
![Imgur](http://i.imgur.com/ONcvosV.png)

Calibrating other kind of advancement is similar.

If you have multiple factors, calibrate them as what you see.

# Auto-Calibration Usage
- Make sure you disabled the PSS system. The proper lower screen should be like this:  
![](https://i.imgur.com/xtoP5Nq.png)
- Hold left key and use `One Click` function to set breakpoint with NTR debugger.