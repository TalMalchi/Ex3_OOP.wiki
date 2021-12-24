

The GraphInterface is implemented in DiGraph class: This class represents a directed weighted graph.

Each graph has vertices which are instances of the NodeData Class (each vertex has an ID and a position in 3D space), and edges, each of which has a source node, a destination node (thus creating a path between the two nodes) and a weight ("the cost of travel between the two nodes"). 
The edges are represented by a dictionary  of the format: {src: {dest: weight}}

### v_size()
Returns the number of vertices in this graph.

### def get_all_v()
Return a dictionary of all the nodes in the Graph. Each node is represented by: {id, NodeData}.

### all_in_edges_of_node()
Returns a dictionary of all the edges ingoing to a node with an ID received. Each edge is represented using by a dictionary of the format: {source_of_edge: weight}.

### all_out_edges_of_node()
Returns a dictionary of all the nodes outgoing from a node with an ID received, each node is represented by a dictionary of the format: {destination_of_edge: weight}

### e_size()
Returns the number of edges in this graph.

### get_mc()
Returns the current version of this graph, on every change in the graph, the MC should be increased. 

### add_edge()
Adds an edge to the graph. node_id1: represent the start node of the edge, node_id2: represent the end node of the edge. Returns true if the edge was added successfully, otherwise returns false.

### add_node()
Adds a Node to the graph. node_id1: represents the node id. Returns true if the node removed successfully, otherwise returns false.

### remove_node()
Removes a Node from the graph. node_id1: represent the node id.  Returns true if the node removed successfully, otherwise returns false. All (if any) edges connected to or from the node are also removed.

### remove_edge()
Removes an edge from the graph. node_id1: represent the start node of the edge, node_id2: represent the end node of the edge. Returns true if the edge removed successfully, otherwise returns false.