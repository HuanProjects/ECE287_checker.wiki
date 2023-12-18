The main idea this game is build around is that the board is divided into 64 square with the following axis
<img width="674" alt="Screen Shot 2023-12-17 at 11 19 16 PM" src="https://github.com/HuanProjects/ECE287_checker/assets/153384890/38a9f6b2-40f9-4838-9655-05ecc211452e">

(The image can be found at https://www.britannica.com/topic/checkers)

Using the defined axis we can have the board as a big array of values using the following formula:
[{first 3 bit is the x axis, second 3 bit is the y axis}] board = {first bit is to check if this square has a checker piece( 1 means yes ), second bit  check what is the color of the piece (1 means red, 0 means white), this check if the piece is a king(1 means yes)}.

For context this is how the board is declared within the module: reg [63:0]board[2:0]. This choice of board set up is inspired by a github project by a fpga chess project by Kevin Wu and Alex Allsup.

With this background we can dive deep into what are the modules for. 

## main.v 
This is the main module used to instantiate all the submodules. Here is where we divide the clock from 50 Mz to 25Mz, as well as defining a 7 segment display show whose turn is this. 


## vga_driver.v

This module is used to generate the following for the VGA output: 
* horizontal and vertical location of the counter
* horizontal and vertical sync for the VGA output. 

This module uses a 25 MHz clock to function. 

## display.v
This is the main module used to design the look of the project on the screen. 
* By using inequality functions of both x and y we can define areas where x and y is allowed to have a certain RBG values
* This module divides the board into the 8 segments of x and y using the inequality functions (for example, if 0< horizontal count < 57, x = 1). This method is especially useful (using the given example of x = 1) when we can color the entire column if X = 1. 
* For squares and rectangles, they are simply drawn using a one variable power of one inequality function. 
* For shape like a circle, we will use the circle function where (x - center)^2 + (y - center)^2 < r^2 to fill the inside the circle with the parameter of r and center at a picked value. 

## input_debouncer.v

This is a debouncer that is used to debounce the select button. We do not debounce the push buttons as they are debounced according to the manual of the De2-115 board. 

## game_logic.v
This section can be divided into the following sections (the order does not follow the exact order inside the code but it will follow an order that makes more sense for the explanation purposes): 

* Board Initialization: this is where the board is initialized and written. in the initial state, the board is initialized piece by piece and at each location using the same formula as above to determine if a piece is there or not, what is the color of the piece and if it is a king or not. Then we can write a certain location specific pieces. Here is where we take care of the promotion condition for both the red and white piece. 

* Game state & turns: Here I implement a finite state machine with the following order, piece selection, move, create new piece, delete capture piece and delete old piece, idle and then switch player. The description of what each state do is describe in its title. However, there are a few note for how the fsm implemented which significantly impact how the game play. One is that if you pick a piece, and then try to move it to an illegal piece, it will be looping the move state. This technically means that if you pick a piece, you will have to move it and there is no other option. Also, the fsm only switch player when you have no other jumpable space in the turn if you did a jump earlier that turn, else you will keep jumping to all legal spaces. 

* Legal move location: This create a register with the size of 28 bits where each 7 bits has the following information (1 bit answer if a location is moveable, and the last siz bits answer where is the movable spot) of the top left, top right, bottom left, bottom right respectively. This algorithm is initially implemented in a much shorter version in the form of "if <this is red> || <this is a king> then give the location of the top interactable spaces, if <this is white> || <this is a king> then give the location of the bottom interactable spaces". One problem of this approach is that when verilog found that a piece is a red king, it will entirely skips the second part that it is supposed to implement. So we instead has the logic as below "if <this is a king> then ... else if <this is a red piece> then ... else ..."

* Legal move logic: This is where I implement to check if a piece is a moveable space. Initially, the logic is as following "if <there is a legal move in this quarter> && < if the selected location match the legal move> || <... similar logic for the rest of the pther quarter> then this is a legal move." However, I could not debug what is going behind the scene which I used the same logic to draw my possible moves. Thus, due to the limited I have left, I opt for another option, which is useable but is not too reliable. It goes as follow. If (<changes in x_axis > == <changes in y_axis>) && <changes in x_axis == 1> thus we made a legal move.  If (<changes in x_axis > == <changes in y_axis>) && <changes in x_axis == 2> thus we made a legal jump. else it is illegal. The two problems with this is that pieces can jump over empty spaces and it can jump on top of another piece and delete it. This works only if players follow and click on where it is the legal moves drawn on the spaces.

* Wining game logic: this will run a for loop and count the number of each color left, if any color's number of piece become 0, the other one will win. 

## cursor_control.v

* Cursor logic is implemented using a finite state machine where the x and y value only change by 1 when we press on the button and then release it. 
* Selected piece, this is a simple register that remember the selected piece location in the axis of x and y.
