A consolonia app is just an Avalonia app, there is nothing different. 

Just like any avalonia app the main tasks for the application is to:
* Define an initial View **MainView** 
* Define the initial startup window - **MainWindow**
* Define an application which instanties the view (and datacontexts etc) accordingly.

# Defining MainView
The main view is any layout you want to have be visible for a single-page application.
```xaml
<UserControl xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:console="https://github.com/jinek/consolonia"
             mc:Ignorable="d" d:DesignWidth="800" d:DesignHeight="450"
             x:Class="ConsoloniaAppTemplate.MainView">
    <StackPanel VerticalAlignment="Center"
                HorizontalAlignment="Center">
        <TextBlock Text="Welcome to Consolonia!" />
        <Button Content="_Exit"
                Click="OnExit" />
    </StackPanel>
</UserControl>
```

# Defining MainWindow
If you are running on a desktop style application (IClassicDesktopApplicationLifeTime) you need a layout which
is a component which derives from `Window` class. 

```xaml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:console="https://github.com/jinek/consolonia"
        xmlns:local="clr-namespace:MyApplication"
        x:Class="ConsoloniaAppTemplate.MainWindow"
        Title="Consolonia">
        <local:MainView />
</Window>
```

# Defining the application
Define an application xaml file
```xaml
<Application xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:themes="clr-namespace:Consolonia.Themes;assembly=Consolonia.Themes"
             x:Class="ConsoloniaAppTemplate.App"
             RequestedThemeVariant="Default">
    <Application.Styles>
        <themes:MaterialTheme />
    </Application.Styles>
</Application>
```

And a backing C# file for it which creates the MainWindow/MainView as appropriate:
```cs
public partial class App : Application
{
    public override void Initialize()
    {
        AvaloniaXamlLoader.Load(this);
    }

    public override void OnFrameworkInitializationCompleted()
    {
        if (ApplicationLifetime is IClassicDesktopStyleApplicationLifetime desktopLifetime)
            desktopLifetime.MainWindow = new MainWindow();
        else if (ApplicationLifetime is ISingleViewApplicationLifetime singleLifetime)
            singleLifetime.MainView = new MainView();

        base.OnFrameworkInitializationCompleted();
    }
}
```


