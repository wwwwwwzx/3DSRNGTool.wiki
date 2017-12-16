## For Gold Bottle Cap / Bottle Cap
![](https://pbs.twimg.com/media/DQvYb1tV4AEtD8g.jpg)
- Go to the fishing spot at Seafork Village.
- Make sure the spot is bubbling.
- `Wild RNG` Tab => Category: `Fishing` => Location: `Seafork Village` => Check `Bubbling`
- [Calibrate timeline](https://github.com/wwwwwwzx/3DSRNGTool/wiki/Gen7-Timeline-Calibration-(PokeCalcNTR-Only))
- Check `UB\QR Only` => Slot `4` => Uncheck 'Overview'
- Use fishing rod at the frame under `Fishing` (e.g. 4926)
- Pull out the fishing rod at the frame under `Frame` (e.g. 5116)
![](https://i.imgur.com/sya6oS6.png)

## For shiny Pokemon
![](https://pbs.twimg.com/media/DQvzI71U8AELfxl.jpg)
- `Wild RNG` Tab => Category: `Fishing` => Choose you location => Check `Bubbling` if the spot is bubbling
- [Calibrate timeline](https://github.com/wwwwwwzx/3DSRNGTool/wiki/Gen7-Timeline-Calibration-(PokeCalcNTR-Only))
- Check `Shiny Only` => Choose the Pokemon you want => Uncheck 'Overview'
- Choose one cyan frame without ? mark
- Use fishing rod at the frame under `Fishing` column (e.g. 10263)
- Pull out the fishing rod at the frame under `Frame` column (e.g. 10570)
![](https://i.imgur.com/xUBSXZZ.png)

## How does it work (Algorithm)
1. As always using SFMT, should consider the player's and NPCs' blink.
2. When you press `A` at a fishing spot, you throw out the fishing rod, 2 frames are used for delay calculation.
3. Animation Time = `(rand(60) + 78/89/97) * 1/30` seconds
4. Determine whether something will bite or not: if `rand(100) < bite chance`, the exclamation mark pops up.
5. In the following `(32 ~ 40) * 1/30` seconds time window you can pull fishing rod out. If you don't do so within that time, then the fishing is cancelled.
6. You press A on the exclamation mark: if `rand(100) < encounter rate`, it's a Pokemon, otherwise you will get a random item.
7. 1. If it's a pokemon, after `0.433/0.467` seconds, the pokemon will be generated
   2. If it's a item, after `1.533` seconds, the item type will be determined by `rand(100)`
8. Pokemon data generation order is the same as normal wilds: Sync => Slot => Level => 61 unknown frames => EC => PID => IVs => Ability => Nature => Gender => Held Item

## Item slots at Seafork Village
- You should look at the number under `Slot`
- 0-59: Pearl/ Big Pearl
- 60-89: Sticky Barb
- 90-98: Bottle Cap
- 99: Gold Bottle Cap (bubbling only)

## Notes
- If you are on a Lapras, the `Consider Delay` in `RNG Info` should be `0`, otherwise it's `-2`
- Sometimes if you fish at one spot for the first time, the `Delay` under `Bubbling` should be larger than `78`, press up arrow button of the numerical control to adjust that. (`89` for USUM, `97` for SM)
- Some spots might have changing NPC count. For example, at Seafork Village Pelipper will occasionally pass by.
