All of the users edits are handled by `inputmanager.js` containing event listeners for `keyup`, `keydown`, `focusout` and `mouseup`; to detct changes in textboxes[divs], date fields, select fields etc. 


# Updating Textfields
To avoid excessive updating, the text field's information is only updated when the enter key is pressed. The enter key does not add a new line to the textbox, but instead moves the cursor/focus to the next cell, or if it is the end of the row, to the next row [first field]. To add a newline character in the textbox, just press shift with enter.
> The entering feature has only been partially developed. As of now, it prints the updated value onto the console, along with the ID. It doesn't sent it to the back end. If you are seeing this, it still hasn't been fixed. Also a feature to save/sync the interface with the database periodically is being considered. A mannual Save button might also be added later.

Note that pressing shift+enter will not save the edit, as it is supposed to only add a newline character. Same for any other key other than `Enter`.
# Updating Date Fields
Since Date values were not working like the text fields, a seperate event listener, `focus out` had to be used. It only updates when the focus moves to another element.
# Updating Select fields
Select fields update when arrow keys are used, when the mouse is used, or enter is pressed.


