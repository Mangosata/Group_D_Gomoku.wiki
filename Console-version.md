## Functions
****
- **put_stone_logic(float x, float y, int player)**: 
  - Control the logic of putting stones. Check if stone is overlay. If not, put it. @Return: 1 is not overlay, 0 is overlay. If player 1 is playing, set the value to 1. If player 2 is playing, set the value to 2. If the mouse clicking is not in the board area, do nothing.

- **check_winner(int board_array[ROW][COL], int player)**: 
  - Check the condition of win and who wins the game