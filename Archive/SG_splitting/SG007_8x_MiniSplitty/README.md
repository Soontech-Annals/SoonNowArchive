# 8x MiniSplitty
<img alt="area_render_14_.png" src="images/area_render_14_.png?raw=1" height="300px">

**Authors:** *skyzy, dashie_47*

**Tags:** *Functional*

**Original post:** [View on Discord](https://discord.com/channels/1325008017015701504/1577490192581918842)

Takes shulker boxes and separates them into their own item type boxes very cutely cuz it's tiny.
## Features
- Smallest Reliable Splitter period
- Min hopper slice
- Easily resettable
- Counter based status outputs
## Considerations
- Requires external Unstackable Item handling
- Slow assignment and deassignment compared to other designs
- Global Clock is not reliably pausable; it will also break boxes with items still inside into the empty box output
- No in-slice readout for empty box availability. This creates a known edge case where boxes with small amounts of many item types can break the splitter. This has never occurred naturally with even high-variance survival boxes, but is more likely when Unstackables need their own boxes; with a couple of boxes full of Unstackables, it is extremely likely to happen.
## Notes
Slice: skyzy; Frontend: dashie_47

## Resources
- [SG007_MiniSplitty_v1.0.litematic](attachments/SG007_MiniSplitty_v1.0.litematic): MC 26.3, Size 22x8x6 blocks
  - Splitter schem
