MAVIS is neither framework or project template, although it would be possible to make it one. 

Currently all the MAVIS code is in the following namespaces:

*  `Richy_WPF_MVVM.Common
*  `Richy_WPF_MVVM.Common.Creation`
*  `Richy_WPF_MVVM.Common.Exceptions`
*  `Richy_WPF_MVVM.Common.Navigation`

The code is all in the `MAVIS\Richy_WPF_MVVM\Common` folder. The intent for the application specific code to be in the `MAVIS\Richy_WPF_MVVM\User`. 

## Changes to Common Code in a MAVIS Application

As MAVIS is not a framework then the following objects would be expected to be changed as part of an application

* `NavigationRoutes` - which specifies the routes to various pages
* `ComplexDialogRoute` - which specifies the routes to ComplexDialogs
* `AppFactory` - which would handle the instantiation of services, View and ViewModels 
* `SimpleDialog.xaml` - just for styling purposes

