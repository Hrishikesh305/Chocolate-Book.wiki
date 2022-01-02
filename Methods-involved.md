> All Methods are listed under the files they are defined in

# inputManager
> this file contains methods that handle user input such as key presses and mouse down events.


## focusOnNext(currentId)
- Scope: `inside file`
- Use: It is used to find the id of the next cell in the main table so that the calling method (one that handles keypresses) can shift the method to the cell having the returned id.
- each cell in a table has its "co-ordinates" in this case, the x-co-ordinate is the short form of the data type its column is handling, and its y-co-ordinate is its cardinal order [note the first cell in a column has its order as "0"