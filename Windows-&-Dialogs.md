Console apps don't have support for overlapping resizable windows, but Consolonia does. 
![windowing](https://github.com/user-attachments/assets/882433f1-9318-44d2-8927-51e170960c35)

# Window control
We can't use the **Avalonia Windows** control straight up because it expects to have a native window system underneath it.

Instead, we have implemented our own **Window** control in the consolonia namspace which is 99% the same as the Avalonia one but which works using overlays on the main console surface.

It has the standard properties for a window:

Property | Description
-- | --
Title | The window title
Icon | The window icon (as normal Content not an IIcon)
SizeToContent | Describes the window's auto-sizing behavior
WindowState | The minimized/maximized state of the window
Position | The position of the window
AnimateWindow | (default:true) this allows you to disable the theme animation for moving/resizing windows

## Showing a window
You can show a window using the Show method:
```CSharp
var window = new MyWindow();
window.Show();
````
Windows can be closed using the Close method. This has the same effect as when a user clicks the window's close button:

```CSharp
window.Close();

// A closed window cannot be shown.
window.Show();
```

Note that once a window has been closed, it cannot be shown again. If you want to re-show the window then you should use the Hide method:
```CSharp
window.Hide();

// Window can now be shown again later
window.Show();
```

## Show a window as a dialog
You can show a window as a modal dialog by calling the ShowDialog method. ShowDialog requires an owner window to be passed:

```csharp
// Here we assume this code is executed from our current Window class and "this" object is a Window.
// Alternatively you can get global MainWindow from Application.ApplicationLifetime casted to IClassicDesktopStyleApplicationLifetime.
var ownerWindow = this;
var window = new MyWindow();
window.ShowDialog(ownerWindow);
```

The ShowDialog method will return immediately. If you want to wait for the dialog to be closed, you can await the call:

```csharp
var window = new MyWindow();
await window.ShowDialog(ownerWindow);
```

Dialogs can return a result by calling the Close method with an object. This result can then be read by the caller of ShowDialog. For example:

```csharp
public class MyDialog : Window
{
    public MyDialog()
    {
        InitializeComponent();
    }

    private void OkButton_Click(object sender, EventArgs e)
    {
        Close("OK Clicked!");
    }
}

var dialog = new MyDialog();

// The result is a string so call `ShowDialog<string>`.
var result = await dialog.ShowDialog<string>(ownerWindow);
```


# MessageBox
Consolonia also implements a MessageBox since you can't use an off the shelf one that is expecting it to be based on Avalonia's Window class.

## Using it via a simple function.
You can invoke it using a static ShowDialog function like this:
```csharp
var result = await MessageBox.ShowDialog(this, "A sample Message box", "Do you want to?", MessageBoxStyle.YesNoCancel);
switch(result)
{
    case MessageBoxResult.Yes: 
...
```

## Invoking a complex message box
Or you can fully control each button and the content like this:
```CSharp
  var mb = new MessageBox
  {
      MessageBoxStyle = MessageBoxStyle.YesNoCancel,
      Title = "Custom OK content Message box",
      Message = new TextBlock
      {
          Text = " Message",
          Foreground = Brushes.Purple
      },
      Yes = new TextBlock
      {
          Text = "😁 Yes",
          Foreground = Brushes.Lime
      },
      No = new TextBlock
      {
          Text = "😒 No",
          Foreground = Brushes.Red
      },
  };
  MessageBoxResult result = await mb.ShowDialog(this);
```