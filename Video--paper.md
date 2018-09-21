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
* 5+ Fighter choices,
* (Extra Fighting moves),
* Character Moves (Left <-> Right),
* (Extra Sound Effects),
* Incremental Fighting level,
* Reaction Movements (basic - Few) 
* Timer,

## Extra: 
* Life recovery / Fight 
* Transition of figthers 
* Full functional Fighter AI 
* Reaction Movements (Advance - More) 

# Development Plan 
***
                                        Start
                                       /     \
               LOGIC          /                       \       GRAPHICS 
                    /                                              \
                   \/                                              \/
first)   Basic Order Architecture                              first) Basic Art (background, figther, Menu)
    (Draw,User input, Update)                                       |
                    |                                               \/
                    \/                                    second) Implementation of all elements in the gameplay 
second)   Character Movement func.                                       |
        (punch, kicks)                                              \/
    Input from user handlers                             three) connecting fighter graphics with logic
                    |                                        (aka connecting all logic)
                    \/                                              |
three)  AI for fighter                                                 |
    Games Flags (health,reactions,etc.)                            |
    sounds effects                                                 |
                    |                                               |
                    \/                                              |
quatro)   lose/win conditions                                            |
    Health bar Decrease                                            |
                    |                                               |
                    \/                                              |
cinco)   More behaviors                                                 \/
    Addition game affects                                 quatro) Improving and adding graphics

