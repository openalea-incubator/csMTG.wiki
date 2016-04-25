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