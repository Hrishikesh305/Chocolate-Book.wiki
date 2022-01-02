> All Methods are listed under the files they are defined in

# inputManager
> this file contains methods that handle user input such as key presses and mouse down events.


## focusOnNext(currentId)
- Scope: `inside file`
- Use: It is used to find the id of the next cell in the main table so that the calling method (one that handles key presses) can shift the method to the cell having the returned id.
- It adds 1 to the "x-co-ordinate" and "y-co-ordinate" and returns it to the caller. please reference [the ID system of the tables](https://github.com/Hrishikesh305/Chocolate-Book/wiki/Table-Id-System) for more details. Note that it never changes the focus on its own it just returns the id of the next thing to focus. When the focus is in the last cell of the row, it returns the id of the first cell of the next row. when the focus is at the end of the table [the bottom-right cell] it returns the id of the top-left cell, i.e the first cell of the  table; preventing any errors.
## enterKeyRegulator(event)
- this event is called on when a event listener detects keydown or when another detects keyup. It regulates 3 things:
    1. Prevent enter key from inserting the newline charecter as long as shift key is not also pressed, and to call on the `focusOnNext` Method to find the id of the cell to focus on next and shift focus to that.
    2. Insert the newline charecter when shift key is also pressed [and not trasfer focus].
    3. Change focus and prevent inserting the charecter when the focus is shifted from an select field to a text field.
