# Fully Binary-Encoded Main Storage
<img alt="1.png" src="images/1.png?raw=1" height="300px">

**Authors:** *NatsuKa_OvO*

**Tags:** *Functional, Untested*

**Original post:** [View on Discord](https://discord.com/channels/1325008017015701504/1576343830142386286)

A fully binary-encoded main storage system integrated with End logistics and intended to be built on the End's obsidian platform.
## Features
- Chunk loading uses the Note Block Chunkloading rule from Carpet AMS Addition.
- The encoding hall uses a 40bps comparator-readout binary encoding matrix hall with Individual Palla Logic.
- The Ultimate Unstackable Sorter has a binary-encoded UI and uses Allays to sort Sulfur Cube Bucket.
- Remote bulk storage has binary encoding and grouped input functionality.
- For the MIS section, MBS sorts pure boxes into their corresponding unloading slices. Pure boxes from the box splitter pass through the MBS, which diverts a large volume of MIS item boxes to relieve pressure on the encoder.Unloading uses fully hopper-locked 2wt hopperspeed unloaders, with a 4D aligner for an effect similar to parallel unloading.
- The splitter uses 77's 8x splitter.
- Two partial-box TEMPs store the remote bulk and matrix hall separately: a Hyperthreaded Whitelister Temp v2 for 256 remote-bulk types and a 1040 partial-box Temp for 1008 matrix-hall types.
- Both TEMPs output through a parallel-to-serial TEMP buffer for the 4D aligner and share one 3wt 4x Hopper Speed Pair Merger Array.
- All critical movable parts are connected to panel indicator lights and have pause levers operable directly from the panel. The UI design is inspired by RedWave's Main Storage.
## Considerations
- The actual parallel-unloading effect from the 4D aligner is not significant because of the speed limit of the splitter producing pure boxes.
- This Main Storage is my first practice project learning binary-encoded storage tech. It has quite a few obvious downsides, particularly regarding its rather clunky wiring and water stream designs. The logic handling is similarly conservative: standard splitters generate a massive volume of partial boxes, which can cause the bulk TEMP buffer to overflow.
- To prevent shulker boxes from timing out and despawning, I implemented a failsafe logic: the system halts the splitter if any of the three buffers (the two TEMPs or the encoder) approach overflow, and resumes only after they got fully clear. While this sacrifices significant sorting speed, I found no better solution short of swapping to a more ideal splitter or a faster TEMP, so I opted for this conservative approach.
- The design goals were to minimize the use of hopper minecart-based components and to keep both dynamic and static mspt as low as possible, ensuring proper functionality even on laggy servers. I believe this was achieved successfully.
- Static Entity Count: 18 (9 minecarts + 9 Allays; excluding item frames). Note: If you don't need to sort sulfur cube bucket, you can remove the Allays and carts, reducing the static entity count to 0.Static Lag: 0.17 mspt @ 13900HK ES @ 5.3GHz.Dynamic lag is hard to measure and depends on how users utilize the system. However, in my singleplayer world（End void）, it did not exceed 7mspt.
- Unlocked Hoppers: 752, accounting for 7.1% of the entire system.
## Notes
- The system underwent two HC8 item tests prior to release, with no further bugs founded. If you encounter any issues during your testing, please report them to me, and I will address them when I have time.
- Except for the bulk item section, the wiring, water streams, processing logic and many other components were all completed by me and maohanhan0. Much appreciate to maohanhan0 for his help in refining the design of this main storage.
## Compatibility
- Item Layout: 1.26.4 (Encoder Chests filling completed in version 1.21.11).The encoder and matrix hall have reserved slots for 1.26.4 items and signs.Encoder filling utilizes the STX script by commandleo.
Credits(in no particular order)
Slimeblock based Hopperspeed IsBox + 3 Way Box Fill Level Sorter: Hluanlaio_O
Slimeless Hopperspeed IsBox + 3 Way Box Fill Level Sorter: 77777777777777777777
Hopperspeed IsBox Sorter: bigwer
Compact Analog Clock: rainyt
Splitter: 77777777777777777777
Encoder:dashie47
Thread Preprocessing: caviar486
Unstackable Item Sorter: commandleo
Unstackable Item Encoder: dashie47
Allay Based Sulfer Cube Bucker Sorter: hoiilc
8gt MBS & 1wt 16gt MBS & 2wt 16gt MBS: 77777777777777777777
Hyperthreaded Whitelister Temp v2: TisUnfortunate Lukeem
1040 Temp: Vincent 77777777777777777777
3wt 4x Hopper Speed Pair Merger Array: 77777777777777777777 vincent in wreg
40bps comparator readouts binary encoding matrix hall with individual Palla Logic: OBI
2gt deserializers are by crain
Binary Encoded Bulk: maohanhan0
Binned Storage Input With Input Handler: skyzy kizu
Wall Box Display & 8+8+8gt Full Precision Hopper crafting station: Young_cer
5-wide Empty Box Bulk: SODOOREN
Flush Floor Seamless Auto-Anvil Replacement: purpledragonnuke
Matrix hall slice was made by Crain
1x boxloaders which are by PyraLeft
decoders for matrix is by Floppydonkeyni
Top output decoder by Dashie47
8bit and 10bit encoder by Dashie47
toggle buffer grouper is by Dashie47
Request Manager by Dashie47, Skyzy and Heilzmaker
Floor Box Manual Loader by wait_O
Hidden Enchanting Table by Alan_SHIFT

## Other Images
<img src="images/2.png?raw=1" height="300px">

<img src="images/3.png?raw=1" height="300px">

## Resources
- [ES005_Fully_Binary_Encoded_MS_Flowchart.drawio.png](attachments/ES005_Fully_Binary_Encoded_MS_Flowchart.drawio.png): image/png
- [ES005_Fully_Binary_Encoded_MS_Flowchart_EN_Ver.png](attachments/ES005_Fully_Binary_Encoded_MS_Flowchart_EN_Ver.png): image/png
- [ES005_16x40bps_Full_Encoded_MS_v2.2.80.litematic](attachments/ES005_16x40bps_Full_Encoded_MS_v2.2.80.litematic): MC 1.21.11, Size 464x67x208 blocks
- [ES005_16x40bps_Full_Encoded_MS_v2.2.80_EN_version.litematic](attachments/ES005_16x40bps_Full_Encoded_MS_v2.2.80_EN_version.litematic): MC 1.21.11, Size 464x67x208 blocks
- [ES005_Full_Binary_Encoded_MS_v2.2.80.zip](attachments/ES005_Full_Binary_Encoded_MS_v2.2.80.zip): MC 1.21.11
- [ES005_Full_Binary_Encoded_MS_v2.2.80_EN_Version.zip](attachments/ES005_Full_Binary_Encoded_MS_v2.2.80_EN_Version.zip): MC 1.21.11
