# Rhino.Inside Sample-2: A basic WinForms application with a Rhino Viewport

In this sample we will create a WinForms application with an embedded Rhino Viewport.

## 1. Create a 64-bit .NET Framework WinForms application.
##### 1.1 Open Visual Studio 2017 and create a new .NET Framework WinForms Application.
##### 1.2 In the Solution Explorer, Right-click on the project and select `Properties`. Select `Build` from the left hand side. *Uncheck* `Prefer 32-bit`. 

![image](https://user-images.githubusercontent.com/1014562/66477331-28167600-ea98-11e9-8f40-179bc91ffc6a.png)
## 2. Add the assembly references to the project.
Please follow step 2 of the first sample: https://github.com/mcneel/Rhino.Inside-Workshop/wiki/Sample-1#2-add-the-assembly-references-to-the-project
## 3. Write code to call Rhino.
##### 3.1 Open the `Program.cs` file from the Visual Studio Solution Explorer. We will add all of our code to this file.

![image](https://user-images.githubusercontent.com/1014562/66471001-eaf7b700-ea8a-11e9-901a-8a8b0d6d3046.png)

  ##### 3.2 In the `Program` class, create a `static` constructor and add assembly resolving code from the Rhino.Inside library.

```csharp
static Program()
{
  RhinoInside.Resolver.Initialize();
}
```
##### 3.3 From the Visual Studio Solution Explorer, double click `Form1.cs` to bring up the design interface.
##### 3.4 Open the Visual Studio Toolbox from the menu `View > Toolbox`.
> TODO ADD IMAGE
##### 3.5 Add the Rhino Viewport Control by right-clicking in the toolbox and selecting `Choose Items...`.
##### 3.6 In the `.NET Framework Components` tab, click on `Browse...`.
##### 3.7 Find the `RhinoWindows.dll` library in `C:\Program Files\Rhino WIP\System\RhinoWindows.dll` and click `Open`. You should see `RhinoWindows.Controls` in the list of `.NET Framework Compinents.` Click `OK`,
> TODO ADD IMAGE
##### 3.8 In the Visual Studio Toolbox, search for `Viewport Control`. Drag and drop the `ViewportControl` onto the Form1 design. Snap the edges of the control to the edges of the design space.
> TODO ADD IMAGE
##### 3.9 In the Visual Studio Solution Explorer, richt-click on `Form1.cs` and select `View Code` 