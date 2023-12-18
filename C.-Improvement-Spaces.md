### Immediate improvements
## Major Improvements
* It is the debug problem in the game logic. If we got the logic that checks if the selected location match with one of the potential move location, it will solve the existing bugs. Also I do still want to keep the logic where it check if it is a jump or a normal move as it will simplify the work for inside the finite state machine. 

## Medium size improvements
* Add a more customed winning screen for each player. It can use the existing square and axis defined to draw a one or two depending on who wins. However, design is up to the designers' artistic vision. 
* Make a different design for the king piece instead of using yellow. This can be implemented using a combinations of inequality equations for a rectangle for the bottom, and three triangles on top. 

## minor size improvements
* Rescale the elements on the screen as the side of the circle seems to be very much pointy and the cursor is not even on all side. This is explained due to the odd number in the side of a square making numbers is smaller to one side.

### Longer term project: 
* Implement a (simple) checker bot : This idea can be achieved by implementing the folowing components: 
> * a move generator: this will find all the possible move, 
> * move evaluation: A winning position can be defined as the number of piece difference after N many moves. The number can be picked accordingly. Also since checker is rather less complicated than other games like chess this an engine with a depth of 4 or 5 will be more than perfect. 
> * move implementation: pick the best move and move the piece. The best move can be found using a max function to compare the given values in the move evaluation steps.