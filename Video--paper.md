# RetroGame wiki!
***
Game: 
# Street Fighter V (2016) 
# Elements we plan to abstract away: 
***
* The diversity of fighters looks (aka Art)  
* 3D graphics
* Complex fighting combinations & movements including jumping, grabbing, and combo moves
* The complexity of background environments 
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
* Additional Sound Effects
* Incremental opponent difficulty
* Basic reactionary movements (knocked back when punched)  
* Timer

## Extra: 
* Life recovery per fight won 
* Transition of fighters 
* More complex opponent AI 
* Advanced reactionary movements (fall down)

# Development Plan 
***
                                    Start
                                   /     \
           LOGIC                                            GRAPHICS 
             |                                                 |                                                     
     Basic Gameplay Loop                 Basic Art (background, fighter, menu, health bar)
    (Draw, Input, Update)                                      |
              |                                                |
              |                                                |
 Character movement functionality             connecting fighter graphics with logic
      (punches, kicks)                    (input for punch initiates graphic sequence)      
    Gather input from user                                     |
              |                                                |
        Opponent AI                                            |
 Games State Implementation                                    |
(sound effects, health, lose/win conditions)                   |
              |                                                |
  Implementing additional behaviors                            |
  Additional game logic and effects             Improving and adding to graphics

