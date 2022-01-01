> Right now, there is no feature to develop plugins. however, this contains the plans for its development.
# Expected structure
All plugins should be written in JavaScript (or python- which is being considered for Back End), which inserts or changes HTML and CSS on execution; making it easier to implement. 
## Expected working of the plugin
All of the values of variables in CSS and per-defined JavaScript (like padding, margin, etc.) will be listed in a `.txt` or other such file, for the plugin to change. Another such file will also contain the names of all plugin files, which will be read and executed by a Script in the HTML; after which another file (or the same file) will implement the text file.