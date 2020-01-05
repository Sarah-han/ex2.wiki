### this class implements the interface graph_algorithms

### methods:

This interface represents the "regular" Graph Theory algorithms including:
 * clone();
 * init(String file_name);
 * save(String file_name);
 * isConnected();
 * double shortestPathDist(int src, int dest);
 * List<Node> shortestPath(int src, int dest);

public void init(graph g)~>Init this set of algorithms on the parameter - graph.  enter the graph you want to use the algorithm on.

public graph copy()~>Compute a deep copy of this graph.create a new graph and add all the node and edge of the original graph.

public void init(String file_name)~>Init a graph from file.enter the graph you want to use the algorithm on from a file.

public void save(String file_name)~>Saves the graph to a file. craete a new file txt that contain the graph data.

public boolean isConnected()~>Returns true if and only if (iff) there is a valid path from EVREY node to each other node.
take the start node and enters him and his neighbor to a Linked List. remove the peek node and enters the neighbor of the first in the list. the purpose is to close a circle with the first node (we save his data). if a circle i complete the graph is connected return true. else return false.the algorithm the function is based on is https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm

public double shortestPathDist(int src, int dest)~>returns the length of the shortest path between src to dest.
use the shortestPath function and compute the weight. if not found return -1.

public List<node_data> shortestPath(int src, int dest)~>returns the the shortest path between src to dest. see https://en.wikipedia.org/wiki/Shortest_path_problem. we use the same idea of the isConnected() function for visiting all nodes in the graph,but while visiting each node we update the Weight and save which node gave us the Weight. after visiting all the nodes we go to the dest, enter the list who gave him the weight. go to this node and enter the list who gave him the weight and so on until the src. we revers the order to return the list in the right order. if way is not found return null.

public List<node_data> TSP(List<Integer> targets)~>this TSP Method Would check if the List of Targets given is "isConnected" and then Would return approximately the shortest Path Between all targets list, if there is duplicates in targets list it would count all the duplicates as one because we need to pass all the dots of the list min one time and it doesnt matter if some node key is given 10 times or just one because we already pass on him once.
 if there is no Exist short path or the targets List in not connected, the Method return null.
 Method receive targets List of Integer src--> n1-->n2-->...dest. 
return an approximately the shortest path between given targets list
