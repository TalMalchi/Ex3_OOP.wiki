As part of the assignment, we were tasked to create a UI for the Program which we created. As such, it should include functionality to use the algorithms which we have implemented. In our UI, we have used buttons to add such functionality. Below are the functions which were used to create said UI, and for each an explanation on how they were implemented:<br>

## Button Class
This class represents, not surprisingly, a button. It stores, for every instance its properties, such as the text it displays, the font, its position on the Cartesian coordinate system etc. Besides this data, it contains two functions to help organize the code:

### show()
A method to show the button on the surface.

### click()
A function to check if the button has been clicked, returning a boolean value as the answer.
<br>


## InputField Class
This class represent a box where text can be written to and saved from by the program. It, too, stores the necessary data in order to properly present the input fields on the UI, as well as functionality to help work with them.

### handle_event()
This function helps determine if any action has been taken to interact with the box. If it was clicked, it becomes active, meaning text can be written into it. If a click occurs not in the area of the box, it becomes inactive, disabling the ability to interact with the text. When Active, it records every key typed and checks what kind of key it was. If the enter key was pressed, it saves the text recorded up to now and sends it onward for future analysis. If the backspace key is pressed, the string recorded shortens by one character from the end (as could be expected). If any other key is pressed, it is added to the string.

### update()
If the text which was typed exceeds the size of the text box as assigned by default, the text box lengthens to encapsulate the whole text. This Functions checks for just such an occurrence, acting accordingly.
<br><br>

## GraphGUI/GUI Class
This class is the main class of GUI, containing most of its logic and functionality.

### init()
This function is the wrapper function for the GUI class, serving as the bridge between graphAlgo and GUI, creating an instance of the GUI class and calling its init method.

### normalize x/y()
These two functions perform the same role for the two axes. Given current size of the screen and the size of a min and max position values of nodes, they scale the positions of nodes to fully fill all available space.

### distance()
A function to calculate the distance between 2 points on a 2D space.

### get_away_from_edge_of_screen()
This function performs the role of keeping the labels of nodes away from the edges of the screen, thus overlapping and going outside the visible area.

### drawArrowForEdge()
The function to draw an arrowhead given the source and destination points of the arrow-to-be. This is done by drawing a small rectangle on top of the destination point in the direction where it is supposed to be pointing.

### quadratic()
The function to help solve quadratic equations. Given the A, B, C values as in the well known equation, the function returns the two values which are the result of said equation.
