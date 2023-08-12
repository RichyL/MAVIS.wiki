# Reason For This Project

The reason for creating this project was to learn more about C# and XAML based technologies like WPF. After having had a bit of a break from .NET programming, and having more of a Winforms background, I found getting into WPF pretty awkward. One of those reasons was in some of the ways in which MVVM is explained.

## The Problem With Teaching MVVM 

All the tutorials about MVVM have the same sort of boiler plate along which can be summarized briefly as:

1. Views - show data to the user. They know about the ViewModel but not about the Model. 
2. ViewModels - handle the data and event code for the View. They know about the Model but not about the View.
3. Model - these are the classes or other code which form the basis of the application. The Model does not know about the ViewModel or View.

This is all pretty simple up to now. Add details on how binding works between View and ViewModel and it seems like a pretty nice pattern to use. 

The problem arose me for me in the question of how does the View and the ViewModel get put together. This leads to the View-First or ViewModel first approach. In the former the View will create the ViewModel and set this new ViewModel to be the Views data context. In the latter, the use of data templates are used to create the View for an existing ViewModel.

## Preferential Engineering

Personally the View-First approach is hard to swallow as the Views are only meant to contain code for the View. For example, animation that appears in the View. This sounds logical so to then handle the creation of ViewModels in the View seems to run absolute counter to that.

My argument against the ViewModel-first approach is perhaps a little weaker. The use of a data template seemed to be a bit of a cop-out considering one has Windows and UserControls that one could use to preview XAML. An excellent WPF framework called [https://github.com/canton7/Stylet](Stylet) uses dependency properties to find, create and bind the view. [Prism](https://prismlibrary.com/docs/) and [FreshMVVM](https://github.com/rid00z/FreshMvvm) also create a View and vbind . I wanted to make something which also took the same approach.

As I learned more about WPF, Prism and Uno then I was exposed to the use of Dependency Injection and IoC containers. These are certainly useful but again they seemed to me to be a bit of a Deus Ex Machina which just allowed instances of classes to be handily placed willy-nilly.

I will confess I probably got caught up in the architecture side of things more than the application development. However, it was important to me to explore it more and I did learn a lot about C# so all in all I got plenty out of it. 

## Revelations

As I learned more about different MVVM framework and followed the debates on the internet then my thoughts crystallised into the following pattern:

**M** - Model - the model would be the classes which comprised the business logic of the application

**V/VM** - View / ViewModel - no change here. The rules would be that the View would contain only View code and so could not create constructors. The ViewModel was to strictly marshall the data for the View and was not to be the location of any business logic code

**I** - Intermediary. This is a service that would create the View and ViewModel as required and bind them together (i.e. set the ViewModel as the View's DataContext). This would allow the View to know about the ViewModel but not vice-versa. The reason why this does not get included in Service is that the Intermediary is obligatory for this pattern whereas Services include functionality that would used only in the context of the application. 

**S** - Services. These would be classes that essentially expose the functionality of the Model. All the application code the ViewModel would need would be given to the ViewModel in a Service. This makes the Services testable.

This gives Model And View/ViewModel Intermediary, Services = MAVIS!

## Engineering Preferences

To create the MAVIS pattern (?) I decided I wanted to explore making a framework that would be perfect for **simple** projects. These would be the sort I would work on in my own time. I wanted it to be as lean as possible by not having any functionality that would not be required (i.e. IoC Containers would be overkill for the small hobby projects I would work on).

