

The GraphInterface is implemented in DiGraph class: This class represents a directional weighted graph.

Each graph has vertexes- that implemented by class NodeData (each vertex has position), and edges. 
Each edge has a source node and a destination node, which means this edge creates a path from source to destination.
Every edge has a weight that represents the "cost" of using this edge during a path.

The edges represent by a dictionry --> {src{dest: weight}}

### v_size():
returns the number of vertices in this graph.
### def get_all_v():
 return a dictionary of all the nodes in the Graph. Each node is represented by: {id, NodeData}
### all_in_edges_of_node(): 
 return a dictionary of all the nodes connected from NodeData id1. Each node is represented using a pair (key,
 weight).
### all_out_edges_of_node():
return a dictionary of all the nodes connected to (src) NodeData ,each node is represented by: (dest, weight) --> {src:{dest, weight}}  
### e_size():
Returns the number of edges in this graph. 
### get_mc(): 
Returns the current version of this graph, on every change in the graph, the MC should be increased. 
### add_edge():
Adds an edge to the graph. node_id1: represent the start node of the edge, node_id2: represent the end node of the edge. Return true if the edge removed successfully, else False
### add_node():
Add a Node to the graph. node_id1: represent the node id. Return true if the node removed successfully, else False
### remove_node():
Removes a Node from the graph. node_id1: represent the node id.  Return true if the node removed successfully, else False
### remove_edge():
Removes an edge from the graph. node_id1: represent the start node of the edge, node_id2: represent the end node of the edge. Return true if the edge removed successfully, else False