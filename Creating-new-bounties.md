Bounties are added to Undaunted via a json config file.

To add a new bounty you need to create a new entry/file in the right structure.

First, to help testing goto the \Data\Undaunted\Groups folder and move all the json files into the disabled folder. This will prevent these bounties from spawning allowing easier testing of your new bounty.

Next move the 01_Undaunted_test.json file from \Data\Undaunted\Groups\disabled folder to the \Data\Undaunted\Groups. This will be where we add our new bounty.

Bounties are nested json arrays, it is suggested to use an application that understands json to edit the files. I personally use Visual Studio Code https://code.visualstudio.com/


Example Bounty:

[   
[   
["Disable a Dwemer Power Conduit","Skyrim.esm",0,0],   
["LCharDwarvenAutomaton","Skyrim.esm",124803,"Enemy"],   
["1_Undaunted_DestructObjectiveMagic_01","Undaunted.esp",80946,"Scripted","DLC02/Dungeons/Dwemer/Rubble/DLC2DweRubbleColumn01.nif"]
]   
]   

