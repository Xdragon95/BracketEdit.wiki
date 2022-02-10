# Welcome to the Bracket-Edit wiki!

This is a tool I created to essentially, generate a bunch of text files to be used in OBS "Read from text" operation.
Everything should be fairly self explanatory but that's why this wiki page exists to explain what's what.

## Player Add, Player List and the Clears (Right side)
Starting with the right side of the screen is where all of you player names will be shown as they are added from the text box above. As well as a function to clear players and scores from everywhere on the app.

* Simply type a name into the box in the top right corner of the app and click the button that says 'Add'. This name will be added to both the 'Current Player List' as well as each of the drop-downs next to all the 'Name's. 
* The 'Clear Players' and 'Clear Scores' buttons will do as stated, the first clearing ALL names from the 'Current Player List' as well as the same drop-downs mentioned before. The 'Clear Scores' button will reset the value of the small text box in the center back to "0" and reset its actual default to "0" as well (turns out if you only do the first clicking on the '+' or '-' affects the old value).

## Name Box, Score Box and Exporting
Simply put this is the area where you want to write data to be saved to your txt files.

* The Name boxes that line the left of this group are dropdowns that should only include items that are present in the 'Current Player List'. Whenever you type into this field it will suggest items that are available within its dropdown menu.
* The Score box is the small text box surrounded by two buttons '+' and '-'. This field _should_ only accept numbers and by clicking on either button will either add or subtract 1 from the value within the box. You can also just type in the number but I just figured to add buttons anyway.
* The 'Export' buttons will, when clicked, bring up two save dialogs one after the other. The first one will ask where you want to save the NAME of the line you're on whereas the second will ask you where you want to save the SCORE of the same line. The 'Export All' button will essentially do the same thing but bring up 8 total prompts with labels reminding you which name and score you're currently saving.