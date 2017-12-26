## For Gold Bottle Cap / Bottle Cap
![](https://pbs.twimg.com/media/DQvYb1tV4AEtD8g.jpg)
- Go to the Steelix boat fishing spot located at Seafork Village.
- Make sure the fishing spot has bubbles.
- RNGTool Setting: `Wild RNG` Tab => Category: `Fishing` => Location: `Seafork Village` => Check `Bubbling`
- [Calibrate timeline](https://github.com/wwwwwwzx/3DSRNGTool/wiki/Gen7-Timeline-Calibration-(PokeCalcNTR-Only))
- Check `UB/QR Only` (`Item only`) => Select Encounter Slot `7` ([Item Slot](#item-slots)) => Uncheck 'Overview'
- Hit A and cast the fishing rod at the frame number under `Fishing` column (e.g. 4926)
- Hit A and pull back the fishing rod at the frame number under `Frame` column (e.g. 5116)
- Profit
![](https://i.imgur.com/sya6oS6.png)

## For Shiny Pokemon
![](https://pbs.twimg.com/media/DQvzI71U8AELfxl.jpg)
- `Wild RNG` Tab => Category: `Fishing` => Choose you location => Check `Bubbling` if the spot is bubbling
- [Calibrate timeline](https://github.com/wwwwwwzx/3DSRNGTool/wiki/Gen7-Timeline-Calibration-(PokeCalcNTR-Only))
- Set your filters as always => Uncheck 'Overview'
- Choose one cyan frame without ? mark
- Hit A and cast the fishing rod at the frame number under `Fishing` column (e.g. 10263)
- Hit A and pull back the fishing rod at the frame number under `Frame` column (e.g. 10570)
- Profit
![](https://i.imgur.com/xUBSXZZ.png)

## Item slots
### v0.9.9.1:
- <00-49> Slot 1
- <50-59> Slot 2
- <60-69> Slot 3
- <70-79> Slot 4
- <80-89> Slot 5
- <90-98> Slot 6
- <99> Slot 7
### At Seafork Village
- Bubbling: <00-79> Big Pearl <80-98> Bottle Cap <99> Gold Bottle Cap
- Normal: <00-59> Pearl <60-89> Sticky Barb  <90-99> Bottle Cap

## How does it work (Algorithm)
1. As always using SFMT, should consider the player's and NPCs' blink.
2. When you press `A` at a fishing spot, you cast the fishing rod. 1 frame is used for delay calculation.
3. 1 frames used for unknown reason
4. Animation Time = `(random(60) + 78/89/97) * 1/30` seconds
5. Determine whether something will bite or not: if `random(100) < bite chance(%)`, the exclamation mark pops up. If a Pokemon with suction cups ability is in your first party slot, skip this part and guarantee a bite.
6. In the following `(32 ~ 40) * 1/30` seconds you can pull the fish off water. If you don't do so within that time, then the fishing is cancelled.
7. You press A on the exclamation mark, after `1/60` sec: if `random(100) < encounter rate(%)`, it's a Pokemon, otherwise you will get a random item.
8. 1. If it's a Pokemon, after `0.4` seconds, the Pokemon will be generated
   2. If it's a item, after `1.533` seconds, the item type will be determined by `rand(100)`
9. Pokemon generation is the same as normal wilds: Sync => Slot => Level => 61 unknown frames => EC => PID => IVs => Ability => Nature => Gender => Held Item

## Notes
- If you are on a Lapras, the `Consider Delay` in `RNG Info` should be `0`, otherwise it's `-2`
- Sometimes if you fish at one spot for the first time, the `Delay` under `Bubbling` might be larger than `78`, press up arrow button of the Numericupdown control to adjust that. (`89` for USUM, `97` for SM). This doesn't apply to all locations, e.g. `Delay` at Seafolk Village is always 89 in USUM.
- Some spots might have changing NPC count. For example, at Seafork Village the Pelipper will occasionally pass by.
- ? frames in Timeline means these frames are the latest several frames of the allowed time window. It's too late and not recommended.