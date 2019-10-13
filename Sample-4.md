# Rhino.Inside Sample-4: Rhino.Inside.UE Part 2
This exampple builds upon [Sample-3]() and adds a connection to Grasshopper.

## 1. Create a new Unreal Engine C# project
Please follow step 1 of [Sample-3](). For the purpose of this sample, our Unreal project is called `Sample4`.

## 2. Add the assembly references to the project.
Please follow step 2 of the first sample: https://github.com/mcneel/Rhino.Inside-Workshop/wiki/Sample-1#2-add-the-assembly-references-to-the-project

## 3. Write code to call Grasshopper.
For this sample, we will create a class that derives from `AActor`. We will eventually add code to launch Grasshopper and pass geometry to Unreal Engine.
##### 3.1 Rename the file name of `Sample4GameMode.cs` to `Sample4Actor`.
> NOTE: changing the file name has no effect on the functionality of the file.

##### 3.2 Change the name of the `ASample4GameMode` class to `ASample4Actor` and change the class from which it inherits from `AGameMode` to `AActor`.
> NOTE: All class names must be prefixed with the same first letter as the class they are derived from. For example, if you are deriving from `AGameMode`, your class name should start with an `A` resulting in `AMyGameMode`. This is imposed by USharp to maintain consistency with the Unreal Engine C++ API. 

##### 3.3 Add a `static` constructor to the class and add assembly resoliving code from the Rhino.Inside NuGet package.
```csharp
static ASample3Actor()
{
  RhinoInside.Resolver.Initialize();
}
```
##### 3.4 Add a variable to the class for storing the RhinoCore object.
```csharp
[UClass, BlueprintType, Blueprintable]
class ASample4Actor : AActor
{
  RhinoCore rhinoCore;
// ...

```
##### 3.5 Override the inherited Initialize() public method. If you begin typing public override you should see all of the inherited methods. Select Initialize(FObjectInitializer initializer).
> NOTE: the Unreal Engine Editor only calls the `Initialize(FObjectInitializer initializer)` overload. It will get called twice, once when the Editor loads, and again when the `Play button is pressed.
```csharp
public override void Initialize(FObjectInitializer initializer)
{
  base.Initialize(initializer);
}
```
##### 3.6 Create a new RhinoCore object in the Initialize method and add logic to check if Rhino is already loaded.
```csharp
public override void Initialize(FObjectInitializer initializer)
{
  base.Initialize(initializer);
  if(rhinoCore==null)
    rhinoCore = new Rhino.Runtime.InProcess.RhinoCore();
}
```

##### 3.7 Create a variable to store the Grasshopper plugin GUID. We will use this to launch Grasshopper.

```csharp
[UClass, BlueprintType, Blueprintable]
class ASample4Actor : AActor
{
  RhinoCore rhinoCore;
  static readonly Guid GrasshopperGuid = new Guid(0xB45A29B1, 0x4343, 0x4035, 0x98, 0x9E, 0x04, 0x4E, 0x85, 0x80, 0xD9, 0xCF);
// ...
```

##### 3.8 Create a method to launch Grasshopper. We will decorate this method so we can call it from the Blueprint Editor.

We first check if we can load the Grasshopper plugin, then we subscribe to the `CanvasCreated` event, and finally, we launch the Grasshopper interface with `RunScript`.


```csharp
[UFunction, BlueprintCallable]
public static void LaunchGrasshopper()
{
  if (!PlugIn.LoadPlugIn(GrasshopperGuid))
    return;

  Grasshopper.Instances.CanvasCreated += Instances_CanvasCreated;

  var ghInit = Rhino.RhinoApp.RunScript("!_-Grasshopper _W _T ENTER", false) ? true : false;

}
```

## 4. Debug the sample and create a Blueprint from the `ASample4Actor` object.

## 5. 

##### 3.9 Create a method to handle the `CanvasCreated` event. In this method, we'll subscribe to the `DocumentChanged` event.
```csharp
private void Instances_CanvasCreated(GH_Canvas canvas)
{
  Grasshopper.Instances.ActiveCanvas.DocumentChanged += ActiveCanvas_DocumentChanged;
}
```
##### 3.10 Create a variable to store the current Grasshopper Definition object.
```csharp
[UClass, BlueprintType, Blueprintable]
class ASample4Actor : AActor
{
  Rhino.Runtime.InProcess.RhinoCore rhinoCore;
  static readonly Guid GrasshopperGuid = new Guid(0xB45A29B1, 0x4343, 0x4035, 0x98, 0x9E, 0x04, 0x4E, 0x85, 0x80, 0xD9, 0xCF);
  GH_Document definition;
// ...
```
##### 3.11 Create a method to handle the `DocumentChanged` event. In this event, we'll subscribe to the `SolutionEnd` event of the active definition.
```csharp
private void ActiveCanvas_DocumentChanged(GH_Canvas sender, GH_CanvasDocumentChangedEventArgs e)
{
  definition = e.NewDocument;
  definition.SolutionEnd += Definition_SolutionEnd;
}
```


##### 3.12 Create a method to handle the `SolutionEnd` event.
```csharp
private void Definition_SolutionEnd(object sender, GH_SolutionEventArgs e)
{
  // TODO: Add code to harvest display meshes when the Grasshopper Definition solution completes solving.
}
```

