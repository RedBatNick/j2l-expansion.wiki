## Record mode
Possibly unstable due to other project changes. Things to keep in mind for this are:
- It requires a player copy object called oRecordPlayer. It probably isn't necessary to have this, but idk.

- It requires an assload of global variables prefixed with record, paused, stop. Each additional type of action you want the record player to check requires a unique variable of these 3 prefixes, so it is very obtuse and also quite difficult to add more functionality to. This can almost definitely be optimized, as well by the fact that the system which saves the variables to a list does a lot of different checks that seem unnecessary.

- The process for saving / loading recordings (.jrec files) uses a somewhat similar process to the original saving / loading for maps, and so if this is updated and optimized, backwards compatibility with Legacy .jrec files should be considered.

- The global variables which are supported with the record player are, well... Global, so a recording that is being played back can be influenced by switching these variables on (If you turn on global.dotkid, the record player will also become dotkid). Recordings should be completely unaffected by outside variables.



## TAS mode
Currently very broken, and has lots of preexisting issues that have been mentioned. Some of the issues I've been told to look into include:
- The 1 frame delay when reloading a save state, or advancing 1 frame.

- Crashing with a frame perfect F1 press due to a missing "pausedSprite" variable.

- Hotkeys randomly not working until closing and re-opening the program.

Other things I've considered include:
- Making the hotkeys not really weird and hard to use (Having different keys for inputs is weird, and should just be the original input keys but with modified behavior.

- Completely changing how the save and load states work (Instead of working like regular states, they should determine what state you will load when pressing R, so that TASing / practicing FBF isn't painful. Also it may be preferable to actively choose whether you can restart paused or not).

- Possibly cutting out the middlemen of oPlayerCopy and oRecordPlayerCopy since deactivating/activating instances this way is very cringe.