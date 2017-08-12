## How to "consider" the delay
Why? When you press A at frame number `x`, the Pokemon actually will be generated at frame `y = x + delay`. TinyMT might continue to advance during the delay.

Assume you find your target frame number `x` from the __main RNG window__, then put `y = x + delay`  in `target frame` of __TTT__. And keep `y` in your mind _when and only when_ you look at the `Main RNG Frame` column for TinyMT RNG results.

After landing the desired timeline, just follow the normal RNG procedures as you did before, i.e. You should not put `y` into `target frame` of __main RNG window__, nor press A at frame `y`.

## Data Sheet
### Friend Safari
- Method : Friend Safari
- Put number of total encounter slots in the box after `Method`
- Calibration : 1 x Blink(+1/+2)
- Adjustment: 0-2 when you quit the menu. (Research needed)
- Delay : 6
### Portal Legends
- Method : Portal/Soaring
- Put number of your party Pokemon in the box after `Method`, better without active Pokerus
- Calibration : 1 x Blink(+1/+2)
- Delay : 16
### Soaring Legends
- Method : Portal/Soaring
- Put number of your party Pokemon in the box after `Method`, better without active Pokerus
- Calibration : 1 x Soaring
- Delay : __14__ not 88!!
### Southern Island Latios/Latias
- Method : InstantSync
- Calibration : 2 x Blink(+1/+2)
- Delay : 0
### Rayquaza
- Method : InstantSync
- Calibration : 3 x Blink(+1/+2)
- Delay : 0
### Deoxys
- Method : Portal/Soaring
- Calibration : 1 x Blink(+1/+2)
- Adjustment: 1 at your target frame `x`, i.e. when you are going to press A. (This is for its cry, Tiny advance 1)
- Delay : 300