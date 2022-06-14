## Stuck on black screen after the initial PS2 intro chime
If you are stuck on a black screen after the PS2 intro chime then you either lack the correct key files (civ.bin, cks.bin, eks.bin, kek.bin) or your HDD is encrypted and you do not have the matching HDD ID and ILINK ID files. If you believe you have all of the correct files then consult the program log (Debug > Show Program Log) to see if any files aren't being loaded properly.

## Stuck on black screen after PS2 boot sequence
If you are stuck on a black screen after the entire PS2 boot sequence has completed, then try enabling the "OPH Flag hack" by going to Config > General Settings > Game Fixes > uncheck "Presets" at the bottom > check "Enable manual game fixes" and then finally check "OPH Flag hack". You will need to restart the game for this to work.

The current build of this fork should automatically enable the "OPH Flag hack" setting when you boot a Python 2 game because the network initialization part of the bootloader is broken without it.

## Video cut off around edges
Try enabling the 31khz setting in Python2.ini for your specific game. 

## Graphical glitches
Use the "Software" video renderer. If you are using the "Software" video renderer then you're out of luck.

## Boot BIOS takes me to the PS2 dashboard
Use the correct SCPH-50000 BIOS. Ensure that "Hard Disk Drive" is enabled in Config > Network and HDD Settings. Ensure that "No disc" is selected under the CDVD menu.

## Boot sequence is slow
Press F4 to toggle the frame limit, or press tab to toggle the turbo mode. Press same key again to go back to normal speed.