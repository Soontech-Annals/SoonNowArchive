# Sweetie Groupelle
<img alt="Sweetie_Groupelle.png" src="images/Sweetie_Groupelle.png?raw=1" height="300px">

**Authors:** *dashie_47*

**Tags:** *Functional*

**Original post:** [View on Discord](https://discord.com/channels/1325008017015701504/1581573666670387261)

A device that reliably groups boxes containing the same item type into batches. Rejected boxes are returned to a silo for later use.
## Features
- 8GT CUD Grouper (Filter itemless)
- Detects overflow and sends an active Pause pulse to the input, will only reset the Overflow signal latch until the group is finished to make sure it is empty enough.
- The silo provides 5 DC worth of buffer.
- If overflow cannot be controlled, a trapdoor opens to release boxes and avoid despawns.
- Small (4x7x11).
## Considerations
- Awaiting boxes are held in item form. Recommended only for bulk input; if the device is spammed very quickly, grouping will be slow.
## Instructions
1. Put boxes in it, groups, use the group for whatever processing you need such as a remote bulk input.
## Notes
- BE CAREFUL WITH THE CUD
## Compatibility
1.19+, might be lower

## Resources
- [BV002_Sweetie_Groupelle_v1.0.1.litematic](attachments/BV002_Sweetie_Groupelle_v1.0.1.litematic): MC 26.3, Size 10x12x5 blocks
  - Fixed water stream
