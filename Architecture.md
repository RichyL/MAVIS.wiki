# Architecture

The process of starting a MAVIS app is described below.

## App

The App class is the starting point and is used to create the required elements for the application. In the context of MAVIS this class does three important things:

* creates the [Navigation Service](#Navigation-Service)
* creates the [AppFactory](#AppFactory)
* creates the main Window for the application
* passes reference of the AppFactory and Window to the Navigation Service
* navigates to the start page of the application
* shows the window 

## [Navigation Service](#Navigation-Service) 

Navigation is similar to other frameworks like Stylet, FreshMVVM and Prism in that it will locate Views and ViewModels, get or create instances and then bind them together. Unlike those frameworks MAVIS does not use reflection to find the appropriate View instance to create and uses enums as described below.

The Navigation Service is responsible for the creation of Views and ViewModels. It implements the `INavigationService` interface and uses the following method to perform navigation:

`void NavigateTo(NavigationRoutes route, object? message = null);`

The `NavigationRoutes` object is an enum used to represent the page of the application to show to the user. Normally MVVM frameworks use strings as a route. However, this approach lacks compile time checking and for small applications is sufficient. Obviously for applications where a page showing a list of products can then navigate to a detailed project page then this is in no way sufficient. This is one of the trade-offs made with the MAVIS project. Additionally, it means that the project could not be a framework as it is impossible to set the enum later. With some modifications the Navigation Service could be changed to use routes if required for the application.

The Navigation Service has a reference to the [AppFactory](#AppFactory) and this is used to return the View and ViewModel using the following code:

```
            var view = _factory.GetViewForRoute(route);
            var viewmodel = _factory.GetViewModelForRoute(route);
```

The View and ViewModel are then bound and shown in the Window. 



## [AppFactory](#AppFactory)

This is a poor man's IoC container. This is the class which creates objects and which would be modified to return the services required for the application. These may be services that exist for the lifetime of the application or they are created as they are needed.

As this class provides the ViewModels to the Navigation Service it means that the services can be injected into the ViewModel as it is created and then passed to the Navigation Service to be used.

## [Services](#Services)

Services fit into the architecture by being part of the AppFactory. The Services would normally be from other projects and created in the AppFactory so that they can be injected into the ViewModel which is sent to passed to the NavigationService.

# Project Structure

Originally the aim was to make a framework but it was very quickly obvious that with the aim to keep it simple then having MAVIS as a project one could extend would be easiest. The Navigation Framework uses enums to supply routes which is not possible to do with the framework. 