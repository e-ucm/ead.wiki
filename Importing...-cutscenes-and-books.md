###Introduction
In eAdventure 1.X, cutscenes were a sort of special type of scenes that were not interactive. As opposed to scenes, cutscenes could not have interactive elements at all: exits, active areas, references to items, set items and characters, were all left for scenes only. 

So to speak, cutscenes were meant to provide a reduced version of something like 'PowerPoint'. They were a feature to put some expositive, non-interactive content into the games. There were two types: 
* **slidescenes**: A set of slides (full screen images) that the player navigates one after the other.
* **videoscenes**: A full-screen video.

All cutscenes had some common properties:
* _ID_: The internal ID of the cutscene, used internally by the eAdventure game engine and editor to add cross-references to the cutscene across the game.
* _Documentation_: This field was used only as a way to take notes for the game author. It had actually no effect at all in the game.
* _Name_: An internal name for the cutscene for documentation purposes. It had also no use in the game.
* _Configuration for the end of the cutscene_: Told the eAdventure game engine what to do once the cutscene was done. There were three options:
    * _go-back_: Launches the immediately previous scene run in the game. It is important to note that for this purpose only scenes, and not previous cutscenes, were considered. If when a cutscene with the "go-back" option is launched no scene was previously run in the game, the eAdventure 1.X game engine provided an error and the execution of the game finished abruptly.
    * _new-scene_: Launches any other scene or cutscene (including itself).
    * _end-chapter: Ends the current chapter and makes the game move on to the next one.

###How it was (the old eAdventure model)
```
<!ENTITY % cutscene "videoscene | slidescene">

<!ELEMENT videoscene (documentation?, effect?,resources+, name, ( end-game? | next-scene* ))>

<!ATTLIST videoscene
	id ID #REQUIRED
	start (yes | no) "no"
	next (end-chapter | go-back | new-scene) "go-back"
	idTarget IDREF #IMPLIED
	destinyX NMTOKEN "400"
	destinyY NMTOKEN "300"
	transitionTime CDATA "0"
	transitionType CDATA "0"
	canSkip (yes | no) "yes"
>

<!ELEMENT slidescene (documentation?, effect?,resources+, name, ( end-game? | next-scene* ))>
<!ATTLIST slidescene
	id ID #REQUIRED
	start (yes | no) "no"
	next (end-chapter | go-back | new-scene) "go-back"
	idTarget IDREF #IMPLIED
	destinyX NMTOKEN "400"
	destinyY NMTOKEN "300"
	transitionTime CDATA "0"
	transitionType CDATA "0"
>
```

###How it is imported (to the new eAdventure game scheme)