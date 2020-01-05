### this class implements the interface edge data.

### methods:

The interface represents the set of operations applicable on a 
directional edge(src,dest) in a (directional) weighted graph:

public int getSrc()~> return The id(int) of the source node of this edge

public int getDest()~> return The id(int) of the destination node of this edge.

public double getWeight()~> return the weight(double) of this edge (positive value).

public String getInfo()~> return the remark (meta data)(string) associated with this edge.

public void setInfo(String s)~> Allows changing the remark (meta data) associated with this edge.

public void setTag(int t)~> Allow setting the "tag" value(int) for temporal marking an edge.

public int getTag()~> return the "tag" value(int) Temporal data (aka color: e,g, white, gray, black) 


### Addition to the interface:

 3 diffrent constructors.

 public edge(edge e){;}~>copy constructor.

public edge(int src, int dest, double w) {;}~>Default constructor

public edge(){}~>Empty constructor
