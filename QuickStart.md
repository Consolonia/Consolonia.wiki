# Exploring the gallery of controls
![image](https://github.com/user-attachments/assets/b80e3e4f-d430-4eb3-a230-f80a3a168c43)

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


# Creating a project from the template
![image](https://github.com/user-attachments/assets/5f38c325-d870-4f2f-923b-8c12906702c3)


The quickest way to get started is to install the dotnet template and create a project using the template:
```
dotnet new install Consolonia.Templates
```
Make folder for your project:
```
md Demo
cd Demo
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
