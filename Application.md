The `ConosoloniaApplication` is just like the normal Avalonia Application, but instead of deriving from `Application` you derive from `ConsoloniaApplication`.

The main tasks for the application is to
* Define the initial startup window 
* Defining the application resources (like styles, themes, etc.)

# Defining the startup window
The startup window of the application must be a component which derives from `Window` class. 

You can define the startup window like in an avalonia application
```csharp
public class MyApplication : ConsoloniaApplication
{
    public override void OnFrameworkInitializationCompleted()
    {
        if (ApplicationLifetime is IClassicDesktopStyleApplicationLifetime desktop)
        {
            desktop.MainWindow = new MyMainWindow();
        }
        base.OnFrameworkInitializationCompleted();
    }
}
```
or you can use the ConsoloniaApplication<TWindow> class to make it easier:

```csharp
public class MyApplication : ConsoloniaApplication<MyMainWindow>
{
    public MyApplication()
    {
        // Initialize the application
    }
}
```


# Define application resources 
The application class defines a global `Resources` and `Styles` properties which allows you to set global resources for your application. 
It is very common to define the theme in the Application. 

```csharp
class MyApp : ConsoloniaApplication<MyMainWindow>
{
    public MyApp()
    {
        Styles.Add(new MaterialTheme());
    }
}
```

