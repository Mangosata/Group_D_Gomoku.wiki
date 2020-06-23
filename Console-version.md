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

 ![compile](data/01.png)