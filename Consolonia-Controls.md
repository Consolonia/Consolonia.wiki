Consolonia provides some new controls which are useful for console applications

# LineBrush 


# LineSeparator 
The LineSeparator is a control which will render a vertical or horizontal separator using a lineBrush
| Properties| Description
|---|---|
| Brush | The brush to use for the line|
| Orientation | The orientation, Horizontal or Vertical |

```xaml
    <console:LineSeparator Brush="Black" Orientation="Vertical"/>
```

# SymbolsControl
The Symbols control gives you the ability to render a character, or fill the container with a character.

| Properties| Description
|---|---|
| Text| The character to render|
| Foreground | The color to render the character in|
| Fill | boolean to fill the container with the character |
```xaml
   <console:SymbolsControl Text="x" Fill="true" Foreground="Blue"/>
```


# BorderPanel

# CaretControl
