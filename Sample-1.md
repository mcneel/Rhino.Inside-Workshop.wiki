# Rhino.Inside Sample-1: A basic Console Application
In this sample, we create a .NET Framework Console Application which demonstrates the basic elements needed to call into Rhino. In this sample, Rhino runs in the background.

## 1. Create a 64-bit Console Application.

  1.1 Open Visual Studio 2017 and create a new .NET Framework Console Application.

![image](https://user-images.githubusercontent.com/1014562/66470778-8f2d2e00-ea8a-11e9-8b92-ca4db2bdba85.png)

  1.2 In the Solution Explorer, Right-click on the project and select `Properties`. Select `Build` from the left hand side. Uncheck `Prefer 32-bit`. 

![image](https://user-images.githubusercontent.com/1014562/66477331-28167600-ea98-11e9-8f40-179bc91ffc6a.png)

## 2. Add the references to the RhinoCommon library installed with Rhino. 

> NOTE: RhinoCommon.dll and Grasshopper.dll are available as NuGet packages and can also be referenced as such. In this sample, we will continue with referencing the assembly directly from the Rhino installation on the computer.
  
  2.1 In the Visual Studio Solution Explorer, right-click on `Sample-1 > References` and select `Add Reference...` to open the Reference Manager. 

![image](https://user-images.githubusercontent.com/1014562/66471283-58a3e300-ea8b-11e9-9631-399e1619e413.png)

  2.2 In the Reference Manager, select `Browse` from the left hand list, and click the `Browse` button to bring up a file explorer. 

![image](https://user-images.githubusercontent.com/1014562/66471516-b9cbb680-ea8b-11e9-9053-a15be519ba05.png)

  2.3 Navigate to the Rhino 7 WIP System folder and select `RhinoCommon.dll`. This is typically `C:\Program Files\Rhino 7 WIP\System\RhinoCommon.dll`. Click `Add`. 

![image](https://user-images.githubusercontent.com/1014562/66473528-b9351f00-ea8f-11e9-9e5e-a7ecf1e1cf15.png)

  2.4 You should see the RhinoCommon.dll reference in the Reference manager. Click `OK` to exit the Reference Manager. 

![image](https://user-images.githubusercontent.com/1014562/66473585-d8cc4780-ea8f-11e9-87db-6f1d42da2cb3.png)

  2.5 You should see the RhinoCommon.Dll reference under the References section of your project. 

![image](https://user-images.githubusercontent.com/1014562/66473717-21840080-ea90-11e9-85d1-d45ce5c20857.png)

  2.6 Since `RhinoCommon.dll` is already on your computer, we do not want to copy it to the project's output directory. Select `RhinoCommon.dll` from your project references and in the Properties panel, set `CopyLocal` to `False`.

![image](https://user-images.githubusercontent.com/1014562/66474816-58f3ac80-ea92-11e9-9ab8-6c6ff8ee88e7.png)

## 3. Write code to call Rhino.

  3.1 Open the `Program.cs` file from the Visual Studio Solution Explorer. We will add all of our code to this file.

![image](https://user-images.githubusercontent.com/1014562/66471001-eaf7b700-ea8a-11e9-901a-8a8b0d6d3046.png)

  3.2 In the `Program` class, create a `static readonly` string variable to store the location of the Rhino install path. This helps to get the exact location of the Rhino install, as a user might decide to install Rhino to a directory other than the default.
```csharp
    static readonly string SystemDir = (string) Microsoft.Win32.Registry.GetValue
    (
      @"HKEY_LOCAL_MACHINE\SOFTWARE\McNeel\Rhinoceros\7.0\Install", "Path",
      Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.ProgramFiles), "Rhino WIP", "System")
    );
```
> NOTE: You will need to add `using System.IO;` at the top of the `Program.cs` file.

  3.3 In the `Program` class, create a static constructor which resolves the `RhinoCommon.dll` assembly. This step tells the program where to find `RhinoCommon.dll`. 

```csharp
    static Program()
    {
      ResolveEventHandler OnRhinoCommonResolve = null;
      AppDomain.CurrentDomain.AssemblyResolve += OnRhinoCommonResolve = (sender, args) =>
      {
        const string rhinoCommonAssemblyName = "RhinoCommon";
        var assemblyName = new AssemblyName(args.Name).Name;

        if (assemblyName != rhinoCommonAssemblyName)
          return null;

        AppDomain.CurrentDomain.AssemblyResolve -= OnRhinoCommonResolve;
        return Assembly.LoadFrom(Path.Combine(SystemDir, rhinoCommonAssemblyName + ".dll"));
      };
    }
```
> NOTE: You will need to add `using System.Reflection;` at the top of the `Program.cs` file.

  3.4 In the `Main` method, create a new `RhinoCore` object and run some RhinoCommon code.

```csharp
    static void Main(string[] args)
    {
      try
      {
        using (new RhinoCore(args))
        {
          var sphere = new Rhino.Geometry.Sphere(Rhino.Geometry.Point3d.Origin, 10);
          var mesh = Rhino.Geometry.Mesh.CreateFromSphere(sphere, 10, 10);
          Console.WriteLine("Created a mesh with {0} vertices and {1} Faces.", mesh.Vertices.Count, mesh.Faces.Count);
          Console.WriteLine("press any key to exit"); 
          Console.ReadKey();
        }
      }
      catch (Exception ex)
      {
        Console.Error.WriteLine(ex.Message);
      }
    }
```
> NOTE: You will need to add ` using Rhino.Runtime.InProcess;` at the top of the `Program.cs` file.

The `Program.cs` file now has the following code:
```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Reflection;
using System.Text;
using System.Threading.Tasks;
using Rhino.Runtime.InProcess;

namespace Sample_1
{
  class Program
  {

    static readonly string SystemDir = (string) Microsoft.Win32.Registry.GetValue
    (
      @"HKEY_LOCAL_MACHINE\SOFTWARE\McNeel\Rhinoceros\7.0\Install", "Path",
      Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.ProgramFiles), "Rhino WIP", "System")
    );

    
    static Program()
    {
      ResolveEventHandler OnRhinoCommonResolve = null;
      AppDomain.CurrentDomain.AssemblyResolve += OnRhinoCommonResolve = (sender, args) =>
      {
        const string rhinoCommonAssemblyName = "RhinoCommon";
        var assemblyName = new AssemblyName(args.Name).Name;

        if (assemblyName != rhinoCommonAssemblyName)
          return null;

        AppDomain.CurrentDomain.AssemblyResolve -= OnRhinoCommonResolve;
        return Assembly.LoadFrom(Path.Combine(SystemDir, rhinoCommonAssemblyName + ".dll"));
      };
    }

    static void Main(string[] args)
    {
      try
      {
        using (new RhinoCore(args))
        {
          var sphere = new Rhino.Geometry.Sphere(Rhino.Geometry.Point3d.Origin, 10);
          var mesh = Rhino.Geometry.Mesh.CreateFromSphere(sphere, 10, 10);
          Console.WriteLine("Created a mesh with {0} vertices and {1} Faces.", mesh.Vertices.Count, mesh.Faces.Count);
          Console.WriteLine("press any key to exit"); 
          Console.ReadKey();
        }
      }
      catch (Exception ex)
      {
        Console.Error.WriteLine(ex.Message);
      }
    }
  }
}

```

## 4. Debug the sample by pressing the `Start` button in Visual Studio.

![image](https://user-images.githubusercontent.com/1014562/66477712-fce05680-ea98-11e9-9e35-9e7a6a96a557.png)

You should see a console appear and print some text related to the geometry created.