# RetroGame wiki!
***
Game: 
# Street Fighter V (2016) 
# Abstraction elements of the game: 
***
* remove diversity of fighters looks (aka Art)  
* remove jumping, grabbing, and combo moves, and powerups
* 3D graphics
* multiple maps 
* Complex fighting combinations & movements
* remove the complexity of background and moves 
* Reduce the number of buttons used for gameplay
* Story plot 


# Goals
*** 
## Must: 
* Background,
* Life bar,
* 2x figthers,
* 1x Punch Move, 
* 1x Block Move,
* 2x Sounds effect (Block/succesful punch), 
* Losing/Winning Screen,
* Menu/Land Page,
* Basic Fighter AI,

## Nice to have:
* 10x Fighters,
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
1. -Basic Order Architecture                              1. Basic Art (background, figther, Menu)
    (Draw,User input, Update)                                       |
                    |                                               \/
                    \/                                    2. Implementation of all elements in the gameplay 
2. - Character Movement func.                                       |
        (punch, kicks)                                              \/
   - Input from user handlers                             3. connecting fighter graphics with logic
                    |                                        (aka connecting all logic)
                    \/                                              |
3. - AI for fighter                                                 |
   - Games Flags (health,reactions,etc.)                            |
   - sounds effects                                                 |
                    |                                               |
                    \/                                              |
4. - lose/win conditions                                            |
   - Health bar Decrease                                            |
                    |                                               |
                    \/                                              |
5. - More behaviors                                                 \/
   - Addition game affects                                 4. Improving and adding graphics

