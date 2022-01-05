> All Methods are listed under the files they are defined in

# inputManager
> this file contains methods that handle user input such as key presses and mouse down events.


## focusOnNext(currentId)
- Scope: `inside file`
- Use: It is used to find the id of the next cell in the main table so that the calling method (one that handles key presses) can shift the method to the cell having the returned id.
- It adds 1 to the "x-co-ordinate" and "y-co-ordinate" and returns it to the caller. please reference [the ID system of the tables](https://github.com/Hrishikesh305/Chocolate-Book/wiki/Table-Id-System) for more details. Note that it never changes the focus on its own it just returns the id of the next thing to focus. When the focus is in the last cell of the row, it returns the id of the first cell of the next row. when the focus is at the end of the table (the bottom-right cell) it returns the id of the top-left cell, i.e the first cell of the  table; preventing any errors.
## enterKeyRegulator(event)
- this event is called on when a event listener detects keydown or when another detects keyup. It regulates 3 things:
    1. Prevent enter key from inserting the newline charecter as long as shift key is not also pressed, and to call on the `focusOnNext` Method to find the id of the cell to focus on next and shift focus to that.
    2. Insert the newline charecter when shift key is also pressed (and not trasfer focus).
    3. Change focus and prevent inserting the charecter when the focus is shifted from an select field to a text field.
## The other change detectors
### ifSelectInput()
- This is used when the mouse is used to change the value of the select field. When the event `mouseup` happens, this prints the value on the console (It will save the value to the spreadsheet later)
### arrowKeySelection()
- This is used to record the change in value when the up and down arrow keys are used to change the value of the select field.
### onLostFocus()
- This is used to record the change in value of date fields when the focus is no longer on them; as for some reason, the `mouseup` doesn't detect this change in value when the mouse is used to select the value.
---
# Output Manager
## ⭐change table()
> This variable is a global variable who's value is a function. It can be accessed by any script attached to the home.html file.
- Even though this function accepts no arguments, it changes the innerHTML of the table element after reading the value of `currentWindow` (a global variable), which contains the name of the current window that should be active. Look at the [List of Global Variables](https://github.com/Hrishikesh305/Chocolate-Book/wiki/Global-Variables) for more details.
- It first inserts the required headings of the table, then starts a loop which inserts as much as rows defined by the `numberOfRows` (global variable).
## implementInfoset
> Currently this only works for the orders(home) window.

- This function displays information passed to it in the form of arrays as rows in the current table.
- This is indended to work with another function which pulls data from spreadsheets and passes it on to this.