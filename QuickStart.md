
The quickest way to get started is to install the dotnet template and create a project using the template:
```
dotnet new install Consolonia.Templates
dotnet new consolonia.app
dotnet run
```

Or you can also follow this quick start tutorial to creating a Consolonia application by hand.

A consolonia app is just an Avalonia app with different platform defined and different layout.

Just like any avalonia app the main tasks to create an application is:
* Define a program which loads the avalonia environment for the platform.
* Define a View **MainView** 
* Define an application which creates the view

# 1. Create a new project
Create a new console based application by running the following command:
```bash
dotnet new console -n MyConsoloniaApp
```

# 2. Add Consolonia to the project
Add Consolonia nuget to the project
```bash
dotnet add package Consolonia
```

# 3. Edit program.cs to use Consolonia
Add the following code to the `Program.cs` file
```csharp   
using System;
using Consolonia;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            BuildAvaloniaApp()
                .StartWithConsoleLifetime(args);
        }

        public static AppBuilder BuildAvaloniaApp()
        {
            return AppBuilder.Configure<App>()
                .UseConsolonia()
                .UseAutoDetectedConsole()
                .LogToException();
        }
    }
}
```

# 4. Create a view
The main view is the layout for your application
```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:console="https://github.com/jinek/consolonia"
             x:Class="HelloWorld.MainView">
    <StackPanel VerticalAlignment="Center" HorizontalAlignment="Center">
        <TextBlock Text="Welcome to Consolonia!" />
        <Button Content="_Exit" Click="OnExit" />
    </StackPanel>
</UserControl>
```
With code behind file `MainView.axaml.cs`
```cs
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Interactivity;

namespace HelloWorld
{
    public partial class MainView : UserControl
    {
        public MainView()
        {
            InitializeComponent();
        }

        private void OnExit(object sender, RoutedEventArgs e)
        {
            var lifetime = Application.Current!.ApplicationLifetime as IControlledApplicationLifetime;
            lifetime.Shutdown();
        }
    }
}
```

# 5. Define the application
The application is just like any normal application running for a platform. Consolonia as platform is ISingleViewApplicationLifetime, and so the app simply instantiates the view and binds it to the lifetime.

Create HelloWorldApp.axaml file
```xaml
<Application xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:console="https://github.com/jinek/consolonia"
             x:Class="HelloWorld.App"
             RequestedThemeVariant="Default">
    <Application.Styles>
        <console:MaterialTheme />
    </Application.Styles>
</Application>
```

And the backing C# file `App.axaml.cs`
```cs
using Avalonia;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Markup.Xaml;

namespace HelloWorld;

public partial class App : Application
{
    public override void Initialize()
    {
        AvaloniaXamlLoader.Load(this);
    }

    public override void OnFrameworkInitializationCompleted()
    {
        if (ApplicationLifetime is ISingleViewApplicationLifetime singleLifetime)
        {
            singleLifetime.MainView = new MainView();
        }

        base.OnFrameworkInitializationCompleted();
    }
}
```

# 6. Run the application
Run the application by executing the following command:
```bash
dotnet run
```

