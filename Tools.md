The following tools are available for Consolonia

# Consolonia dotnet new templates
The dotnet new templates for consolonia make it so that you can create a consolonia project easily.

To install the templates:

```dotnet new install Consolonia.Templates --prerelease```

To create a project in a folder:

```dotnet new consolonia.app```

# Xaml Playground
The Avalonia Playground app has been ported to consolonia allowing you to play with consolonia markup.
<img width="1541" height="695" alt="image" src="https://github.com/user-attachments/assets/d6903549-a798-43c9-a121-61cd27de8c95" />
## Installation
This is a dotnet tool which you can install using the following command:
```bash
dotnet tool install -g XamlPlayground.Console
```
You can then run the tool using:
```bash
xamlplayground
```

To uninstall the tool, use:
```bash
dotnet tool uninstall -g XamlPlayground.Console
```

## Resources

* [GitHub source code repository.](https://github.com/tomlm/XamlPlayground.Console)

# Consolonia.PreviewHost
The PreviewHost is a tool which enables a live preview of a consolonia axaml file, or a consolonia project. 

![image](https://github.com/user-attachments/assets/7ea37747-9c84-4e86-8383-c005a0215f4c)

## Installation
To install the tool, you can use the following command:
```
dotnet tool install -g Consolonia.PreviewHost --prerelease
```

## Usage
To use the tool, you can use the following command:
```
Consolonia.PreviewHost <path-to-axaml-file>|<path-to-project-file>|<path-to-project-directory>
```

It will monitor the file or directory for changes, and will automatically update the preview when changes are detected.

Run the following command to monitor the project or folder:

``` Conoslonia.PreviewHost <path-to-project-file-or-folder> ```

Run following command to monitor a given .axaml file. 

``` Conoslonia.PreviewHost <.axaml file name> ```

> NOTE: In single file mode the tool will exit when you hit escape key

### Running inside Visual Studio
1. Open the solution in Visual Studio.
1. Open a Terminal (View -> Terminal).
3. run the following command
``` Consolonia.PreviewHost . ```

### Running inside Visual Studio Code
To integrate the tool with Visual Studio Code, you can use the following steps:
1. Open the project directory in Visual Studio Code.
2. Open a terminal inside of visual studio code
3. run the following command
``` Consolonia.PreviewHost . ```
