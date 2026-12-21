# Dead Trigger
Credit to Madfinger Studios. for making the game.   
Credit to Virjoinga for decompiling the game.   
(This project is AI assisted)

## Controls
left analog - move   
right analog - look   
L - aim   
R - shoot   
triangle - change weapons   
square - reload   
circle - i forgot   
dpad - i forgot   
start - pause   

## Installation

No VPK is provided directly. Release contains an xdelta patch that must be
applied to your own copy of the original games dead-trigger-1-9-5.apk file.
You must own the game and obtain the dead-trigger-1-9-5.apk file.

1. Install `DeadTrigger_v1.0-stub.vpk` on your Vita with VitaShell or VitaDB
2. Download [xdelta3](https://github.com/jmacd/xdelta) ([Windows builds here](https://github.com/jmacd/xdelta-gpl/releases)) and put `xdelta3.exe`, the resources.assets file and `DXFallData.xdelta` in the same folder
```
Newly Created Folder
└── /dead-trigger-1-9-5.apk
└── /DeadTriggerData.xdelta
└── /xdelta3.exe
```
3. Open a command prompt in that folder and run:     

`./xdelta3 -d -B 536870912 -s dead-trigger-1-9-5.apk DeadTriggerData.xdelta DeadTriggerData.zip`

4. Extract `DwadTriggerData.zip` and copy the "Media" folder into `ux0:app/DDTR42069/`
and merge with the existing files
5. Launch Dead Trigger
