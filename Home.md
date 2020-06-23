Welcome to the Group_D_Gomoku wiki!

## Getting Started
- [Getting Started with Gomoku](https://github.com/Mangosata/Group_D_Gomoku/wiki/Getting-Started-with-Gomoku)
## Information
- [Change Log](https://github.com/Mangosata/Group_D_Gomoku/wiki/Change-Log)
## Functions
#### Flow Chart
![Flow Chart](https://user-images.githubusercontent.com/65630771/82983175-a4c17a80-9fbd-11ea-94b6-db4f7af32326.PNG)
- [Mode Select](https://github.com/Mangosata/Group_D_Gomoku/issues/7): In this function, the player will select the mode between Man v/s Man and Man v/s Machine. In Man v/s Man, two players play their moves turn by turn. Whereas in Man v/s Machine mode, the player will play against trained software agent.
- [Board Size](https://github.com/Mangosata/Group_D_Gomoku/issues/11): This will allow the player to choose the size of the board. Two options will be provided: 19x19 and 15x15.
- [Game Beginning](https://github.com/Mangosata/Group_D_Gomoku/issues/10): All the working function will be inside this plus some additional functionalities will be provided such as Exit, Surrender, Return.
- [Player (1) Move](https://github.com/Mangosata/Group_D_Gomoku/issues/8): A simple function which will take x and y coordinate values from player and pass 1 as value to the function [Update Board](https://github.com/Mangosata/Group_D_Gomoku/issues/14)
- [Player (2) Move](https://github.com/Mangosata/Group_D_Gomoku/issues/13): Similarly the [Player (1) Move](https://github.com/Mangosata/Group_D_Gomoku/issues/8) function, this will pass -1 to the [Update Board](https://github.com/Mangosata/Group_D_Gomoku/issues/14) function
- [Computer Move](https://github.com/Mangosata/Group_D_Gomoku/issues/12): A computer agent will choose the coordinates for the move and call [Update Board](https://github.com/Mangosata/Group_D_Gomoku/issues/14) function
- [Update Board](https://github.com/Mangosata/Group_D_Gomoku/issues/14): An input with two parameters(one for x coordinate and another for y) from the user will be taken in player move function. This function will check if the coordinates provided by the user are already used or not. In the case of not being used, the function will save the coordinates and write the value, 1 or -1 based upon the player's turn, in an array to further check if the coordinates are used. In the case where the coordinate is used, it will print "This place is already occupied" to the user.
- [Winner Check](https://github.com/Mangosata/Group_D_Gomoku/issues/9): After every turn, this function will check if there are similar numbers are in a straight line vertically or horizontally or diagonally, if there is it will print the winner's name and break the Game Process Function and hence the user will be taken back to Game initialization Function.
- [Is Board Full](https://github.com/Mangosata/Group_D_Gomoku/issues/6): It will check whether the array for updating coordinate values is reached is limit or not. If it has reached its limit, it will give a message "No more Space, Tie!!!".
****
## Console version
- [Console version](https://github.com/Mangosata/Group_D_Gomoku/wiki/Console-version)
## Graphic version
- [Graphic version](https://github.com/Mangosata/Group_D_Gomoku/wiki/Graphic-version)
## Game process
After running our game, the first thing you can see is our interface. You can not play the game until you click the **_Player vs Player_** button. When the **_Player vs Player_** clicked, the game start, and the player can put stones on the board. If one player wants to surrender, he can click the **_surrender_** button and it shows a winner message. When players need to do other things and they do not want to give up the game, they can click the **_pause_** button then no one can put stones anymore. When players do not want to play the game, they can click the **_quit_** button and the game will exit.