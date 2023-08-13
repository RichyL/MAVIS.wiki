The [MVVM Community Toolkit](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/) contains source generators that allows the user to easily make bindable properties and methods.

MAVIS has its own implementation of a source generator to make property and method code. This is in a separate `MAVIS_Source_Generators` project. The project can do the following:

* `MAVISAttributeGenerator` - automatically generates the attribute code for the `MAVIS_Property` and `MAVIS_Methods`. The creation of the Attributes by the source generator makes sense as only with the source generator will those attributes be of any use.
* `GenericCommandGenerator` - make a default implementation of the `ICommand` interface
* `MAVISMethodGenerator` - scans the code for all instances of the `MAVIS_Method` attribute and declares in a partial class a `GenericCommand` class variable. The source generator takes the method name which is decorated with the attribute and assigns the word `Command` when it creates the Command object. 

The source generator will also look for a method prefixed with `CanExecute` where the rest of the name is the same as that with the `MAVIS_Method` attribute. This `CanExecute` will then be used to provide the functionality of the `CanExecute` method in the `GenericCommand` class.

* `MAVISPropertyGenerator` - this will create the a bindable property for a class variable. The variable name will have the word `Property` appended to it and this will be the version used in the XAML.

The only requirement to use the source generators is that the ViewModel class must be defined with the `partial` keyword as the source generator will also make a partial class definition which contains all the automatically generated code.

The developer experience creating source generators is not especially user-friendly which is a shame as they are very useful and powerful tools.