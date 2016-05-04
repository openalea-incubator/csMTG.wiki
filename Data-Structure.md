We will go through different data structures such as tree graph and property tree. These will be considered as building blocks that will add up to reach the final MTG data structure.

### Tree Graph ( [Issues](https://github.com/openalea-incubator/csMTG/issues?labels=tree) )

First, we will get interested in representing a tree graph through the following steps:

1. Write the corresponding code.
2. Test if the tree is indeed created and that elementary operations can be made.
3. Document the code.
4. Provide an example.

The main functions used in the process are as follow:

* `int NbChildren(int vertexId)` -> Returns the number of children for the vertex in the parameter.
* `int? Parent(int vertexId)` -> Returns the identifier of the parent. (Or null if the vertex doesn't exist)
* `List<int> Children(int vertexId)` -> Returns the list of the vertex's children.
* `int NbVertices()` -> Returns the number of vertices in the tree.
* `int AddChild(int parentId, int childId = -1)` -> Adds a new child to a parent.
* `void ReplaceParent(int parentId, int childId)` -> Replaces the child's parent with the one in the parameters.
* `void RemoveVertex(int vertexId, bool reparentChild)` -> Deletes a vertex and reparent its childre (if true).

At this stage, a new class has been created and is called: Algorithms. It contains, as its name suggests, the main algorithms used for generating our classes.
The first algorithm needed is that which randomly generates a tree and has as a signature:
`public Tree RandomTree(Tree t, int nbVertices, int nbChildren = 4)` . It enables to generate a tree, while specifying the number of vertices we want it to contain, as well as the maximum number of children per vertex. (It is 4 by default).

### Property Tree ([Issues](https://github.com/openalea-incubator/csMTG/labels/property))

Once the Tree coded and the Unit tests passed, the second step consists of adding new properties to the regular tree in order to adapt it to what we need.
Therefore, we have written a new class PropertyTree which inherits from the previous class Tree, but has a new important attribute which is : properties. The latter is a nested dictionary:
`Dictionary < string , Dictionary < int , dynamic > >`
The dictionary's key is the name of the property (String). Then, for each key, there is a corresponding dictionary of { Vertex id , value of the property } . The choice of the type `dynamic` has been done in purpose: The values can be float, int or string depending on the property and its specificity.

The main functions used in order to set a property tree are as follow: 

* `Dictionary<string,Dictionary<int,dynamic>> Properties()` -> Returns all the properties. (Accessor of the properties' attribute).
* `List<string> PropertyNames()` -> Returns the names of the properties contained in the dictionary.
* `Dictionary<int,dynamic> Property(string name)` -> Returns all the vertices with the specified property, and their values.
* `void AddProperty(string name)` -> Add a new property (Without assigning any vertex to it).
* `void RemoveProperty(string name)` -> Remove a property (As well as all related vertices and their values).
* `void AddVertexProperties(int vertexId, Dictionary<string,dynamic> namesValues)` -> Add a set of properties to the specified vertex.
* `void RemoveVertexProperties(int vertexId)` -> Remove all properties for a vertex.
* `Dictionary<string,dynamic> GetVertexProperty(int vertexId)` -> Returns all properties for a vertex.
* `int AddChild(int parentId, Dictionary<string, dynamic> namesValues, int childId = -1)` -> Extends the Tree's function through adding the properties as well to the new child.

### MTG