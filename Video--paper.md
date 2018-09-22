# RetroGame wiki!
***
Game: 
# Street Fighter V (2016) 
# Elements we plan to abstract away: 
***
* The complexity of character art
* The complexity of background environments
* The complexity of sounds and music
* 3D graphics
* Complex fighting combinations & movements including jumping, grabbing, and combo moves (at least for the baseline)
* The complexity of input combinations and controls
* The story line such that it will be very limited or non-existent

# Goals
*** 
## Must Have: 
* Background environment and setting,
* Life bar,
* 2x fighters,
* 1x Punch Move, 
* 1x Block Move,
* 2x Sounds effects (block/successful punch), 
* Losing/Winning Screen,
* Start Menu,
* Basic Enemy Fighter AI,

## Nice to have:
* 5+ Fighter choices with moves unique to them
* Character movement (Left <-> Right)
* Additional Attacks (High punch, mid punch, low kick)
* Additional Sound Effects
* Incremental opponent difficulty
* Basic reactionary movements (knocked back when punched)  
* Timer

## Extra: 
* Life recovery per fight won 
* Transition of fighters 
* More complex opponent AI 
* Advanced reactionary movements (fall down)
* Attack specific Blocks (High block, mid block, low block)
* Throw action to counter blocks
* Different damage output depending on attack  


# Development Plan 
***

LOGIC:

* Basic Game Framework (Draw, Process Input, Update) Loop
* Game State Implementation (Health, Win/Lose Conditions, Character Stance, etc.)
* Connect character and environment graphics to game state/logic (change/draw scene with respect to changing game state)      
* User input and corresponding changes to game state
* Opponent AI
* Additional behaviors (Ducking, Left/Right Movement, Kicking, others)
* Additional game logic and effects (Improve AI, Enrich Experience) 



GRAPHICS

* Basic Art (background, fighter, menu, health bar, fighting stance graphics, etc)       
* Linking of character and environment graphics with game state and logic (input for punch initiates graphic sequence)      
* Improving and adding to graphic design (make background, character, movement, etc. look better)



SOUND
* No/Basic Background music
* Basic sound effects for successful blocks and hits



GAMEPLAY
* Human player versus computer AI
* Round win condition - get opponent to 0 health
* Game win condition - Beat all opponents consecutively 



INTERFACE
* One button to punch, one button to block
* No movement (initially)
* Extra implementation:
    - left and right buttons to move
    - up and hit/block button to hit/block high
    - down and hit/block button to hit/block low




# Summary
***

At a minimum, we plan to design at least one background environment in which combat will take place. We hope to create relatively large characters who engage in combat with one another, one of which is player controlled. The user will be able to win and lose matches and the combat screen will provide health indicators and other relevant game state information. The environment and character art, as well as its animation, will be simple to begin with and will be improved as time permits. We hope to incorporate sound effects that cue on successful strikes and blocks and play a simple background music track at the same time. At minimum, the users will have the ability to punch and block with their character and will most likely be able to move horizontally within the environment. As we near completion of these minimal criteria, we will attempt to add features that enrich the experience. These include, but are not limited to, improved environment and character art, additional combat moves (kick, duck, jump), increasing levels of AI difficulty, and progression through difficulty levels, automatic character reactions to being struck or blocking, and improved animation of character movements.

The development process will be composed of two sub-processes. The graphic development process and the game logic development process. The graphic development process will necessarily include designing character art, background environments, and designing character animation frames. These are baseline requirements and this will likely be done quickly and with low-fidelity so that other baseline development goals can be pursued. The game logic development process will include outlining of a main game loop framework and function design. We will begin by implementing a game state and testing its functionality. We will progress to rendering of the essential elements of the game state to the screen such as whether the user is in the start menu or a match, their remaining health, their position, etc. We will then progress to collecting user input and using that to change the game state. The game state and user input will then be connected to the graphic and auditory representation so that when a user presses the strike key for example, the character responds with a strike and the sound for a strike is played. From this point, we will implement basic AI control of the adversary and likely reach a fine tuning stage where we ensure that the game is working as expected. It will be necessary that the user can win and lose matches, that the health bars and HUD information are accurate and the game processes input and runs as expected. At this point, our baseline will be reached and we can begin to implement more advanced features such as stronger computer-controlled adversaries, progression through levels, and overall quality of the character and environment design and animation.