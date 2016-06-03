### Introduction

The structure of both the Tree and PropertyTree having been previously developed, this report focuses on three new axes that would enable to: 

1. go through these structures, 
2. display them for any user who isn't familiar with the Console mode 
3. move to the next and final data structure: The MTG.

### Traversals

Depending on the information that we need to extract from a graph, we can visit its vertices in different ways. Many traversal algorithms exist, but we have chosen two which are the most relevant to our work: Pre-order and Post-order.

**Pre-Order** algorithm consists of visiting the root first, then the subtree linked to it and so on until the leaf is reached. In other words, it traverses the parent first then the children.

**Post-Order** algorithm, on the other hand, starts with the children first. Once all children have been visited, the parent is finally visited. The traversal ends when the root is reached.

An example of the different results of the traversals can be seen when applied to the same tree, such as the one below:
![](https://upload.wikimedia.org/wikipedia/commons/thumb/6/67/Sorted_binary_tree.svg/333px-Sorted_binary_tree.svg.png)

Preorder result: F - B - A - D - C - E - G - I - H.

Postorder result: A - C - E - D - B - H - I - G - F.

In our case, we have developed functions that traverse the tree either in pre-order ( `IterativePreOrder` and `RecursivePreOrder`) or post-order ( `IterativePostOrder `and `RecursivePostOrder `). As it can be remarked, each algorithm was coded in the recursive and iterative ways to compare performances.

Note that the priority is given to certain vertices given their edge type: Lateral children (those with edge type: +) are explored before apical ones (<)).

### Graph visualization

Along with the tests which assert that the results are the same as those expected, we chose to display the tree so that even a non-programmer can see what we have been up to.

Tulip is the software we used to visualize the PropertyTree, it is possible to download it for free [here](http://tulip.labri.fr/TulipDrupal/) .

In order to display the result, we saved some pieces of information about the randomly-generated graph in a file in a specific format:
- First, all nodes of the tree were stored in a list.
- Then, for each edge, we specified the source and target vertices.
- Finally, for each property, the vertices concerned were grouped into a cluster, and the value for each vertex was assigned.

To generate this file, we call two functions: the first one generates the random tree, and the second one saves the tree's information into a file under tulip's format (.tlp)

```c#
static void Main(String[] args)
        {
            PropertyTree tree = new PropertyTree();
            Algorithm a = new Algorithm();

            tree = a.RandomTree(tree, 200);

            traversal t = new traversal();

            t.SaveToFile(tree,"C:\\Users\\aannaque\\Desktop\\tulip");
           
        }
```

Once the file generated, we can open it in Tulip and select the format under which we want to display our tree. There are a lot of possible ways to represent the tree, among which we chose two: 

* Bubble tree:

![bubble tree](https://cloud.githubusercontent.com/assets/15856007/15779981/b82d2738-299f-11e6-9f37-6bc5d8a3b7e5.jpeg)

* Improved walker:

![improved walker](https://cloud.githubusercontent.com/assets/15856007/15779990/c896f428-299f-11e6-88de-80209a5cf51c.jpeg)

### MTGs

The MTG is a data structure which inherits from the PropertyTree. Therefore, it inherits all previous attributes but also adds specific attributes which characterize this data structure.

Indeed, an MTG is characterized by the notion of scale, complex and components. The main essence of this data structure is to be able to represent a plant on different scales:
* Scale 0 : Often contains one vertex. It stores information about the whole scene (Many plants at once).
* Scale 1 : is the level of an individual plant. (Therefore, each node corresponds to a plant.)
* Scale 2 : is the scale which corresponds to the axis of each plant. (Also, it is important to mention that a previous node in scale 1 decomposes into the vertices in the next scale. For instance, a plant is composed of many axes).

The notions of complex and components are often respectively assimilated to those of parent and children. Thus, a vertex has one complex (at a higher scale), and may have many components (at a finer scale).

So far, we have coded functions that enable us to manually create an MTG, edit it through adding and removing components, assigning properties to vertices and iterating through the vertices and edges.

We have also adapted the traversal functions so that they take into account the new specificities of the MTG. For example, a complex is visited before its components.
Finally, we coded a function which generates a random MTG.