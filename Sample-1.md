# Rhino.Inside Sample-1: A basic console application
In this sample, we create a .NET Framework Console Application which demonstrates the basic elements needed to call into Rhino. In this sample, Rhino runs in the background.

## 1. Create a 64-bit Console Application.

  ##### 1.1 Open Visual Studio 2017 and create a new .NET Framework Console Application.

![image](https://user-images.githubusercontent.com/1014562/66470778-8f2d2e00-ea8a-11e9-8b92-ca4db2bdba85.png)

  ##### 1.2 In the Solution Explorer, Right-click on the project and select `Properties`. Select `Build` from the left hand side. Uncheck `Prefer 32-bit`. 

![image](https://user-images.githubusercontent.com/1014562/66477331-28167600-ea98-11e9-8f40-179bc91ffc6a.png)

## 2. Add the assembly references to the project. 
  
  ##### 2.1 In the Visual Studio Solution Explorer, right-click on `Sample-1 > References` and select `Manage NuGet Packages...` to open the NuGet Packages Manager. 

![image](https://user-images.githubusercontent.com/1014562/66552570-e0502700-eb49-11e9-9bcd-268cae87a019.png)

  ##### 2.2 In the NuGet Packages Manager, select `Browse`, enter `Rhino.Inside`. Once found, click `Install` to add the references.

> NOTE: The Rhino.Inside NuGet package adds references to RhinoCommon.dll, RhinoWindows.dll, and Grasshopper.dll and includes assembly resolving code found here: https://github.com/mcneel/rhino.inside/blob/master/DotNet/RhinoInside/Resolver.cs

![image](https://user-images.githubusercontent.com/1014562/66552335-72a3fb00-eb49-11e9-85db-8d1d3aee965a.png)

  ##### 2.3 You should see the Rhino.Inside reference under the References section of your project. 

![image](https://user-images.githubusercontent.com/1014562/66553098-cbc05e80-eb4a-11e9-851a-f790696be500.png)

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

  ##### 3.3 In the `Main` method, create a new `RhinoCore` object and run some RhinoCommon code.

```csharp
static void Main(string[] args)
{
  try
  {
    using (new Rhino.Runtime.InProcess.RhinoCore(args))
    {
      var sphere = new Rhino.Geometry.Sphere(Rhino.Geometry.Point3d.Origin, 10);
      var mesh = Rhino.Geometry.Mesh.CreateFromSphere(sphere, 10, 10);
      System.Console.WriteLine("Created a mesh with {0} vertices and {1} Faces.", mesh.Vertices.Count, mesh.Faces.Count);
      System.Console.WriteLine("press any key to exit"); 
      System.Console.ReadKey();
    }
  }
  catch (System.Exception ex)
  {
    System.Console.Error.WriteLine(ex.Message);
  }
}
```

The `Program.cs` file now has the following code:
```csharp
namespace Sample1
{
  class Program
  {
    static Program()
    {
      RhinoInside.Resolver.Initialize();
    }

    static void Main(string[] args)
    {
      try
      {
        using (new Rhino.Runtime.InProcess.RhinoCore(args))
        {
          var sphere = new Rhino.Geometry.Sphere(Rhino.Geometry.Point3d.Origin, 10);
          var mesh = Rhino.Geometry.Mesh.CreateFromSphere(sphere, 10, 10);
          System.Console.WriteLine("Created a mesh with {0} vertices and {1} Faces.", mesh.Vertices.Count, mesh.Faces.Count);
          System.Console.WriteLine("press any key to exit");
          System.Console.ReadKey();
        }
      }
      catch (System.Exception ex)
      {
        System.Console.Error.WriteLine(ex.Message);
      }
    }
  }
}
```

## 4. Debug the sample. 
Press the `Start` button in Visual Studio.

![image](https://user-images.githubusercontent.com/1014562/66477712-fce05680-ea98-11e9-9e35-9e7a6a96a557.png)

You should see a console appear and print some text related to the geometry created.

## 5. Extending the sample: Headless vs UI
So far this example has shown you how to run Rhino without a UI, or "headless" (though we really don't like to think about headless rhinos). When you construct the [`RhinoCore`](https://developer.rhino3d.com/wip/api/RhinoCommon/html/T_Rhino_Runtime_InProcess_RhinoCore.htm), you can pass a [`WindowStyle`](https://developer.rhino3d.com/wip/api/RhinoCommon/html/T_Rhino_Runtime_InProcess_WindowStyle.htm) which will determine how Rhino is used.
> NOTE: You can check out the RhinoCommon WIP Documentation here:  https://developer.rhino3d.com/wip/api/RhinoCommon/html/R_Project_RhinoCommon.htm