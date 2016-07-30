The new forum is online now, so it's time to focus on getting the first room in a playable state for the first release.  A lot has been done already to work towards that goal, but there are still things that need to be done.

**Partially finished, but still needs attention:**  
* Script: Almost all of this is done now!  Feddlefew made an excellent script, that had indicators to the branches, so it was easy to plug into the system.  Now we just need text to display based on how far you got (if you angered Frontiersman and lost at the beginning, if you got Frontiersman to leave but angered Paul Bunyan before you interacted with the chair, and finally if you managed to escape).
* Walking animation for Lemming Woman: at this point, she only has a single frame for six directions.
* Code to plug everything together.  The basic idea is implemented, but it doesn't yet do anything past the dialog trees, except for allowing you to wander freely around the steel trap as Lemming Woman.
* The dialog trees for Frontiersman: they are now mostly hooked up.  The only thing that's left to add now, is the opening and closing scenes.
* The dialog trees for Paul Bunyan: these are in the codebase, but there is no code yet in place to play them.

**Not started, and needs to be done before release:**  
* Music. The first room is the steel trap, guarded by Mecha Paul Bunyan, with Frontiersman interacting via a television set and a mounted camera.  Either wild west style music or retro futuristic music would work here.
* Code to play the music
* Animation, or a comic strip style panel, that shows Mecha Bunyan swinging his axe at Lemming Woman, either in the chair, or with the chair on the ground (the latter will cut her ropes free)

**Would be great to have for R1, but can be saved for R2 if need be:**  
*The following are not trivial, so, while it would be preferable to have them at the first release, the release could be made without them.*  
* Animations for talking.  We need animations for Lemming Woman, Mecha Bunyan, and Frontiersman
* Code for displaying the talking animations

**Finished:**  
* Background art for the first room (including Mecha Bunyan, keeping guard, as part of the background)
* Engine framework in place for interacting with objects, walking around specified areas of a room (including behind objects), dialog trees, and changing rooms
* Puzzle Dependency Chart for the first room.  Thanks to Feddlefew's excellent script, this is now finalized.
* Splash screens in the intro with title and a made with Godot logo, with music by reidhcooper