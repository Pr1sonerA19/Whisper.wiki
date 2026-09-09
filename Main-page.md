# Welcome to the Whisper Wiki!

Here you can find the definitions of each command/character in the current version of Whisper.

If you have any issues, please feel free to make a report!

# General information

Whisper is a esoteric coding language inspired by Brainfuck. It includes many more operations, and is generally more confusing. The core of the language is a belt-memory system. 

## What is the belt-memory system?
The belt-memory system starts your pointer at cell #0. You manipulate the position of your pointer using the characters `#`to move the pointer to the right, and `!` to move the pointer to the left. (Note: If you are at cell 0 and run `!`, it will modulate to cell #30,000, and vice versa). You then manipulate the value in the cells using the commands `-` to increase the value by 2, and `F` to decrease the value by 1.

# Characters

*`@` - Prints the value inside of the current cell via the ASCII values. E.x: If the value of the cell is 48, it will print "0".

*`&` - Moves the pointer 10 cells to the right.

*`3` - Moves the pointer 10 cells to the left.

*`-` - Increase the current cells value by 2.

*`F` - Decrease the current cells value 1.

*`+` - Receive input from the user. (Still testing)
*`)` - Sets the current cells value to 0.

*`(` - Stops the program with error code 1.

*`L` - Sets the current cells value to 9.

*`>` - Print the currently selected Cells number.

*`#` - Copies the value of the cell to the right and pastes it into the selected cell.

*`Y` - Switches the cell values with the cell to the right.

*`!` - Switches the cell values with the cell to the left.

*`o` - Copies the value of the cell to the left.

*`}` - Multiplies the current cell value by 2.

*`=` - Divides the current cell value by 2 then rounds to the nearest whole number.

*`[` Starts a loop. The loop with continue infinitely until the cell selected when the loop is started is equal to 0.

*`]` Ends the loop. If the starting cell is equal to 0, the loop will end.

