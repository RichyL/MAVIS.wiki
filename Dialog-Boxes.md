# Dialog Boxes

The MAVIS project has two types of dialogs: `SimpleDialog` and `ComplexDialogs`.

Dialog boxes can be shown to users using the [MessageBox](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/windows/how-to-open-message-box?view=netdesktop-7.0#display-a-message-box) class but there are issues such as the dialog not being centered on the MainWindow by default. 

Additionally, the MessageBox class cannot be styled as per other elements within the application hence the requirement to create them.

## SimpleDialogs

This class is the direct replacement for the `MessageBox` class. The aim is to provide some options that can be configured, such as buttons and icons, and for it to be as lightweight as possible. The `SimpleDialog` class has code in the code-behind page but this is a trade off considering the limited functionality of the class. The only modification expected for this class would be the styling of the XAML.

The Dialog is shown via the Navigation Service and is defined as follows:

```
        public void ShowDialog(string message,
                               string title = "",
                               CommonDialogIcon messageBoxImage = CommonDialogIcon.None,
                               CommonDialogButton messageBoxButtons = CommonDialogButton.OK,
                               DialogResultAvailable? callback = null)
```

The `DialogResultAvailable` is a delegate that allows the SimpleDialog to call some code on the ViewModel once the dialog is closed. The selection made by the user is returned in a `DialogResultEvent` object. This object has a `Result` property which is set to an enum value of `CommonDialogResult`.

## ComplexDialogs

These are dialogs where a modal Window appears but the View is specified by a `ComplexDialogRoute` enum value. The Navigation Service accepts a ViewModel which is to be bound to the View. The intent is the calling ViewModel will pass itself as the ViewModel. This makes the code for the `ComplexDialog` class simpler as it only requires being able to populate the Window with a View and then to have code to close the Window.

Because the calling ViewModel is intended to be used in the dialog then there is no requirement for any callback. The View will be bound to [MAVIS Properties](MAVIS-Properties) and [MAVIS Methods](MAVIS-Methods) of the calling ViewModel.