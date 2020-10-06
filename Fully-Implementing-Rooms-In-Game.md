# Fully Implementing Rooms In-Game

## Editing obj.py

> Make sure you're looking at obj.py while reading this section!
### Editing The Main Room Definition Values
Make sure you're looking at the section labeled "Room Definitions".
> This section will be a dark green in VS Code

Once you're there, you'll see the first 3 rooms are already defined. They should look something like this: `scottage_inside  = room.scottage_inside()`
If not, look for a section of the page that looks like that.

What you're going to do from here is write the following in this format: `roomclass_name = jsonblock_name`

Great! You're ready to read the section below now.

### Editing The Values in Inventory Map
Add the room class name (minus the end parentheses) in a format like the following under the section of the inventory map list titled "Rooms" (will have a hashtag in front of it- in VS Code, it will be a dark green, which makes it easier to spot). Make sure you put it underneath the current bottom value, and make sure that current bottom value - `'your_roomclass': [],`

## Editing term_main.py

### Editing Possible Save Names
Unfortunately, this game engine has limitations in terms of calling functions, so we have to add to a list in the actual terminal script. 

Look for a section titled "Possible Save Names"

> In VS Code, this section will be a dark green

This part is actually relatively easy, all you have to do is the following: `"jsonblock_nameinquotes": jsonblockname_outofquotes,`

> Example: `"room.template_room()": room.template_room(),`

That's it! Your new room is now implemented in-game! But don't just take my word for it, try it yourself!