Consolonia has a variety of themes available which allow you to style your console application.

![themes](https://raw.githubusercontent.com/tomlm/ConsoloniaContent/main/Themes.gif)

# Consolonia.Themes
This package provides themes when creating console apps using [Consolonia](https://github.com/jinek/consolonia).



This package contains the following Consolonia Themes:
* **ModernTheme** - Modern theme with tight edge boundaries and leveraging unicode characters for crisp modern UX
* **TurboVisionTheme** - TurboVision theme inspired by classic TurboPascal window style.
* **TurboVisionCompatibleTheme** - TurboVision theme identical to TurboVisionDark
* **TurboVisionGrayTheme** - TurboVision theme identical to TurboVisionDark
* **TurboVisionElegantTheme** - TurboVision theme identical to TurboVisionDark



# Usage
You add themes via application styles and RequestedThemeVariant=[Light|Dark|Default]

App.axaml
```xaml
<Application xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:console="https://github.com/jinek/consolonia"
             RequestedThemeVariant="Default">
    <Application.Styles>
        <console:ModernTheme />
    </Application.Styles>
</Application>
```
