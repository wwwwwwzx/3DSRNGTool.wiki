Pokémon in Friend's Safari will have a chance of having their Hidden Ability if you and your FC friend have been on the PSS at the same time. And 3rd slot will be unlocked if your friend have been entered the Hall of Fame.  

The shiny rate of Pokemon in the Friend Safari is around ~5/4096 without Shiny Charm (4 additional PID reroll) and ~7/4096 with Shiny Charm. **Bulbapedia wrong again.**

Now RNGing in XY Friend Safari is feasible. It's tricky but stable. This is the guide mainly for perfect Ditto. You  can RNG other Pokemon with the same mindset. All the following mechanics and method are discovered by myself(@wwwwwwzx), @Real96 helped me test this method. If you have a better way to adjust the timeline, please let me know. And I assume **no responsibility** if you don't get your frame. 

Here is the first HA shiny 6IVs Ditto in gen6.  

![Imgur](http://i.imgur.com/iNeBEWz.png)

## Requirements

- 3DSRNGTool（v0.9.0 or above, [nightly build](https://ci.appveyor.com/project/wwwwwwzx/3dsrngtool/branch/master/artifacts)）and PokeCalcNTR(G6)
- A copy of X or Y with Ditto slot unlocked Friend Safari
- Disable PSS communication
- Pokemon with Synchronize Ability as your party leader
- Pokemon that can help you catch the Ditto with _**Imposter**_
- Patience and luck for initial seed

- **Note**: Get some practice before you start a real run.

## Overview
1) Get a proper initial seed.
2) Consume tons of frames during battle.
3) Calibrate and adjust your Tiny Timeline until you can trigger the right encounter at that frame.
4) Let the game follow the timeline and hit the frame.

## Soft reset for a feasible initial seed

Use `Friend Safari` Method in `Wild RNG` tab. Change `# of perfect IVs` in `filters` to 6. Choose your `Frame Range` you can wait.  

Don't worry about the nature and encounter slot because every frame is hittable, we will do it later.  

Keep soft-resetting until you get a good seed. (I know it's annoying to SR with NTR)  

## Calibrate and Adjust the TinyMT timeline using TTT

### Why we need this?
Synchro, encounter slots, held item and triggering battle are all determined by TinyMT (one of Pseudorandom Number Generators, which is also used for gen7 eggs). The IVs spread frames we found in the main window are determined by MT. They are both evolving in time. If we want to hit that desired frame, we have to align these two time-based RNG systems.

For example, if you make a turn at the tiny frame in the following picture. (Hold D-pad in the direction you are not looking at and press A), you will **surely trigger** the encounter of Pokemon in encounter **slot 3** with **synchroed** nature. This tiny frame will exist between main RNG frame 867164 and 867384 shown in the PokeCalcNTR. 
![Imgur](http://i.imgur.com/e1rnVhj.png)

### How does TinyMT Change inside Friend Safari?
- When X menu is opened, the TinyMT will advance by your character's blink. (`blink(+2)`,`blink(+1)`)
- When X menu is closed(player is free to move), another movement will advance the TinyMT in time: The character will stretch himself/herself inconsistently (Predictable but not recommended, `Stretch`).
- When X menu is being closed, TinyMT will advance by two frames. (To be confirmed）
- If you make turns at one position, TinyMT will advance by 1 or 3 frames. Or you trigger the battle....

### How to calibrate the timeline
Click the `Tiny Timeline Tool`(TTT) on the tool. Change the `Method` to `Friend Safari`. Open X menu to freeze the character stretch moves, pause your game.

![Imgur](http://i.imgur.com/HI9G0TF.png?1)

Put your Tiny seeds in the 4 boxes on the left. (If your tool is still connected to the console, double click the  number label ,`[3]` for example, the tool will fetch those seeds for you)  

![Imgur](http://i.imgur.com/ocNW0Ki.png)

Click Select/Start button until you see the tiny changes (Oops the character closed her eyes LOL)    
![Imgur](http://i.imgur.com/v1VP3Hb.png) => ![Imgur](http://i.imgur.com/qW8P1Et.png)

Put your frame number before change (738398 in my case) in the first box below, also keep the tiny seeds before change as starting point , press `Create` on TTT. (You may not need the two rows of controls below in this case, keep them unchanged)  

Now you will see the TinyMT seeds will advance as TTT predicted.

Sometimes TinyMT will only advance by 1, that happens when character blink twice. Select `blink(+1)` to align the timeline.  
![Imgur](http://i.imgur.com/Um2Pc14.png) => ![Imgur](http://i.imgur.com/uFlo09N.png)  
![Imgur](http://i.imgur.com/ONcvosV.png)

### How to adjust the TinyMT timeline

The above procedure is telling you how to calibrate the timeline, but sometimes this timeline won't trigger battle.  

![Imgur](http://i.imgur.com/GcrvXwG.png)  
For example, if our target frame is 1000000 but it is not yellow frame.  

Remember what I said, yeah, you can advance TinyMT by closing X menu (press B-X repeatly) several times until you get a good frame. Each time advance by two, you can do the math~.

You need to recalibrate the timeline afterwards.

If you are waiting at X menu, and you observe 2 frames advance (YMMV), then take account of the final closing menu advance(2 frames shift) before hitting target frame. The following configuration is what I did.  
![Imgur](http://i.imgur.com/PBkrrp3.png?1)  
Note here I left 2 frames for closing X menu  
![Imgur](http://i.imgur.com/29ZdxbV.png?1)  
Put the frame number you wanna close the X menu, `2` after in manipualte part

### Another tricky way I used before

Ignore the calibration part, make safe turns at white frames when target frame is close, try to land your target spread onto the yellow tiny frame. And good luck...

# Important Information
1) There will be a cooldown period right after battle, which will prevent you triggering next battle. _**Make two steps**_ before doing timeline stuff.
2) To make sure, you'd better add 6 delays to target frame, that's real timing when battle begins. (i.e. put 867322 in `target frame` in TTT, but hit the target frame 867316)
3) You may need to calibrate and adjust the Tiny Timeline several times to get a good alignment, so you should practice more and do it in advance.
4) Synced or not doesn't affect IVs and Ability, but will shift the gender by 1 frame.

## Hit your frame, catch your perfect Ditto
Wait until target frame is close (~100-200 frames), close the X menu and pause the game.  

Click select/start until you reach your frame.  

Double check your frame number, current seed/state and tiny seeds again. 

Hold D-pad in correct direction and press A to make a turn. Here we go.  
![Imgur](http://i.imgur.com/tbIaXIr.png) => ![Imgur](http://i.imgur.com/AMuFLNs.png)
