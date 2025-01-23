
The quickest way to get started is to install the dotnet template and create a project using the template:
```
dotnet new install Consolonia.Templates
dotnet new consolonia.app
dotnet run
```

Or you can also follow this quick start tutorial to creating a Consolonia application by hand.

A consolonia app is just an Avalonia app, there is nothing different. 

Just like any avalonia app the main tasks for the application is to:
* Define an initial View **MainView** 
* Define the initial startup window - **MainWindow**
* Define an application which creates the view (and datacontexts etc) accordingly.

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

# 4. Create a MainView 
The main view is the real layout for your application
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

# 5. Defining the application
The application is just an Avalonia application which intializes the MainView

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

And a backing C# file `App.axaml.cs`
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

