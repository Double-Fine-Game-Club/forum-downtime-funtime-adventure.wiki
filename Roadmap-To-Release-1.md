The new forum should be coming in the next few days, so it's time to focus on getting the first room in a playable state for the first release.  A lot has been done already to work towards that goal, but there are still things that need to be done.

Partially finished, but still needs attention:  
* Script: Feddlefew's basic plot outline is in place as the test for the dialog trees, as is text for interaction with the objects, and an alternate line to test the branching of the dialog tree system.  At this point, we just have the setup that brings Lemming Woman into Frontiersman's lair.  We need lines to distract Frontiersman (to get him to leave the room, so you can talk to Mecha Paul Bunion), to anger Frontiersman (leading to demise), and to anger Mecha Bunion (leading to your release, if you interacted with the chair, otherwise it will lead to death).  We also need text to display based on how far you got (if you angered Frontiersman and lost at the beginning, if you got Frontiersman to leave but angered Paul Bunian before you interacted with the chair, and finally if you managed to escape).
* Walking animation for Lemming Woman: at this point, she only has a single frame for six directions.
* Puzzle Dependency Chart for the first room.  The main puzzle is there, but we need to work in the dialog options, once the dialog is written.

Not started, and needs to be done before release:  
* Music. The first room is the steel trap, guarded by Mecha Paul Bunian, with Frontiersman interacting via a television set and a mounted camera.  Either wild west style music or futuristic music would work here.
* Code to play the music
* Animation, or a comic strip style panel, that shows Mecha Bunion swinging his axe at Lemming Woman, either in the chair, or with the chair on the ground (the latter will cut her ropes free)

Would be great to have for R1, but can be saved for R2 if need be:  
*The following are not trivial, so, while it would be preferable to have them at the first release, the release could be made without them.*  
* Animations for talking.  We need animations for Lemming Woman, Mecha Bunion, and Frontiersman
* Code for displaying the talking animations

Finished:  
* Background art for the first room (including Mecha Bunion, keeping guard, as part of the background)
* Engine framework in place for interacting with objects, walking around specified areas of a room (including behind objects), dialog trees, and changing rooms