# Navigation

Navigation is similar to other frameworks like Stylet, FreshMVVM and Prism in that it will locate Views and ViewModels, get or create instances and then bind them together.

The aim of this project is to keep things super simple. Therefore unlike other projects reflection is not used to get the name of the View from the ViewModel. Instead routes are specified by the `NavigationRoutes` enum. 