- [Functions](#functions)
- [How to run this version and the tests](#how-to-run-this-version-and-the-tests)
- [Game Flow](#game-flow)
## Functions
****
- ### put_stone_logic(float x, float y, int player): 
  - **@Description:** Control the logic of putting stones. Check if a stone is overlay. If not, put it. 
  - **@Input:** float x, float y, int player
  - **@Return:** 1 is not overlay, 0 is overlay. If player 1 is playing, set the value to 1. If player 2 is playing, set the value to 2. If the mouse clicking is not in the board area, do nothing.

- ### check_winner(int board_array[ROW][COL], int player): 
  - **@Description:** If there is a winner, it should be the last value of PLAYER, because the value of the PLAYER has changed once in draw_stone.
  - **@Input:** board_array[ROW][COl]. 
  - **@Return:** 1 has a winner, 0 is no winner. Check if there is a winner. If there is a winner, it should be the last value of PLAYER, because the value of the PLAYER has changed once in draw_stone.

## How to run this version and the tests:

**GCC compiler is required**

To run the program, Use this link to get the instructions : 
[Run the Console Version](https://github.com/Mangosata/Group_D_Gomoku/tree/console_version#how-to-use-it)

To run the tests, Use this link to get the instructions :
[Run the tests in Console Version](https://github.com/Mangosata/Group_D_Gomoku/tree/console_version#how-to-run-the-tests)

## Game Flow:

1. **Compiling the code:** 

Code can be compiled by using the command as below:
``` bash
make all
```

![01](https://user-images.githubusercontent.com/65630771/85466580-23d3af80-b578-11ea-8fec-808175ad09a7.png)

It will create create objects in the **build** folder and executable file named "**main_game**" in the **bin** folder. 

2. **Running the code:** 

To run the program, the following command is needed to be used:
``` bash
./bin/main_game
```

![02](https://user-images.githubusercontent.com/65630771/85466682-46fe5f00-b578-11ea-9d9b-2ff5d4a7c47d.png)

The program will start. Since **Gomoku** can be played on both 15x15 and 19x19 size boards, User will required to input either 1 or 2 depending upon the board size selection choice. 

3. **Selection of Board Size:** 

 - If the user inputs number other than 1 or 2, It will ask user to enter valid numbers.

![02b](https://user-images.githubusercontent.com/65630771/85466757-5b425c00-b578-11ea-9dd3-e4e7fa651b60.png)

 - In the case user inputs valid value, the program will generate respective board and display it as shown below:

![03](https://user-images.githubusercontent.com/65630771/85466816-6e552c00-b578-11ea-9237-19228807b642.png)

At this stage, a random number generator will give the first turn to either **Player 1** or **Player 2**.

4. **Turns:**

 At this time, the game has started. Players will be asked to input the coordinates, that are row number and column, where they want to place their stone. User are required to enter the row and column in the range of (0 to board_size-1) 

 - In the case the player enters **out of range value**, the program will ask player to enter valid coordinates as shown below:

![04](https://user-images.githubusercontent.com/65630771/85466881-7f05a200-b578-11ea-99b3-a7f28b78d91f.png)

 - Once the player had entered a valid coordinate, the program will ask another player to play the move.

![05](https://user-images.githubusercontent.com/65630771/85466914-87f67380-b578-11ea-8abe-1f5229f51aff.png)

Here as you can see in the picture below, **Player 1** is assigned with "**X**" and **Player 2** with "**O**"

![06](https://user-images.githubusercontent.com/65630771/85466935-8d53be00-b578-11ea-8189-1669c190fb04.png)

 - In the case a player enters an **already used coordinate**, it will display "**!! The coordinates has already been used !!**" and ask player to enter a different coordinate.

![07](https://user-images.githubusercontent.com/65630771/85466955-92187200-b578-11ea-975c-97fc7ca5e0b7.png)

 5. **Victory:**

If any player accomplish 5 signs (stones) a straight line, it could be horizontal, vertical or diagonal, it will declare the winner.

![08](https://user-images.githubusercontent.com/65630771/85466956-92187200-b578-11ea-9063-9930580d3396.png)

After 10 seconds, it will close the program.