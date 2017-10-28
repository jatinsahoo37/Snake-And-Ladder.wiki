# _**Snake and Ladder Problem**_

**Problem Statement:** 
Given a snake and ladder board, find the minimum number of dice
throws required for a player to reach the destination or last cell from source or 1st cell and
display the winner.

**Description:**
Consider the following snake and ladder board.
In your game there are two players, let playerA and playerB, both should start from the base that
is from zero. Both of them should roll a dice one after another starting with playerA, accordingly
their positions are updated. If a player reaches a cell which is base of a ladder, the player has to
climb up that ladder and if reaches a cell is mouth of the snake, has to go down to the tail of
snake without a dice throw. The player reaches last cell first wins the game and if both reaches
last cell in the same round dice throw then it’s a tie.
 The player has no control over dice throw. Program should generate random number in
between 1 and 6 for every dice throw using the following statement:
                    **int x=1+(int)(Math.random()*(6-1+1));**
- You don't need to generate the snake and ladder board. You can consider only the
numbers on the board.
- You can consider two integer variables playerAPosition and playerBPosition to represent
cell positions of two players. Both should be initialized to 0 (zero), when game starts.
- In every iteration of the loop, both the players should throw the dice once each and
according to the output of dice throw their position should be updated.
- Again if a player reaches a cell which is base of a ladder, the player has to climb up that
ladder and if reaches a cell is mouth of the snake, has to go down to the tail of snake
without a dice throw, according to which their position should also be updated.
- The loop should run until any of the player not reached to destination cell.
- After the loop terminates your program should display total number of dice thrown by
each player and the winner's name.

**Points distribution:**

• [2 points] Write condition for loop

• [7 points] Write game logic

• [1 point] Write condition for a tie game
[Moreover you need to update the SnakeAndLadder.java file provided to you.]

**Sample Output:**

Input 2 player names

Sachin Sourav

Sachin throws 6

Sachin reaches to cell 6

Sourav throws 4

Sourav reaches to cell 4

Sachin throws 4

Sachin reaches to cell 10

Sourav throws 4

Sourav reaches to cell 8

Sachin throws 5

Sachin reaches to cell 15

Sourav throws 4

Sourav reaches to cell 12

Sachin throws 3

Sachin reaches to cell 18

Sourav throws 4

Sourav reaches to cell 16

Sachin throws 1

Sachin reaches to cell 19

Sachin reaches to mouth of a snake

Sachin goes down to position 7

Sourav throws 3

Sourav reaches to cell 19

Sourav reaches to mouth of a snake

Sourav goes down to position 7

Sachin throws 2

Sachin reaches to cell 9

Sourav throws 5

Sourav reaches to cell 12

Sachin throws 2

Sachin reaches to cell 11

Sachin reaches to base of a ladder

Sachin climb up to position 26

Sourav throws 1

Sourav reaches to cell 13

Sachin throws 1

Sachin reaches to cell 27

Sachin reaches to mouth of a snake

Sachin goes down to position 1

Sourav throws 6

Sourav reaches to cell 19

Sourav reaches to mouth of a snake

Sourav goes down to position 7

Sachin throws 3

Sachin reaches to cell 4

Sourav throws 2

Sourav reaches to cell 9

Sachin throws 4

Sachin reaches to cell 8

Sourav throws 4

Sourav reaches to cell 13

Sachin throws 4

Sachin reaches to cell 12

Sourav throws 5

Sourav reaches to cell 18

Sachin throws 4

Sachin reaches to cell 16

Sourav throws 6

Sourav reaches to cell 24

Sachin throws 4

Sachin reaches to cell 20

Sachin reaches to base of a ladder

Sachin climb up to position 29

Sourav throws 2

Sourav reaches to cell 26

Sachin throws 6

Sachin reaches to cell 29

Sourav throws 6

Sourav reaches to cell 26

Sachin throws 6

Sachin reaches to cell 29

Sourav throws 1

Sourav reaches to cell 27

Sourav reaches to mouth of a snake

Sourav goes down to position 1

Sachin throws 5

Sachin reaches to cell 29

Sourav throws 4

Sourav reaches to cell 5

Sourav reaches to base of a ladder

Sourav climb up to position 8

Sachin throws 4

Sachin reaches to cell 29

Sourav throws 4

Sourav reaches to cell 12

Sachin throws 6

Sachin reaches to cell 29

Sourav throws 2

Sourav reaches to cell 14

Sachin throws 1

Sachin reaches to cell 30

Sourav throws 6

Sourav reaches to cell 20

Sourav reaches to base of a ladder

Sourav climb up to position 29


Total number of dice throws made by each player is 19

Sachin is the winner...