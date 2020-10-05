## Implementing Dialogue And Setting Up Rooms in room.py

# Creating a new room in room.py

This is actually incredibly easy, from here, you can define where your room will lead in which directions, dialogue, and of course, the room name. Below is a template that should help you get started on your room...

```
class template_room(Room): <-- edit the name of template_room to the JSON block name in rooms.json, but remove the "room." and "()" because they're
predefined
    def __init__(self):
        Room.__init__(self)
        self.first_visit  = True
        self.default_direction = 'You cannot go that way from here.'
        self.fileName = "room.scottage_inside()" <-- change this to the full JSON block name in rooms.json
        self.description = rooms['room.scottage_inside()']['dialogue']['area'] <-- only change the first part of this to the value of
"self.fileName"
        self.name = rooms['room.scottage_inside()']['area_name'] <-- only change the first part of this to the value of "self.fileName"
            
    @property
    def description(self):
        return self._description
        
    @description.setter
    def description(self, description):
        self._description = description
    
    def north(self): <-- You can have 4 blocks like this in your room, each of them leading to one of the 4 cardinal directions and a room.
        return {'movement': obj.example_room} <-- Set this to the name of the room class of the room you're moving to defined in this script, 
but remove the ()
```