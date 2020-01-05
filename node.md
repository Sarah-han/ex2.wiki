### this class implements the interface node_data.

### methods:

This interface represents the set of operations applicable on a node (vertex) in a (directional) weighted graph:

public int getKey()~>Return the key (id)(int) associated with this node.
	
public Point3D getLocation()~>Return the location (Point3D)(of applicable) of this node, if none return null.

public void setLocation(Point3D p)~>p - new new location  (position) of this node.

public double getWeight()~>Return the weight(double) associated with this node.

public void setWeight(double w)~>Allows changing this node's weight(double).

public String getInfo()~>return the remark (meta data)(string) associated with this node.

public void setInfo(String s)~>Allows changing the remark (meta data)(string) associated with this node
	 
public int getTag()~>Temporal data (aka color: e,g, white, gray, black) 

public void setTag(int t)~>Allow setting the "tag" value for temporal marking an node .

### Addition to the interface:

3 differents contractors

public node(node n) {;}~>copy constructor.

public node(int key, Point3D location,double weight) {;}~>Default constructor

 public node(){}~> Empty constructor
 