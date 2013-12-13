###Introduction

###How it was (the old eAdventure model)

###How it is imported (to the new eAdventure game scheme)

## eAdventure 1.X DTD fragment
```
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

## eAdventure 2.0 JSON Schema