## How to "consider" the delay
Why? When you press A at frame number `x`, the Pokemon actually will be generated at frame `y = x + delay`. TinyMT might continue to advance during the delay.

Assume you find your target frame number `x` from the __main RNG window__, then put `y = x + delay`  in `target frame` of __TTT__. And keep `y` in your mind _when and only when_ you look at the `Main RNG Frame` column for TinyMT RNG results.

After landing the desired timeline, just follow the normal RNG procedures as you did before, i.e. You should not put `y` into `target frame` of __main RNG window__, nor press A at frame `y`.

## Data Sheet
### Friend Safari
- Method : Friend Safari
- Put number of total encounter slots in the box near `Method`
- Calibration : 1 x Blink(+1/+2) <1 x stretch>
- Adjustment: Rarely +2 advance
- Delay : 6
### Portal Legends
- Method : Cutscenes Sync
- Put number of your party Pokemon in the box near `Method`
- Calibration : 1 x Blink(+1/+2)
- Delay : 16/20. Same as the `Delay` on the tool.
### Soaring Legends
- Method : Cutscenes Sync
- Put number of your party Pokemon in the box near `Method`
- Calibration : 1 x Soaring
- Delay : __14__ not 88!!
### Southern Island Latios/Latias
- Method : Instant Sync
- Calibration : 2 x Blink(+1/+2)
- Delay : 0
### Rayquaza
- Method : Instant Sync
- Calibration : 3 x Blink(+1/+2)
- Delay : 0
### Deoxys
- Method : Cutscenes Sync
- Calibration : 1 x Blink(+1/+2), 1 x Cry (at target frame `x`)
- Delay : 300
### Regi-Trio
- Method : Cutscenes Sync
- Calibration : 1 x Blink(+1/+2), 1 x Cry (at frame `x + 8`), <1 x stretch>
- Delay : Same as the `Delay` on the tool.
### Kecleon/Spiritomb
- Method : Instant Sync
- Calibration : 1 x Blink(+1/+2)
- Delay : 0
### Voltorb/Electrode
- Method : __Instant Sync__
- Calibration : 1 x Blink(+1/+2), <1 x stretch>
- Delay : Same as the `Delay` on the tool.
### Xerneas/Yveltal
- Method : Cutscenes Sync
- Calibration : 1 x Blink(+1/+2), 1 x Cry (at target frame `x`)
- Delay : Same as the `Delay` on the tool.
### Zygarde
- Method : __Cutscenes Sync__
- Calibration : 1 x Blink(+1/+2)
- Delay : 0
### Mewtwo
- Method : Cutscenes Sync
- _TinyMT stops advancing at final screen_
- Delay : 2
### Kanto Legend Birds
- Method : Cutscenes Sync
- Calibration : 1 x Blink(+1/+2)
- Delay : 114