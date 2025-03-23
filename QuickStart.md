# Playing with gallery of controls

To try it out install the Consolonia.Gallery tool from nuget:
```
dotnet tool install -g Consolonia.Gallery --prerelease
```

Then run the gallery:
```
Consolonia.Gallery
```

To uninstall the Gallery app.
```
dotnet tool uninstall -g Consolonia.Gallery
```


# Creating a project from templates

The quickest way to get started is to install the dotnet template and create a project using the template:
```
dotnet new install Consolonia.Templates
```
Then you create a project using the template like this:
```
dotnet new consolonia.app
```

And you compile and run it like this:
```
dotnet run
```

Or you can also follow this [QuickStart from scratch](/jinek/Consolonia/wiki/QuickStart-from-scratch) tutorial to creating a Consolonia application by hand.
