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

### display_temp_text()
The function to display a text which is received as input to the screen at given coordinates. As implemented, the text should always be back on white background  (could easily be adapted to work otherwise). The function returns the timestamp of when the text was displayed (used to show the text for n number of seconds).

### draw_graph_nodes()
A function to plot all vertices of the graph to the screen as black full circles, as well as the name of each node (its ID) beside it on the graph.

### draw_one_edge()
A function to draw a single edge of the graph, given its source and destination coordinates. The edge shall be an arrow (as it is a directed graph). The plotting is done by normalizing the coordinates received, plotting the line, and plotting the arrow. As we do not want the arrow to be inside the the node itself, thus making it visually unpleasant, we have decided to shorten the length of the edge by the radius of the node, thus the arrow to point at the node while beside it.

### draw_graph_edges()
A function to iterate over all graph edges and call the function to plot them.

### init_gui()
The main function of the class. It contains the logic of the GUI, the initialization of relevant instances of various classes, the timer from which the graph is redrawn after a certain number of seconds had passed (the temporary texts and markings are removed), as well as the while loop of the GUI (from which the checks for events are performed, as well as the actions taken upon a certain event).