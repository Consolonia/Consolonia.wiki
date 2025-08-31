
<img width="1109" height="637" alt="image" src="https://github.com/user-attachments/assets/7eea444d-c913-4474-9263-14ad1ce57374" />

Avalonia Edit is a fantastic Avalonia text editor and it works in Consolonia too!

If you follow the instructions to use AvaloniaEdit there a couple of things you need to do afterwards.

Here's an example of embedding AvaloniaEdit into your page
```xaml
 <AvalonEdit:TextEditor Name="Editor" Grid.Row="2"
                        FontFamily="Cascadia Code,Consolas,Menlo,Monospace"
                        ShowLineNumbers="True"
                        HorizontalScrollBarVisibility="Visible"
                        VerticalScrollBarVisibility="Visible"
                        Background="Transparent">
     <AvalonEdit:TextEditor.Options>
         <AvalonEdit:TextEditorOptions 
              AllowToggleOverstrikeMode = "true"
              EnableTextDragDrop = "true"
              EnableRectangularSelection = "False"
              ShowBoxForControlCharacters = "true"
              EnableVirtualSpace="False"
              HighlightCurrentLine = "true"/>
     </AvalonEdit:TextEditor.Options>
```


## Define Consolonia Theme stylesheet
Create a style file called **AvaloniaEdit.Consolonia.Theme.axaml**

This file maps the resources AvaloniaEdit is looking for to the resources in Consolonia Themes.
```xaml
<Styles xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:ae="clr-namespace:AvaloniaEdit;assembly=AvaloniaEdit"
        xmlns:editing="clr-namespace:AvaloniaEdit.Editing;assembly=AvaloniaEdit"
        xmlns:rendering="clr-namespace:AvaloniaEdit.Rendering;assembly=AvaloniaEdit">
  <Styles.Resources>
    <ResourceDictionary>
      <x:Double x:Key="SearchPanelFontSize">1.0</x:Double>
      <FontFamily x:Key="SearchPanelFontFamily">Console</FontFamily>
      <ResourceDictionary.ThemeDictionaries>
        <ResourceDictionary x:Key="Default">
          <StaticResource x:Key="CompletionToolTipBackground" ResourceKey="ThemeAlternativeBackgroundBrush" />
          <StaticResource x:Key="CompletionToolTipForeground" ResourceKey="ThemeForegroundBrush" />
          <StaticResource x:Key="CompletionToolTipBorderBrush" ResourceKey="ThemeBorderBrush" />
          <StaticResource x:Key="CompletionToolTipBorderThickness" ResourceKey="ToolTipBorderThemeThickness" />
          <StaticResource x:Key="OverloadViewerBackground" ResourceKey="ThemeAlternativeBackgroundBrush" />
          <StaticResource x:Key="OverloadViewerForeground" ResourceKey="ThemeForegroundBrush" />
          <StaticResource x:Key="OverloadViewerBorderBrush" ResourceKey="ThemeBorderBrush" />
          <StaticResource x:Key="SearchPanelBackgroundBrush" ResourceKey="ThemeAlternativeBackgroundBrush" />
          <StaticResource x:Key="SearchPanelBorderBrush" ResourceKey="ThemeBorderBrush" />
          <StaticResource x:Key="TextAreaSelectionBrush" ResourceKey="ThemeChooserBackgroundBrush" />
        </ResourceDictionary>
        <ResourceDictionary x:Key="Dark">
          <StaticResource x:Key="CompletionToolTipBackground" ResourceKey="ThemeAlternativeBackgroundBrush" />
          <StaticResource x:Key="CompletionToolTipForeground" ResourceKey="ThemeForegroundBrush" />
          <StaticResource x:Key="CompletionToolTipBorderBrush" ResourceKey="ThemeBorderBrush" />
          <StaticResource x:Key="CompletionToolTipBorderThickness" ResourceKey="ToolTipBorderThemeThickness" />
          <StaticResource x:Key="OverloadViewerBackground" ResourceKey="ThemeAlternativeBackgroundBrush" />
          <StaticResource x:Key="OverloadViewerForeground" ResourceKey="ThemeForegroundBrush" />
          <StaticResource x:Key="OverloadViewerBorderBrush" ResourceKey="ThemeBorderBrush" />
          <StaticResource x:Key="SearchPanelBackgroundBrush" ResourceKey="ThemeAlternativeBackgroundBrush" />
          <StaticResource x:Key="SearchPanelBorderBrush" ResourceKey="ThemeBorderBrush" />
          <StaticResource x:Key="TextAreaSelectionBrush" ResourceKey="ThemeChooserBackgroundBrush" />
        </ResourceDictionary>
      </ResourceDictionary.ThemeDictionaries>

      <ResourceDictionary.MergedDictionaries>
        <ResourceInclude Source="avares://AvaloniaEdit/Themes/Base.xaml" />
      </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
  </Styles.Resources>

  <!--disable border around current line-->
  <Style Selector="rendering|TextView">
    <Setter Property="CurrentLineBorder">
      <Pen Thickness="0" Brush="Transparent"/>
    </Setter>
  </Style>
  <!--disable border around selections-->
  <Style Selector="editing|TextArea">
    <Setter Property="SelectionBorder" >
      <Pen Thickness="0" Brush="Transparent"/>
    </Setter>
  </Style>
  <!-- There is a bug in AvaloniaEdit which hard codes line height to 1.35 * FontSize. To get line height of 1 we set FontSize to 0.7407407407407407 of desired size-->
  <Style Selector="ae|TextEditor">
    <Setter Property="FontSize" Value="0.7407407407407407"/>
  </Style>

</Styles>
```

Update your app.axaml to refer to it, replacing the AvaloniaEdit style
```xaml
  <Application.Styles>
<!-- 
    <SimpleTheme />
    <StyleInclude Source="avares://AvaloniaEdit/Themes/Simple/AvaloniaEdit.xaml" /> 
-->

    <console:ModernTheme />
    <StyleInclude Source="avares:/AvaloniaEdit.Consolonia.Theme.axaml" />
```

## Update ApplyThemeColorsToEditor()
The sample code shows how to apply TextMate color schemes to the editor in the ApplyThemeColorsToEditor()
by changing the CurrentLineBorder and SelectionBorder properties.

When you use that default code it looks super ugly so you should make sure to turn off **CurrentLineBorder**, **SelectionBorder **and **SelectionCornerRadius** properties at the end of ApplyTemeColorsToEditor()

```cs
            // make border around selection for current line and selection text
            var transparentBorder = new Pen(Brushes.Transparent, thickness: 0);
            _textEditor.TextArea.TextView.CurrentLineBorder = transparentBorder;
            _textEditor.TextArea.SelectionBorder = transparentBorder;
            _textEditor.TextArea.SelectionCornerRadius = 0;
        }
```
