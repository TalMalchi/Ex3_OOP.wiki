This class was implemented using a parent class "GraphAlgoInterface", which was received as part of the assignment. The purpose of this class is to implement different algorithms (to be momentarily described) which can be used by a weighted directed graph. The more basic methods of the class shall not be described as insignificant.

## Basic Algorithms
### load_from_json():
Most of the graphs on which we have worked were taken from a json file, representing the vertices and the edges of the graph. This function loads and saves a graph (receiving a relative path to the json file) into an instance of the class. Examples of json files can be seen in the "data" directory of the repository.

### save_to_json():
Conversely to the previous function, this function's purpose is to save a graph to a json file of the same format as the one received, for the purposes of reusability.<br>

## More complex Algorithms
The following following algorithms use [Dijkstra's Algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm). Although this algorithm has the same runtime complexity as the [Floyd–Warshall Algorithm](https://en.wikipedia.org/wiki/Floyd%E2%80%93Warshall_algorithm), it has a much better space complexity, which could be crucial when dealing with large graphs.

### Shortest Path Distance & Shortest Path:
The first slightly less trivial function is the finding the shortest path between two nodes which are received as input. The shortest path is to be determined using weights of edges passed, rather than their amount. This is done using the the algorithm mentioned above, as it is exactly its purpose.
The function returns two values. The minimal distance (sum of weights) of the path and a list of nodes to specify the path itself, where the first node in the list is the source node, and the last node in the list is the destination node. As expected, each node must have a direct edge to its successor.

### Center:
The next algorithm is the most time consuming among the others. Its purpose is to find the center of the graph, meaning finding the node which minimizes the maximum distance from all other nodes. The function iterates the nodes and (using Dijkstra's Algorithm mentioned above) finds the maximum distance. Out of these values the minimum is chosen. The function returns the node's ID and the it's maximum distance.

### Travelling Salesman Problem (TSP):
The final algorithm is a variation on the [standard TSP](https://en.wikipedia.org/wiki/Travelling_salesman_problem). The function receives a list of nodes (cities) to visit, and returns the shortest path so that all nodes are visited at least once. After much consideration, a greedy algorithm was used to implement this. For each node visited we check which of the other nodes is closest in distance, and go to it. The action is repeated until there are no nodes to visit. The values returned are the list of cities in the correct order of visitation to minimize the distance travelled, and the distance travelled in total to visit all the nodes.