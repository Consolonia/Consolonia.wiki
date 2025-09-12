Consolonia has a variety of themes available which allow you to style your console application.

![themes](https://raw.githubusercontent.com/tomlm/ConsoloniaContent/main/Themes.gif)

# Consolonia.Themes
This package provides themes when creating console apps using [Consolonia](https://github.com/jinek/consolonia).



It contains the following Consolonia Themes:
* **ModernTheme** - Modern theme with Light/Dark varients that has tight edge boundaries and leverages unicode characters for crisp modern UX
* **ModernContrastTheme** - Modern theme which is high contrast
* **TurboVisionTheme** - TurboVision theme inspired by classic TurboPascal window style. This has light and dark variants as well.
* **TurboVisionCompatibleTheme** - TurboVision theme 
* **TurboVisionGrayTheme** - TurboVision theme 
* **TurboVisionElegantTheme** - TurboVision theme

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

## ModernTheme - Light
<img width="1090" height="585" alt="image" src="https://github.com/user-attachments/assets/22126482-c1da-4a29-bbb9-a685b6c2d595" />

## ModernTheme - Dark
<img width="1103" height="620" alt="image" src="https://github.com/user-attachments/assets/1f3b4e4f-6860-4361-8115-73f660646e58" />

## ModernContrastTheme - Default
<img width="1111" height="614" alt="image" src="https://github.com/user-attachments/assets/1ceb91dd-4558-45d6-9786-da8f4bb100ba" />

## TurboVisionTheme - Light
<img width="1092" height="604" alt="image" src="https://github.com/user-attachments/assets/94f8eaeb-dc87-47b0-8583-c6388b83a60a" />

## TurboVisionTheme - Dark
<img width="1110" height="587" alt="image" src="https://github.com/user-attachments/assets/09254f6e-b5a8-48bb-bba5-6fd192656a17" />

## TurboVisionCompatibleTheme - Default
<img width="1084" height="607" alt="image" src="https://github.com/user-attachments/assets/2e1af044-1abd-4008-9eed-1e0cc26b504e" />

## TurboVisionGrayTheme - Default
<img width="1104" height="628" alt="image" src="https://github.com/user-attachments/assets/95fc7085-ddf3-485d-b888-b6ef70054ff6" />

## TurboVisionElengantTheme - Default
<img width="1110" height="604" alt="image" src="https://github.com/user-attachments/assets/497584ef-ef73-4242-b9ef-c73d356943e4" />


