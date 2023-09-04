2/23/2022

Creation of this depot.

2/26/2022-2/27/2022

Initial creation/push of this project to the depot.

Initial setup of VR C++ character and functions.

3/1/2022-3/13/2022

Setup of Git LFS and pushed assets to the depot.

-this took a bit cause of number/size of the assets is a lot. 

3/19/2022

Creation of the base puzzle C++ classes. these are the base classes: Interactables', puzzle/pickup base, and the portal manger.

3/26/2022

Creation of Puzzles and completion of half of them(from the original version of the game.)

4/2/2022

Completion of the puzzles and setup of the map. ready to debug the game.

4/6/2022

Able to run the game, but many missing features and bugs in existing features

5/5/2022

determined that the existing movement method(using the joystick on the oculus remote), and decided to switch to the teleport method, which means I need to rework the map to accommodate for this method. This includes scraping the old portal method and replacing it with a button press.

---------All logs prior to this line are based solely on memory

5/10/2022

making the Logs above. setup plans for the next 3 days.

5/11/2022

Not very motivated today, but was able to at least get the new portal system together.

5/12/2022

got the implementation for the map swap that happens upon gaining a new stage, though I found many other issues including spawn locations being a problem. also the input mapping is being a bitch and wont update its bindings to allow me to test new functions in vr.

5/17/2022

attempting to fix spawn location options, though headset wasn't charged, so most of it was theoretical, once the head set charged I tried to figure out the big issue of input mapping being a bitch and not remapping, but I realized that the issue is out of my knowledge base, and I'm gonna need help from unreal slackers. while waiting for a reply from unreal slackers, I started work on the UI stuff, and turns out its not that difficult. at least the menu isn't. still need input stuff to work before I can test it, but at least I have something 

5/18/2022

made the wrist UI functionality, have yet to test it. no response from unreal slackers, may need help from friends. 

5/19/2022

major motivation slump not fun.

5/24/2022

figured out that, in the steamvr.vrsettings under application.generated.ue.matchthediffvr-15973114.ue4editor.exe, I needed to set  oculus_touch_250820_NeedToUpdateAutosave_steamvrinput to true so that the inputs would update.
once I got that working it was smooth-ish sailing, tp between houses worked, and now I need to fix puzzle interaction. found that the bulk of the puzzle interaction issues lie in the facet that they only activate upon release of the trigger. I also found a slight bug in that, when opening doors, the solution houses doors would rotate with the puzzles door. I fixed that, in theory, as the oculus battery was low.  also made adjustments to the flowerpot activation, as it still wasn't working.

5/25/2022

A lot of progress today. Got the Flowerpot puzzle working. mechanically and visually. I fixed missing audio on all puzzles. I fixed the door issues. Once the flowerpot was working, found that I was doing the solution check slightly wrong, but easily got it fixed. in doing this I was able to proceed, but found the stairs weren't appearing correctly yet. the crown puzzle was also not spawning the crow correctly 

5/26/2022

I Can see the light at the end of the MVP tunnel! Fixed the  stairs and the crown puzzle. fine tuned confirm buttons, and fixe most of the pickups(the crowbar is having rotation issues) found where the wrist UI is, and confirmed it works(just not at the right location. all puzzles are solvable!(minor rotation issues on one of them, but only need to click once to solve

5/31/2022

A good chunk of progress made today. fine tuned almost everything except for the ui and the ability to highlight puzzles. 

6/1/2022

my B-day

6/2/2022

Figured out that the attaching to component for the puzzles that were spawned in, were the reason for those parts to not highlight correctly. i fixed that, and am fine tuning locations for the multi-floor barrel puzzle, have yet to fix the UI Issue, but i have a direction to go

6/6/2022

Got the wrist menu aligned and mostly working, as well as all the puzzles working. now all that's left is the menu.

6/7/2022

broke wrist menu, but the game is fully playable(just want simple fixes like getting the wrist menu working, and implementing a pause menu)

6/8/2022-6/9/2022

Gdex volunteering hours

8/5/2022

playtesting by family, fix bugs updated assets, made a branch for this stretch

11/15/2022

Wrist UI is working now, also wrote out short term plans for this strecth. goal is to get a full build, with all required features, done by end of year or February

11/28/2022

Fixed the barrel that is opened by the crowbar, and started the inventory indicators.

12/3/2022
got the inventory indicators working, and made code for the "pause menu" (its just "press 'B' to return to main menu). will need to make instructions in the options menu

1/3/2023
made the instructions page in the options menu. pause menu solution wasn't working cause the button mapping wasn't updating again, will try again later.

1/9/2023
found the website used for the font of the title screen(https://flamingtext.com/), made more text( fire anim blue on black fill, black outline1 BDAB05 outline 2)

2/14/2023
finally found a way to do the pause menu, now just need to get it working

2/15/2023
"Quick" fix to the recurring buttons not binding issue, was mad, and now i just need to test to see if it worked

2/16/2023
got the pause menu and parts of the main menu working, as well as fixed some other minor bugs. there are buttons that do nothing in the pause menu, but those can be implemented on a later date

2/20/2023
made the puzzles only interactable if you are on that part of the level, began the process of building the project. stopped at souls cave for reapplying textures/materials to materials/meshes.... this is hell

7/11/2023
found a bad commit.

7/12/2023
re starting the building process.

7/13/2023
continuing the building process( packaging, then clearing a chunk of warnings)
.pak files do not push bc its too big
7/17/2023
reattached materials to meshes for modular fantasy pack, my meshes, and souls cave 
7/18/2023
fixed souls cave MI, M and MF files
7/19/2023
fixed rest of souls files and all of plant pack and my mesh files
7/20/2023
modular house, modcap basics, geometry,and indicator stuff
7/21/2023
final fixes
7/24/2023
added comments to c++ classes and puzzles
7/25/2023
adding comments to rest of blueprints and renaming assets
7/28/2023
Good news: got exe to work on another computer. Bad news, it requires the .Pak file that refuses to upload to the repo

7/31/2023
gathered intel on what i need to fix. realized it may be a bigger issue than i thought, so will need to merge wrist to main and create new branch

8/7/2023
fixed most of the bugs found in the initial build. the missing outlines were, for some unknown reason, offset. so, after no luck finding out why this was, i hard coded a fix to it. I added the hand meshes to the ignore list for the point and click system(may need to figure out how to add the widget menus). and fixed the TP issue, though its should be altered to match the users height.

8/8/2023
started on revamping the TP location indicator system. may not compile, but its a start

8/9/2023
cleared out most bugs

8/10/2023
wrap up bugs for new tp system. having trust issues, with unreal crashing, so i hope that it wont be a problem when i test it 

8/14/2023
that didn't work, so I'm reverting and checking the ship build

8/15/2023
checked the new ship build, fixed bugs related and will make a new ship tomorrow

8/22/2023
fixing issue with checking button, would have made a build, but stashing takes too long, so fixing a typo took too long. 

9/4/2023
checked ship 5, all clear, ready for pre-alpha