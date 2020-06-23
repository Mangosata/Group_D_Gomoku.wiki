## Introduction

- For the console version, we provide two sizes of the board which are 15 * 15 and 19 * 19. For the graphic version, we only provide 19*19 board size.
****
## Global variables
- extern int START_PLAYER_GAME
- extern int PLAYER
- extern int PAUSE_GAME
- extern int WINNER_FLAG
- extern int BOARD_ARRAY[ROW][COL]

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

- ### put_stone_logic(float x, float y, int player): 
  - **@Description:** Control the logic of putting stones. Check if a stone is overlay. If not, put it. 
  - **@Input:** float x, float y, int player
  - **@Return:** 1 is not overlay, 0 is overlay. If player 1 is playing, set the value to 1. If player 2 is playing, set the value to 2. If the mouse clicking is not in the board area, do nothing.

- ### check_winner(int board_array[ROW][COL], int player): 
  - **@Description:** If there is a winner, it should be the last value of PLAYER, because the value of the PLAYER has changed once in draw_stone.
  - **@Input:** board_array[ROW][COl]. 
  - **@Return:** 1 has a winner, 0 is no winner. Check if there is a winner. If there is a winner, it should be the last value of PLAYER, because the value of the PLAYER has changed once in draw_stone.
