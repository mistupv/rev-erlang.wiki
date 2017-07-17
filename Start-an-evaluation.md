## Load file

To load an Erlang file (*.erl).  
To do this, select the "File" item from the menu bar, then select "Open" (as in the image).
This will open a file dialog where you can select the Erlang file which contains the function that you want to evaluate.

Once you select the file, the application will try to compile the Erlang code:
* If the compilation is succesful, it will show the Core Erlang code in the Code tab.
* Otherwise, it will show a message error in the status bar (bottom bar).

## Start evaluation

To start an evaluation, you have to:
* Select a function from the dropdown menu "Funs".
* Write the arguments for the function application.
* Push the `START` button.

The arguments must be written as Erlang terms, and separated by commas.
The following arguments are examples of input arguments:
* Atoms: 'hello'
* Numbers: 
* Tuples: {} 
* Lists:


