## How to "consider" the delay
Why? When you press A at frame number `x`, the Pokemon actually will be generated at frame `y = x + delay`.

Assume you find your target frame number `x` from the __main RNG window__, then put `y = x + delay`  in `target frame` of __TTT__. And keep `y` in your mind _when and only when_ you look at the `Main RNG Frame` column for TinyMT RNG results.

After landing the desired timeline, just follow the normal RNG procedures as you did before, i.e. You should not put `y` into `target frame` of __main RNG window__, nor press A at frame `y`.

## Data Sheet
### Southern Island Latios/Latias
- Method: InstantSync
- Calibration : 2 x Blink(+1/+2)
### Deoxys
- Method: Portal/Soaring
- Calibration : 1 x Blink(+1/+2)
- Adjustment: 1 at your target frame `x`, i.e. when you are going to press A. (For cry, Tiny advance 1)
- _Consider 300F Main RNG delay_
### Portal Legends
- Method: Portal/Soaring
- Put number of your party Pokemon in the box after `Method`, better without active Pokerus
- Calibration : 1 x Blink(+1/+2)
- _Consider 16F Main RNG delay_
### Soaring Legends
- Method: Portal/Soaring
- Put number of your party Pokemon in the box after `Method`, better without active Pokerus
- Calibration : 1 x Soaring
- _Consider 14F Main RNG delay_
### Friend Safari
- Method: Friend Safari
- Put number of total encounter slots in the box after `Method`
- Calibration : 1 x Blink(+1/+2)
- Adjustment: 0-2 when you quit the menu. (Research needed)
- _Consider 6F Main RNG delay_