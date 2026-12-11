# HyperFiM Temp
<img alt="Friendship.png" src="images/Friendship.png?raw=1" height="300px">

**Authors:** *dashie_47, JayRoi*

**Tags:** *Functional*

**Original post:** [View on Discord](https://discord.com/channels/1325008017015701504/1579174539810840606)

A box-processing system with temporary storage with whitelisting.
## Features
- Hyperthreaded box retrieval: the next box begins processing while the previous bucket is being returned.
- One button can reset the entire temporary storage.
- Simple to debug and operate.
- Built-in whitelisting.
- Outputs full whitelisted boxes separately.
- Feel free to change the whitelister freely while the Temp isn't active, it doesn't start up the sequence until the Temp runs.
- Accessible temp chests that you are free to take Boxes out of.
- No idle cart.
- Uses 41 hoppers.
- Can store up to 408 unique partials (51 per slice).
- Slice amount is adjustable without changing the wiring; 14 slices can be added, for 714 unique partials.
- Dry-fire protection prevents scrambling the whitelister, but can lose hopper carts and put empty shulkers in the recombination dropper.
## Considerations
- Do not input empty boxes, mixed boxes or loose items of any kind in to this ever.
- Do not manually put any items in the accessible temporary chests.
- Dry firing can lose hopper carts and put empty shulkers in the recombination dropper.
## Instructions
1. Just Plug this in your Variable Sorting and it works.
2. Use the single button to reset the entire temporary storage in case issues arise and double check all the containers.
## Notes
Tested by JayRoi
Small contributions by Kizu, Lukeem, and PyraLeft. 
Testing included a main-distribution waterstream run with millions of items; about a million random boxes in creative with random input; and tests in all directions and mirrors, in random locations with randomized dust update order. The random-box test checked item-type matching, whitelisting of full ejected boxes, association of temporary boxes with their whitelists, and that non-whitelisted items were not whitelisted.
## Compatibility
1.19+

## Resources
- [BV001_HyperFIM_Temp_v1.2.litematic](attachments/BV001_HyperFIM_Temp_v1.2.litematic): MC 26.3, Size 22x10x7 blocks
  - Updated Waterstreams & Optimized Timing
