- [Macros](#macros)
- [Global Variables](#global-variables)
- [Function](#function)
- [How to run this version](#how-to-run-this-version)

## Macros
- ### #define PATTERN_SIZE 5
  - **@Description:** It defines the number of elements in a straight line required to win the game
- ### #define NUMBER_OF_PATTERNS 4
  - **@Description:** It defines the number of total patterns in which a player can win.
****
## Global Variables
- ### extern int START_PLAYER_GAME
  - **@Description:** nitialize the status of start, 0 means not start yet, -1 means game over, 1 means game started.
- ### extern int PLAYER
  - **@Description:** Initialize the player, it should be player 1 (black) first.
- ### extern int PAUSE_GAME
  - **@Description:** Initialize the status of pause, 0 means not pause.
- ### extern int WINNER_FLAG
  - **@Description:** Initialize the winner status, 0 means no winner yet.
- ### extern int BOARD_ARRAY[ROW][COL]
  - **@Description:** Initialize the board array, 0 means no stone, 1 means player 1's stone, 2 means player 2's stone.

****
## Function

- ### close_window(GtkWindow *window, cairo_surface_t *surface):
  - **@Description:** Quit the game and close the window.

- ### reset(void):
  - **@Description:** Clear the board and reset all the global variables to initial value.

- ### button_start_player(): 
  - **@Description:** When clicked, start the player vs player game. Player 1 (black) first, in the meanwhile, this button will be locked.

- ### button_surrender(GtkWidget *window,GtkWidget *box,GtkWidget *label1,GtkWidget *frame1,int argc, char*argv[]): 
  - **@Description:** When clicked, the current player will lose. In addition, The program will then display another player is winner message.

- ### button_pause(GtkWidget *pause): 
  - **@Description:** When clicked, the game will be paused, no player can put the stone and the pause button will change to resume button. Clicked again, the player can put stone again and the resume button will change to pause button.

- ### clear_surface(void): 
  - **@Description:** Initialize the surface to white.

- ### gboolean configure_event_cb(GtkWidget *widget, GdkEventConfigure *event, gpointer data): 
  - **@Description:** Create a new surface of the appropriate size to store our scribbles

- ### gboolean draw_board(GtkWidget *widget, cairo_t *cr, cairo_t *cr1, cairo_t *cr2, cairo_t *cr3, gpointer user_data): 
  - **@Description:** Draw the board with background color. The board has an 18 * 18 size and the background color is off-white.

- ### draw_stone(GtkWidget *widget, gdouble x, gdouble y): 
  - **@Description:** Draw the black stone and blue stone, player 1 is black, player 2 is blue.

- ### gboolean button_press_event_cb(GtkWidget *widget, GdkEventButton *event, gpointer data): 
  - **@Description:** Handle button press events by putting a stone, depending on which player is playing now. The button-press signal handler receives a GdkEventButton struct which contains this information. If mouse clicks near the intersection, and only when xflag and yflag both satisfy the requirements, put the stone on the board.

- ### GtkWidget *create_button(GtkWidget *button_box): 
  - **@Description:** Create 4 buttons to select the mode.

- ### activate(GtkApplication *app, gpointer user_data): 
  - **@Description:** Generate the graphic window. This function is the principle of GTK 3.0, it will be called in main.c

- ### int select_board_size(void)
  - **@Description:** This function is made for the console version where in this function an input will taken from to select the board size. User will have to input "1" if user want to play on 15x15 board or "2" if user want to play on 19x19 board. The returned value is the board size, the function will return 15 or 19 depending upon the user's input.
  - **@Input:** void
  - **@Return:** It will return the **board size**, that would be either 15 or 19.

- ### void display_board(int board_size, char board[][board_size])
  - **@Description:** This function is for console version, where the board is displayed in "-", "X" and "O" signs.
      - "-" represents the empty block
      - "X" represents the black stone
      - "O" represents the white stone
  - **@Input:** int board_size, char board[][board_size]
  - **@Return:** It returns nothing. It displays the board on terminal

- ### void player_move(int board_size, char board[][board_size], int player_name)
  - **@Description:** This function will take coordinates' value (i.e. row number and column number) from the user and check if the inputted coordinates are within defined range or not. After that, it will call update_board () to check if the coordinated are already occupied or not.
  - **@Input:** int board_size, char board[][board_size], int player_name
  - **@Return:** It returns nothing. It takes care of validity of player's move and store the player's move in the board, if everything goes perfectly.

- ### void generate_patterns(void)
  - **@Description:** This function will generate the 4 different patterns that will be used for checking the status of victory. In the game of Gomoku, a player can win if he/she has 5 same color stones in any of the below 4 cases:
     1. Vertical 	(90 degrees)
     2. Horizontal	(0 degrees)
     3. Diagonal 	(45 degrees)
     4. Diagonal 	(135 degrees)
  - **@Input:** void
  - **@Return:** It returns nothing but it stores patterns in global variable patterns that can be used in other functions.

- ### int update_board(int row, int column, int board_size, char board[][board_size])
  - **@Description:** This function is used to check if the coordinated are used before or not. This function returns an integer. If the returned integer is 1, the permission to update the board coordinate's value will be declined. Otherwise if the returned integer is 0, the permission to update the board coordinate's value will be granted.
  - **@Input:** int row, int column, int board_size, char board[][board_size]
  - **@Return:** If '0' is returned that means the permission to update the board is granted and if '1' is returned, the permission to update the board is declined.

- ### void is_full_board(int board_size, char board[][board_size])
  - **@Description:** This function will check if all the spaces on the board are filled. In the case all the spaces are filled, the function will declare the match as a TIE.
  - **@Input:** int board_size, char board[][board_size]
  - **@Return:** Nothing

- ### int check_winner(int board_size, char board[][board_size], int player_name)
  - **@Description:** After every turn, this function will check if there are similar numbers (representing the similar colour stones) are in a straight line vertically or horizontally or diagonally. If there is a straight line, it will print the winner's name.
  - **@Input:** int board_size, char board[][board_size], int player_name
  - **@Return:** It returns '1' in case there is no winner.

- ### void delay(float number_of_seconds)
  - **@Description:** It creates a delay in seconds
  - **@Input:** float number_of_seconds
  - **@Return:** It returns nothing. The program does not leave this function until defined number of seconds passes.

****
## How to run this version
Firstly, you need to open the root folder and open the terminal. Then use this command line:
```bash
make
```
Then, you will have graphic.o, game_logic.o, button_logic.o in the build folder and main file in the bin folder.

Next, enter the following command in the terminal:

```bash
./main
```
After that you can run the game.
### Flow Chart
![](https://img-blog.csdnimg.cn/20200624090306486.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzIzMjI5ODk5,size_16,color_FFFFFF,t_70)