# Basic Description of GUI
The entire interface (as of now) is written with HTML, CSS and JavaScript. On opening the `index.html`, you will find a navigation bar on the side, a heading below which there is a search bar, some action buttons, and a large table. The table contains details about orders, which can be directly edited by clicking on them.
<br><br>
[Image of the home screen](https://github.com/Hrishikesh305/Chocolate-Book/blob/main/Home-Page.png)

# Internal Structure
## Visual
The Skeleton of the GUI is designed with pure HTML and CSS, Except for the rows of the table which is inserted dynamically into the HTML through the JavaScript file: `output manager.js`; which is in charge of handling all the output of data. The information (as of now) is planned to be stored in the spreadsheet format; so it can be easily edited and used. The output script is only expected to run when the HTML is reloaded, or when it launches as it is only needed then.
## Code
However, all of the users edits are handled by `inputmanager.js` containing event listeners for `keyup`, `keydown`, `focusout` and `mouseup`; to detct changes in textboxes[divs], date fields, select fields etc. 
