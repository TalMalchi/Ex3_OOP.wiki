 _**Shortest Path Distance & Shortest Path:**_   
These two algorithms use Dijkstra's Algorithm. Although this algorithm has the same runtime as the Floyd–Warshall Algorithm, it has a much better space complexity.
The function returns a hashmap containing a two-valued double array for each node. The array stores the shortest distance from the source node to the current node, and the previous path from the source node.
With this information we can easily deduce the desired results.

 _**Center:**_  
This algorithm finds the node which minimizes the maximum distance of all nodes from it.
The function iterates the nodes and (using Dijkstra's Algorithm mentioned above) finds the maximum distance. Out of these values the minimum is chosen. The function returns the node's ID.

**_Travelling Salesman Problem (TSP):_**
The function receives a list of nodes (cities) to visit, and returns the shortest path so that all nodes are visited at least once.
After much consideration, a greedy algorithm was used to implement this. For each node visited we check which of the other nodes is closest in distance, and go to it. The action is repeated until there are no nodes to visit.