# Welcome to the Bracket-Edit wiki!

This is a tool I created to essentially, generate a bunch of text files to be used in OBS "Read from text" operation.
Everything should be fairly self explanatory but that's why this wiki page exists to explain what's what.

## Setup Area
In this box you'll find two options to play with, Visible Groups and Folder Location. Visible Groups will toggle the visibility of the groups located below this box to either show 1, 2 or 4 groups (3 is not included because with this being used at a "Top 8 bracket" tool having 3 groups doesn't happen typically). As for folder location by clicking on the "..." button you'll be asked to select a folder. This is where all of your created text files will go into.

## Player Add, Player List, Clear Buttons and the Scoreboard (Right side)
On the right side of the screen is where all of you player names will be shown as they are added from the text box above. As well as a function to clear players and scores from everywhere on the app. The "ScoreBoard" button will pop up a new window which will be gone over in detail later.

* Simply type a name into the box in the top right corner of the app and click the button that says 'Add'. This name will be added to both the 'Current Player List' as well as each of the drop-downs next to all the 'Name's. 
* The 'Clear Players' and 'Clear Scores' buttons will do as stated, the first clearing ALL names from the 'Current Player List' as well as the same drop-downs mentioned before. The 'Clear Scores' button will reset the value of the small text box in the center back to "0" and reset its actual default to "0" as well (turns out if you only do the first clicking on the '+' or '-' affects the old value).

## Name Box, Score Box and Exporting
Simply put this is the area where you want to write data to be saved to your txt files.

* The Name boxes that line the left of this group are dropdowns that should only include items that are present in the 'Current Player List'. Whenever you type into this field it will suggest items that are available within its dropdown menu.
* The Score box is the small text box surrounded by two buttons '+' and '-'. This field _should_ only accept numbers and by clicking on either button will either add or subtract 1 from the value within the box. You can also just type in the number but I just figured to add buttons anyway.
*The 'Set File Names' button will, when clicked, bring up a series of file selection windows, each corresponding to the fields of this group in this order: Player 1 Name, Player 1 Score, Player 2 Name and Player 2 Score. These boxes are on lines 2 and 4 of each group and are READ ONLY so only through using this button will the boxes get the file name needed.
* The 'Export' buttons will, when clicked and once both the 'Folder Location' and file names for the group are filled, write the data of the Names and Scores to the location given, that being 'Folder Location'+filename.txt.