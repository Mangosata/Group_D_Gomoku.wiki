- [Macros](#macros)
- [Global Variables](#global-variables)
- [Functions](#functions)
- [How to run this version and the tests](#how-to-run-this-version-and-the-tests)
- [Flow Chart](_edit#flow-chart)
- [Game Flow](#game-flow)
  * [Compiling the code](#1-compiling-the-code)
  * [Running the code](#2-running-the-code)
  * [Selection of Board Size](#3-selection-of-board-size)
  * [Turns](#4-turns)
  * [Victory](#5-victory)

## Macros
- ### #define PATTERN_SIZE 5
  - **@Description:** It defines the number of elements in a straight line required to win the game
- ### #define NUMBER_OF_PATTERNS 4
  - **@Description:** It defines the number of total patterns in which a player can win.
## Global Variables
- ### int pattern[NUMBER_OF_PATTERNS][PATTERN_SIZE][PATTERN_SIZE]
  - **@Description:** The **pattern** array is defined as a global variable because it will consume more resources if it will generate the arrays every time while using the winner function

## Functions
****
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


## How to run this version and the tests:

***

**GCC compiler is required**

To run the program, Use this link to get the instructions : 
[Run the Console Version](https://github.com/Mangosata/Group_D_Gomoku/tree/console_version#how-to-use-it)

To run the tests, Use this link to get the instructions :
[Run the tests in Console Version](https://github.com/Mangosata/Group_D_Gomoku/tree/console_version#how-to-run-the-tests)

## Flow Chart:

***
![Flowchart](https://user-images.githubusercontent.com/65630771/85488534-74f59a80-b59c-11ea-825d-62aaaf0e945d.jpg)


## Game Flow:

***

### 1. **Compiling the code:** 

Code can be compiled by using the command as below:
``` bash
make all
```

![01](https://user-images.githubusercontent.com/65630771/85466580-23d3af80-b578-11ea-8fec-808175ad09a7.png)

It will create create objects in the **build** folder and executable file named "**main_game**" in the **bin** folder. 

### 2. **Running the code:** 

To run the program, the following command is needed to be used:
``` bash
./bin/main_game
```

![02](https://user-images.githubusercontent.com/65630771/85466682-46fe5f00-b578-11ea-9d9b-2ff5d4a7c47d.png)

The program will start. Since **Gomoku** can be played on both 15x15 and 19x19 size boards, User will required to input either 1 or 2 depending upon the board size selection choice. 

### 3. **Selection of Board Size:** 

 - If the user inputs number other than 1 or 2, It will ask user to enter valid numbers.

![02b](https://user-images.githubusercontent.com/65630771/85466757-5b425c00-b578-11ea-9dd3-e4e7fa651b60.png)

 - In the case user inputs valid value, the program will generate respective board and display it as shown below:

![03](https://user-images.githubusercontent.com/65630771/85466816-6e552c00-b578-11ea-9237-19228807b642.png)

At this stage, a random number generator will give the first turn to either **Player 1** or **Player 2**.

### 4. **Turns:**

 At this time, the game has started. Players will be asked to input the coordinates, that are row number and column, where they want to place their stone. User are required to enter the row and column in the range of (0 to board_size-1) 

 - In the case the player enters **out of range value**, the program will ask player to enter valid coordinates as shown below:

![04](https://user-images.githubusercontent.com/65630771/85466881-7f05a200-b578-11ea-99b3-a7f28b78d91f.png)

 - Once the player had entered a valid coordinate, the program will ask another player to play the move.

![05](https://user-images.githubusercontent.com/65630771/85466914-87f67380-b578-11ea-8abe-1f5229f51aff.png)

Here as you can see in the picture below, **Player 1** is assigned with "**X**" and **Player 2** with "**O**"

![06](https://user-images.githubusercontent.com/65630771/85466935-8d53be00-b578-11ea-8189-1669c190fb04.png)

 - In the case a player enters an **already used coordinate**, it will display "**!! The coordinates has already been used !!**" and ask player to enter a different coordinate.

![07](https://user-images.githubusercontent.com/65630771/85466955-92187200-b578-11ea-975c-97fc7ca5e0b7.png)

### 5. **Victory:**

If any player accomplish 5 signs (stones) in a straight line, it could be horizontal, vertical or diagonal, it will declare the winner.

![08](https://user-images.githubusercontent.com/65630771/85466956-92187200-b578-11ea-9063-9930580d3396.png)

After 10 seconds, it will close the program.