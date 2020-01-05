### this class implements the interface graph.


### Addition to the interface:

we use 3 hashMap to build a new data structrue of graph.

first hashMap contains the nodes(vertex)~>HashMap<id, node_data> HashNode.

second and Third contains the edges. the data of the the hashMap is a hashMap~> <src, HashMap<dest, edge_data>> HashEdge

3 counters for MC,node size,edge size.


### methods:

This interface represents a directional weighted graph.
The interface has a road-system or communication network in mind - and support a large number of nodes (over 100,000).
The implementation based on an efficient compact representation (NOT be based on a n*n matrix):

public node_data getNode(int key)~> return the node_data by the node_id, null if none.

public edge_data getEdge(int src, int dest)~> run in O(1) time.
return the data of the edge (src,dest), null if none.

public void addNode(node_data n)~>run in O(1) time.
add a new node to the graph with the given node_data.update node size

public void connect(int src, int dest, double w)~>run in O(1) time.
Connect an edge with weight w between node src to node dest.
check if the src == dest, if so no need to connect.
check if the src exist,check if the dest exist,if not return Runtime Exception. else create a new edge. update edge size 


public Collection<node_data> getV()~>run in O(1) time.return a pointer (shallow copy) for the collection representing all the nodes in the graph. using a HashMap function that return collection.

public Collection<edge_data> getE(int node_id)~>run in O(1) time.
return a pointer (shallow copy) for the collection representing all the edges getting out of the given node (all the edges starting (source) at the given node).using a HashMap function that return collection.

public node_data removeNode(int key)~>run in O(n) time.Delete the node (with the given ID) from the graph -and removes all edges which starts or ends at this node. if the node exist delete all egde the node is src or dest. updata edge size. delete the node .update node size.


public edge_data removeEdge(int src, int dest)~>run in O(1) time.Delete the edge from the graph. remove the edge if exsit from the HashMap. update edge size

public int nodeSize()~>run in O(1) time.return the number of vertices (nodes) in the graph.

public int edgeSize()~>run in O(1) time.return the number of edges (assume directional graph).

public int getMC()~>return the Mode Count - for testing changes in the graph.



 