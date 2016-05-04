## Progress Report

In order to be able to represent an MTG structure in C#, many building blocks are needed. The following document mainly describes the steps which have been taken so far. It is to note that all code is written in C#, commented and verified though Unit tests.

### Methodology

As mentioned in the paragraph, the programming language used in this project is C#. Naturally, we also chose to work on Microsoft's Visual Studio 2015.
[Microsoft Developer Network](https://msdn.microsoft.com/en-us/library/kx37x362.aspx) is a well-documented website which explains everything about the language for beginners as well as professional developers. Since it is considered as a reference in coding with C#, we followed the style guide dictated by Microsoft whiel writing code. For more details on the style guide, visit the wiki page about the [Guidelines](https://github.com/openalea-incubator/csMTG/wiki/Guidelines).

A good code is one that can work well in different scenarios. Therefore, for each function implemented, Unit tests are written in parallel to assert that the function returns the expected results in different case scenarios.
A Unit test evaluates a single scenario and is preceded by [TestMethod()] so that Visual Studio identifies it as being a testing method. You will notice the use of the keyword Assert: it is what confirms that the expected statement is true or not.
An example of how the Unit tests are handled can be found in the [Unit Tests' wiki page](https://github.com/openalea-incubator/csMTG/wiki/Unit-testing).

### Tree Graph

The first step consists of writing a Tree class. It represents a N-ary tree, which can be considered as a graph with different vertices (nodes). This class has different attributes which characterize it : 
- A root.
- A dictionary of parents, where each child vertice is associated with the identifier of its parent.
- A dictionary of children: Each vertex has a list of children. (Empty list in case the vertex has no children).

The basic functions to manipulate the tree have been coded. As a matter of fact, it is possible to create a tree with the constructor of the class ( `Tree()` ), add children to the tree with the function `AddChild` , remove a vertex ( `RemoveVertex` ) or replace the parent of a child ( `ReplaceParent `).

In order to make the task of creating a tree easier, we have written, in a separate file (Algorithm.cs), a function which generates a random tree given the number of vertices the user wants in that tree and the maximum of children per vertex allowed.

Below is a code snippet of what can be done with the code created so far:

#### Random generation of a Tree of 50000 vertices with at max 9 children per vertex.

```c#
Tree t = new Tree();
int numberOfExpectedVertices = 50000;
int maximumNbChildren = 9;
t = algorithm.RandomTree(t, numberOfExpectedVertices, maximumNbChildren);
/// Now t.NbVertices() == numberOfExpectedVertices

```
**Edition of the Tree vertex by vertex**

We can add children to this tree and replace the parents. 

```c# 
int newChild = t.AddChild(1500);
``` 
will add a child to the vertex number 1500.

```c# 
t.ReplaceParent( 2000 , newChild);
```
will change the parent of the vertex we have just created in the line above into 2000.

### Property Tree

Once the Tree coded and the Unit tests passed, the second step consists of adding new properties to the regular tree in order to adapt it to what we need. Therefore, we have written a new class PropertyTree which inherits from the previous class Tree, but has a new important attribute which is : properties. The latter is a nested dictionary: Dictionary < string , Dictionary < int , dynamic > > The dictionary's key is the name of the property (String). Then, for each key, there is a corresponding dictionary of { Vertex id , value of the property } . The choice of the type dynamic has been done in purpose: The values can be float, int or string depending on the property and its specificity.
Once again, the basic functions to manipulate the new class have been coded. We can add properties to the graph ( `AddProperty(name)` ), add a vertex with its set of properties ( with `AddVertexProperties(vertexId, properties)` ), remove a vertex ( `RemoveVertex ` ) and get all properties related to a specific vertex with `GetVertexProperties`.

Similarly to the tree graph, the random tree generator automatically adds the property EdgeType ( which can take two values: Either + or < ) to each vertex created.


### Next steps

Now that we have coded the Tree Graph and the Property Tree, and before moving to the MTG, we need to implement algorithms to traverse the tree. Therefore, the next steps are:
* Implement algorithms to traverse the tree in preorder and postorder.
* Write a function to display the created tree on the console.
* Export the graph in formats which enable its visualization.

For the record, more thorough details on what has been coded can be found in [this Wiki section](https://github.com/openalea-incubator/csMTG/wiki/Data-Structure) , and the methodology followed for Unit Tests is explained [here](https://github.com/openalea-incubator/csMTG/wiki/Unit-testing).