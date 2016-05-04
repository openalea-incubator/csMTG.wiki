Unit tests are run to assert that the code works in different situations. Therefore, for all important methods, we will have a test for each possible situation.
In order to create a Unit Test, right-click on the method you want to test (Make sure it’s a public method, otherwise it can’t be tested) , select : Create Unit Tests and then click on Ok : A new file will be created.
You will notice that the methods used for unit tests are preceded by [TestMethod()]. It is an attribute that helps recognize it is a unit test. Therefore, every single method should be preceded by it.

```c#
        
        [TestMethod()]

        public void Count_NewTreeCreated_Returns1()

        {

            Tree t = new Tree();

            Assert.AreEqual(t.Count(), 1);

        }

```

You’d want to use the method « **Assert** » in order to validate the expected results. For example, in the sample of code above, we want to make sure that once we initialize a tree, the root is created. The Assert.AreEqual enables to check if the two values in the parameters are equal. There are many other possible uses of Assert, the ones we will use the most are : Assert.AreEqual and  Assert.IsTrue.
Finally, to run the tests, you have two options : In the menu above, choose : Test > Windows > Test Explorer. A new window appears in the left, and you can click on Run All so that all tests are run. The second option is to right click on the test method you want to run, RunTests and the same window appears. Once you run the tests, you know if they have passed or failed in the Test Explorer’s window .

The testing methods we used have this structure for the name:
"Name of the method tested" _ "Case we are testing" _ "Expected result" (e.g. _Count_NewTreeCreated_Returns1()_ )

For additional information on Unit Tests and a more thorough explanation of Unit Test Basics, go to Microsoft's guide [here](https://msdn.microsoft.com/en-us/library/hh694602.aspx) !