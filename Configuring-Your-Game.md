# Configuring The Game

## Setting Custom Properties

Setting a custom window title, game name, geometry, starting room, and save file name + path is probably something many of you will be doing pretty quickly into development. I have made it incredibly easy for this to be accomplished. In your text editor, go to `engine/options.json`.  Below is a breakdown of what each value changes:

```
{
    "saveData": {
        "fileName": "py.dos", <-- Changes the name of the save file. The save file saves the name of the current room defined in rooms.json
        "filePath": "saveData" <-- Changes the name of the folder that the save file will be placed in.
    },

    "defaultValues": {
        "startingRoom": "room.scottage_inside()", <-- Defines the name of the room to start the game in
        "windowGeometry": "600x400", <-- Changes the window width*height
        "windowTitle": "PyDOS 1.0.0", <-- Changes the window's title
        "gameName": "PyDOS" <-- Changes the in-engine DOS title
    }
}