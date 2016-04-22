This document describes the goals of this project and the steps followed to reach it.

## Guidelines

### C# language

[Microsoft Developer Network](https://msdn.microsoft.com/en-us/library/kx37x362.aspx) is a well-documented website which gathers all the information that is needed to get started with C#.

Microsoft Visual Studio is an IDE (Integrated Development Environment) which means that all the development can be done through it since it includes a source code editor, a compiler and a debugger to name a few. Therefore, once you download it, you can start working on your first project !

We chose Visual Studio's latest version (2015) that can be downloaded [here](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx). It is to note that the free version is called Microsoft Visual Studio Express, so make sure to click on the tab: Visual Studio 2015, then on: Express 2015 for Desktop. 

### C# Style Guide

Once again, Microsoft Developer Network's website provides information on Framework Design Guidelines [here](https://msdn.microsoft.com/en-us/library/ms229042%28v=vs.110%29.aspx). Since we are interested in the naming guidelines, we can directly get to [this page](https://msdn.microsoft.com/en-us/library/ms229002%28v=vs.110%29.aspx).

In a nutshell, the following guidelines are to be respected in the code:
* The **P**ascal**C**asing convention will be used for all identifiers except parameter names. For the record: PascalCasing means that the first letter of each word is in capital letters.
* **c**amel**C**asing will be used to identify parameter names. It consists on having the first letter of each word in capital letters except for the first word.
* In all cases, we will never use underscores (_) to differentiate the words contained in a name.
* C# is case sensitive which means that input is treated differently according to the way it is typed. In other words, the parameters _variableName_ and _variablename_ don't refer to the same thing in C# since there is a difference in the uppercase and lowercase letters even if the letters are the same.
* Classes and structs are named as nouns using PascalCasing. There is no need to prefix a class with "C_".
* Methods are named as verbs using PascalCasing.
* Interfaces are named as adjective or noun phrases. They are to be prefixed with "I". For example: **I**CustomAttributeProvider.
* Parameters are named using camelCasing. Their name should be relevant and should neither be an abbreviation (for readability purposes) nor be prefixed with their type.
* The name of a derived class should end with the name of the base class. For example: we can clearly understand that _ArgumentOutOfRange**Exception**_ inherits from _Exception_.

###### Comments

All methods are preceded by comments in this format:
* ///
* < summary> < /summary> : To briefly describe what the method does.
* < param name="name"> < /param> : To describe the parameters used in the method.
* < returns> < /returns> : To describe what the method returns.


### Code documentation

### Unit tests

Unit tests are run to assert that the code works in different situations. Therefore, for all important methods, we will have a test for each possible situation.
In order to create a Unit Test, right-click on the method you want to test (Make sure it’s a public method, otherwise it can’t be tested) , select : Create Unit Tests and then click on Ok : A new file will be created.
You will notice that the methods used for unit tests are preceded by [TestMethod()]. It is an attribute that helps recognize it is a unit test. Therefore, every single method should be preceded by it.

`
        
        [TestMethod()]

        public void Count_NewTreeCreated_Returns1()

        {

            Tree t = new Tree();

            Assert.AreEqual(t.Count(), 1);

        }

`

You’d want to use the method « **Assert** » in order to validate the expected results. For example, in the sample of code above, we want to make sure that once we initialize a tree, the root is created. The Assert.AreEqual enables to check if the two values in the parameters are equal. There are many other possible uses of Assert, the ones we will use the most are : Assert.AreEqual and  Assert.IsTrue.
Finally, to run the tests, you have two options : In the menu above, choose : Test > Windows > Test Explorer. A new window appears in the left, and you can click on Run All so that all tests are run. The second option is to right click on the test method you want to run, RunTests and the same window appears. Once you run the tests, you know if they have passed or failed in the Test Explorer’s window .

The testing methods we used have this structure for the name:
"Name of the method tested" _ "Case we are testing" _ "Expected result" (e.g. _Count_NewTreeCreated_Returns1()_ )

For additional information on Unit Tests and a more thorough explanation of Unit Test Basics, go to Microsoft's guide [here](https://msdn.microsoft.com/en-us/library/hh694602.aspx) !

## MTG data structure

We will go through different data structures such as tree graph and property tree. These will be considered as building blocks that will add up to reach the final MTG data structure.

### Tree Graph ( [Issues](https://github.com/openalea-incubator/csMTG/issues?labels=tree) )

First, we will get interested in representing a tree graph through the following steps:

1. Write the corresponding code.
2. Test if the tree is indeed created and that elementary operations can be made.
3. Document the code.
4. Provide an example.

### Property Tree

### MTG