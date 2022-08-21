## Record Mode
Possibly unstable due to other project changes. Things to keep in mind for this are:
- It requires a player copy object called oRecordPlayer. It probably isn't necessary to have this, but idk.

- It requires an assload of global variables prefixed with record, paused, stop. Each additional type of action you want the record player to check requires a unique variable of these 3 prefixes, so it is very obtuse and also quite difficult to add more functionality to. This can almost definitely be optimized, as well by the fact that the system which saves the variables to a list does a lot of different checks that seem unnecessary.

- The process for saving / loading recordings (.jrec files) uses a somewhat similar process to the original saving / loading for maps, and so if this is updated and optimized, backwards compatibility with Legacy .jrec files should be considered.

- The global variables which are supported with the record player are, well... Global, so a recording that is being played back can be influenced by switching these variables on (If you turn on global.dotkid, the record player will also become dotkid). Recordings should be completely unaffected by outside variables.



## TAS Mode
Currently very broken, and has lots of pre-existing issues that have been mentioned. Some of the issues I've been told to look into include:
- The 1 frame delay when reloading a save state, or advancing 1 frame.

- Crashing with a frame perfect F1 press due to a missing "pausedSprite" variable.

- Hotkeys randomly not working until closing and re-opening the program.

Other things I've considered including:
- Making the hotkeys not really weird and hard to use (Having different keys for inputs is weird, and should just be the original input keys but with modified behavior.

- Completely changing how the save and load states work (Instead of working like regular states, they should determine what state you will load when pressing R, so that TASing / practicing FBF isn't painful. Also it may be preferable to actively choose whether you can restart paused or not).

- Possibly cutting out the middlemen of oPlayerCopy and oRecordPlayerCopy since deactivating/activating instances this way is very cringe.

- Adding additional crossover between TAS mode and Record mode which allows you to stop a recording and continue from a chosen frame.

- Allowing TAS / Recording playbacks to be played at different speeds.



## Dropdown Menu
- Possibly more optimized way of creating the options for each dropdown menu. Also preferably the ability to make dropdowns scrollable, in case there ever happens to be enough buttons in each one to need more space.

- Borders options could use some work. Solid border should update according to current screenwrap option. BBox option keeps crashing for no fucking reason. 

- Advancement of the Depth order menu. Preferably, almost every type of object should be modifiable.

- A dropdown panel to expand on shifting objects. This panel should allow for Farlands experimentation (positional value >= 2^23). The rendering in Farlands is very unstable due to FPI, so it might also be worth adding an option to have a "simulated" view of what the given Farlands should look like if they were rendered normally.

- A dropdown to support Rebindable controls. The first point should be addressed before this for the most effectiveness.



## Skinning
- Objects which have independent animation setups (saves, shoot refreshers, etc.) are effected by the default speed map variable, which causes some issues with functionality. Shoot Refreshers will automatically reset, which results in them being infinitely reusable. Saves will automatically reset to their default state, which looks weird. The list of things like this may extend further in the future.

- Maybe make save sprites independent, so it's possible to set a unique animation speed for the save objects.

- Potential Skin database with a new menu for loading skins by name? (Very poggers)

- * A feature to allow you to feed an image to jtool which allows you to generate a skin based on the relevant shapes / objects it sees (I doubt this is possible, but it'd be very based if it was. It might be something to leave for the future since I bet it'd be a lot of work).



## Sidebar Hybrid
Grid and Speed combo boxes aren't clickable. The palette displayed here should be very similar to the original jtool palette, so that the new Sidebar pages can take center stage to showcase the new setup in Palette/Analysis views.



## Sidebar Palette
- Grid snap option should have the menu it does in Hybrid. It should open upwards in Palette instead of downwards like in Hybrid.

- Organize "grouped" objects under their own relevant tags, so objects are much easier to find / less cluttered on screen.

- Allow number hotkeys to be assigned to select specific objects of your choosing, just like as in Maker. 

- Pressing Tab should allow relevant objects to be set to "Mini" versions, and vice versa (This is a ctool feature I want to retain specifically for the purposes of being able to export/import cmaps with the correct objects).

- When clicking on an object to select it, the label showing the object name should NOT be covered by the fade drawn on top of the object.

- * Simple custom object support perhaps?



## Sidebar Analysis
- Room Speed option should be actually usable (next to FPS preferably).

- Player angle should be shown.

- * Create a real-time input tracker to show a timeline of the last several sets of inputs. Should contain things such as jump number, number of frames in the jump, starting/stopping position (including v-align, and also angle if the relevant gimmicks are used).
 
- Retain the last player information even once the player dies.

- Display frame count / total frames for recordings when necessary (Should probably replace the deaths / FPS boxes while active / Player Recording feature is toggled on.

- Bhopping frame counter is inaccurate. It can say you got a bhop when you were 1f off, or that you were 1f off of a bhop when you got one.

- Show last v-align when you successfully did a bhop.

- Show current PTJ status (whether onPlatform is true or not, and how close you are to jumping off the air with it)



## Sideways Gravity
I desperately want to add support for this, however if I were to do so, I would like it to be done in a far more efficient way. tl;dr the "conventional way" of doing this is to have a 2nd global variable that controls what global.grav does. If it's false, you use vertical calculations, otherwise you use horizontal calculations. There's a lot more nuance to it than that, but it's very in-depth to explain here. I suggest looking in my engine for more information on what the method I'm talking about looks like. 

I would want to instead use substitute x/y/hspeed/vspeed variables. A system like this was being made for Studio Fusion engine (you can find info about this in IWC threads in #gamemaking), however it never got finished and might not ever. It might be worth looking into that and scoping out the system that was used there. I also have that project file if you'd like me to direct you to it.



## Object Attributes / Triggers
Currently, the only real way to give an object any extra elements is through user code. The code is not good. 

- Create a menu kind of like Maker where you can input preset attributes for an object (speed, direction, gravity, friction, trigger number, whatever can work). Coding an object manually would be a side option you can choose to use in all objects EXCEPT for triggers.

- Initialize all palette objects as codable, since a lot of random stuff has the codable functions in the create/step/draw events and is generally kind of messy.

- Potentially make the coding better, since the current process is very hard and largely undocumented.

- Many objects could potentially have unique attribute options, although I don't know how far we should take that.

- * Make triggers functional on an actual engine level (Basically like what my engine has to offer with Free/Key/Event triggers), and make the contents savable.



## Saving / Loading
- There appears to be an issue where you cannot save/load maps directly to/from the root folder and subfolders for jtool 2.0.0. Numerous people have come forward and reported odd map behavior from this. Saving/loading to/from anywhere outside the jtool 2.0.0 folder works as it should.

- Saving/Loading should do checks to make sure variables exist in the map so that it won't crash the game.

- The process of importing/exporting from/to other older jtool versions should probably be condensed into 1 script, since they all work off of the same base, just with very slightly different variables.



## Other Stuff
- There are some performance issues. I believe the palette causes the game to lag a bit when doing most actions. Skins take some time to load, although I'm unsure if this is normal or not (It's probably normal).

- Lots of situations where groups of similar objects are called independently (water, player objects, etc.). Potentially some way to optimize them so 
that a group can be called as one variable.

- If the cursor is outside the window region, there should be no selected object.

- If the instructions menu is open, advancing to the next page should not place an object on the screen.

- A button to allow you to "latch" the jtool window onto the latest currently running gamemaker instance and change the window transparency. and / or alternatively, the option to feed an overlay image into jtool. These would make building a screen on the fly way easier.

- Multiplayer feature where people can collaborate on or play a map together. Starz0r already was working on something like this, but I'm unsure what his system would look like.

- * Automatic real-time updates for "stable" version, so people using the tool can get immediate access to new features (I'd make this an additional option for Updates in the System dropdown menu. It might also be good if, in the case that an accidental bad update is pushed, there is a backup rollback in place to fix any issues that might be caused).



