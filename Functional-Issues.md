# Bugs/Errors
Upon testing of the original Battleship application in VB, several functional issues were found.
## Issue #1
Mouse position not interpreted properly when interacting with gameboard during initial setup phase. Game interprets mouse position as being 3 grid tiles further up than it is. This impacts the use of other UI elements in the setup phase, i.e. when the rotate/randomise/start buttons above the grid are clicked, the grid will try to place a ship at where it perceives the mouse position to be.

## Issue #2
Vertical placement button during initial setup phase cannot be pressed. This at the moment can be circumvented by using the up-arrow key instead. 