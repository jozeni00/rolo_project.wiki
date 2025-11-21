# SCRUM Cycle Week 1 goals:
## Frontend: 

### Main menu with all options: 
Start New Game, Load Game, Options, Quit
Test case: Do all the buttons work?
Test case: if you click the button is there a visual feedback? does the button? work it load the scene after the button is pressed?
Test case: Does the 
Pause menu with all options
Test Case: Does the Pause Menu actually stop player inputs from moving the character?
Test Case: The buttons of the Pause Menu work?
Test Case: When returning to the main menu, the player and the room they are in are unloaded?
Test Case: Is there visual feedback for what option is selected

### Player movement
Dependency: Keybinds must be set up to an extent
Test Case: A right-facing sprite can be seen in the Test (Basic) Room Scene
Test Case: When the user inputs a “left” input, the sprite moves left 
Test Case: When the user inputs a “right” input, the sprite moves right and flips to face right. If the user then inputs a “left” input, the sprite then moves left and flips to face that direction once more.
Test Case: When the user inputs multiple inputs at the same time, the player will move in both directions simultaneously and flip to face the horizontal input If the input contains opposing directions that are pressed and processed at the exact same moment, those directions will effectively cancel and the player will not move or flip in either direction
Test Case: When the character is not moving, the “idle” or appropriate animation (sprite frames) is displayed.
Test Case: When the character is moving, the “walking” or appropriate animation is displayed.
all main menu buttons lead to a new window

## Backend:
### Character movement
Test Case: Pressing keybinds to move up, left, right, or down should move the character node to the corresponding direction by pressing a key.
Test Case: Holding directional input moves the character at a constant linear speed.
Test Case: Releasing directional input stops the character.

### Player save structure
Test Case: can the player change their data?
Keybinds
Test Case: Clicking on a keybind “button” will give some indication for user to know it’s waiting for input (removing current keybind)
Test Case: Clicking on a keybind button and then the user pressing a key will change the value of the keybind data object, from the save system, holding a string datatype of the key they pressed.
Test Case: Entering an existing key already binded to an action will not be accepted.
Test Case: Entering a key to be binded removes the previous keybind.
Test Case: Pressing a keybind button blocks other buttons from being pressed.

## VFX:
### Sprite sheets for player
Test Case: Player’s base sprites and animations are created.
Test Case: Player character/object has access to the player sprite sheet, and can change which sprite frame is being displayed.

### Basic room scene

## Application Dev:
### Game/system settings in main menu/pause menu include: brightness, sound/volume slider, resolution.
Sound
Test Case: The volume slider at 0 (left-most position) will not output any sound.
Test Case: The volume slider at 100 (right-most position) will output max volume.
Test Case: Slider positions and values translate linearly.

### Brightness
Test Case: Brightness slider at 0 and 100 will have dimmest and brightest visuals respectively while still allowing features to be distinguishable.

### Resolution
Test Case: Resolution scales with window size, 640x360 should have the same elements and information as 1280x720.
Test Case: All resolutions/window sizes are accessible within a dropdown menu.
Test Case: Selecting a resolution/window size will automatically update the window.
Test Case: Back/exit button will return to previous menu.
Dependency: Main menu, pause menu



Test Case:
Uploaded github, update every cycle
No detail, what it should do, and did it work or not?
Informal document
Retrospective notes:
Update same document.
What you plan to do, what we didn't do.




# SCRUM Cycle Week 2 Goals:
## Frontend:
main menu start game panel, contains 5 slots and new/load game buttons
clicking a slot will load the player into the game.
new game will overwrite the slot with a default slot file.
load game loads the slot with the current data the user has.
spawn in a random room.
exit button from main menu opens an "are you sure?" panel to quit the application.

## Backend: 
enemy npc, loads with random weapon/element. Enemy loads at random, either a sword or fire-infused sword, and random enemy sprite appearance.
rooms, weapons, spells, equipment, and NPCs are stored in a folder somewhere so the Frontend can use them. In organized fashion.
Combat mechanics (combat calculations, hit detection, sword combat, fire spell combat from fire infused sword)

## VFX: 
King Sharko Sprite
An idle animation exists for this boss
At least one attacking animation exists for this boss
A walking animation exists for this boss
A death animation exists for this boss
Forgotten Farm room Scene (darkworld)
A simple room design has been made to represent the farm
Decorative sprites exist to add more “character” to the scene
Example: Crops/Flowers associated with Death (This is the Dark World, after all)
Dodge 
Sword
Spritework exists for the sword itself
Attacking animations exist for the sword
An icon exists to be displayed for a visual representation of sword abilities and cooldown
Fire-infused Sword
Sprite overlay of the original sword
Fallen Farmer NPC Sprite
An idle animation exists for the Fallen Farmer
Fire burn effect
Elemental fire combat VFX, for M1 (left mouse button/ or equivalent) attack.
An icon exists to be displayed for a visual representation of fire abilities and cooldown
An animation exists for the fire attack(s)

## Application Dev:
Git Master (in charge of merging everything to development branch)


# SCRUM Cycle Week 3 Goals: 
## Frontend:
spawn in a random room.
Connect with backend stuff from previous cycles
make the player spawn in a darkworld room (with Fallen Farmer)
In the darkworld, have a path that leads to the king sharko room.
Talking to Fallen Farmer gives a quest to obtain the shark tooth.
Talking to Fallen Farmer with Shark Tooth in inventory gives the option to transport the player to overworld. 
Boss fight with King Sharko

## Backend: 
Finish missing tasks from the previous cycle.
Enemy loads at random, either a sword or fire-infused sword, and random enemy sprite appearance.
Entering a boss room displays boss health bar.
Inventory system.
Defeating King Sharko grants the King's Tooth to leave the Darkworld in inventory.
Parry and Dodge mechanics.

## VFX: 
Overworld room (random forest outside a fantasy kingdom)
King Sharko room.
Boss Health Bar
Hotbar Placeholder (nothing equipped)

## Project Leader: 
Git Master

