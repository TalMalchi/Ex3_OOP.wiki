[![GUI Presentation](https://img.youtube.com/vi/_WQcKC-WY7I/0.jpg)](https://www.youtube.com/watch?v=_WQcKC-WY7I)
Click the image!<br>

After running the plot_graph() method of the GraphAlgo instance, the GUI is shown on the screen. Below, we shall describe how to use this GUI, although it should not be difficult to figure out for most users, as most of the actions needed to be taken are described on the GUI itself.<br><br>

Upon the appearance of the GUI, the graph from the instance of GraphAlgo is displayed, along with several buttons on the top left hand corner of the screen, as can be seen above:

### Load
This button allows the user to load any json file by using the popup window that appears, and if the file is supported, be able to present it to the user visually as the initial graph was shown.

### Center
The center button runs the center() algorithm of the instance of GraphAlgo which is currently displayed. The algorithm finds the center point of the graph. The maximum distance of the node which was found is printed to the screen for 4 second. The Vertex itself is enlarged and coloured red on the display of the graph itself.

### Shortest Path
The Shortest Path button allows the user to view the shortest path between two vertices of the graph. After pressing the button, the user is prompted with a text box for two values, separated by space. The two values are the two IDs of the nodes, for which the shortest path is desired (the first ID entered shall be the source node and the second the destination node. If a different number of values is entered, or they are incorrect, an appropriate message is shown. If the input is acceptable, the algorithm is run. The distance travelled is printed to the screen, and the shortest path between the two nodes is coloured red for 4 seconds.

### TSP
The TSP button allows the user to input several IDs of vertices, and the shortest path that leads through all the nodes is shown. Similarly to the shortest path button, the user is prompted for input of a list of IDs of nodes, separated by spaces. If the input is incorrect, a message is displayed. If the input, however, is correct, the TSP algorithm is run, the distance travelled is printed to the screen, and the path travelling through all the nodes is coloured red.