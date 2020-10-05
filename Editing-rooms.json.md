## Editing rooms.json

### Information On The File

The entire game's dialogue system is written in a JSON format to make it incredibly easy to parse through. 
> Important note: In order to add line breaks (enter characters) into your dialogue, use the * character (example: `string1*string2butwithalinebreak**string3has2linebreaks`

### Adding Custom Dialogue To rooms.json

* Step 1: Open rooms.json in your text editor

* Step 2: Change the values of the template below to what you would like to the room's function name in room.py (don't worry! you can define something even if it doesn't exist yet! We'll go over making rooms in another page. Just make sure you keep the `room.` at the start of the json block definition and the `()` at the end.

### Template Room
```
    "room.template_room()": {
        "area_name": "template room",

        "dialogue": {
            "area": "lorem ipsum*quidolor set amet"
        }
    },