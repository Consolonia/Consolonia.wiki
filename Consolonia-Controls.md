Consolonia provides some new controls which are useful for console applications

# LineBrush 

Consolonia draws lines via unicode box drawing characters. The default LineBrush uses single-line line style, but you can control the way it draws the lines by defining LineBrush explicitely.  

![image](https://github.com/user-attachments/assets/2043dcc8-d9a0-4177-a4df-479f32b83630)

| LineStyle | Description |
|-----------|-------------|
| **SingleLine** *(default)*    | Single line box characters which can overlap |
| **DoubleLine**    | Double line box characters which can overlap |
| **Edge** | 1/8 width border characters tight on border edge|
| **EdgeWide**  | 1/4 width border characters tight on border edge |
| **Bold** | full size border characters tight on border edge |

The single line and double line (and technically the Bold too) are magic because they can be overlaid on top of each and the appropriate box character to represent the intersection of the lines will be used. For example, a horizontal and vertical line crossing each other will be shown as a cross.

![image](https://github.com/user-attachments/assets/6abe9c89-759e-4716-b9a1-bea840e0d836)

```xaml
<Border BorderThickness="1">
    <Border.BorderBrush>
        <drawing:LineBrush LineStyle="Edge" Brush="Purple" />
    </Border.BorderBrush>
    <TextBlock Text="Hello world" />
</Border>
```

You can specify multiple line styles to specify the linestyle for Left, Top, Right, Bottom styles.

```xaml
<Border BorderThickness="1">
    <Border.BorderBrush>
        <consolonia:LineBrush LineStyle="SingleLine DoubleLine SingleLine DoubleLine" Brush="DarkGreen" />
     </Border.BorderBrush>
     <TextBlock Text="LineStyle=SingleLine DoubleLine SingleLine DoubleLine" Background="AntiqueWhite" />
</Border>
```
![image](https://github.com/user-attachments/assets/ed64b5b7-0e9c-480d-808e-77d5660db6ee)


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

# CaretControl
Consolonia maintains a caret to represent focus. The CaretControl is used to mark in a template where the caret should be shown when defining templates for controls that have the focus.

| Properties| Description
|---|---|
| IsCaretShown | Show/Hide the caret |
| CaretStyle | The style of the caret to render |
| CaretMargin | The margin for the caret |

The caret styles are:
| Style | Description|
|---|---|
| None | No caret|
| BlinkingBar | vertical bar blinking|
| SteadyBar | Vertical bar|
| BlinkingBlock | Block blinking|
| SteadyBlock | Block not changing|
| BlinkingUnderling | Underline blinking |
| SteadyUnderline | Underline not changing|

```xaml
 <console:CaretControl CaretStyle="BlinkingUnderline"/>

``