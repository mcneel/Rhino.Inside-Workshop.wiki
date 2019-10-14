# Rhino.Inside Sample-4: Rhino.Inside.UE Part 2
This example builds upon [Sample-3]() and adds a connection to Grasshopper.

## 1. Create a new Unreal Engine C# project
Please follow step 1 of [Sample-3](). For the purpose of this sample, our Unreal project is called `Sample4`.

## 2. Add the assembly references to the project.
Please follow step 2 of the first sample: https://github.com/mcneel/Rhino.Inside-Workshop/wiki/Sample-1#2-add-the-assembly-references-to-the-project

## 3. Write code to call Grasshopper.
We should already have a `ASample4Actor` class that derives from `AActor`.

##### 3.1 Add a `static` constructor to the class and add assembly resolving code from the Rhino.Inside NuGet package.
```csharp
static ASample4Actor()
{
  RhinoInside.Resolver.Initialize();
}
```
##### 3.2 Add a static variable to the class for storing the RhinoCore object.
```csharp
[UClass, BlueprintType, Blueprintable]
class ASample4Actor : AActor
{
  static RhinoCore rhinoCore;
// ...

```
##### 3.3 Create a method called `LaunchRhino()` and decorate it with `[UFunction, BlueprintCallable]`. Create a new RhinoCore object in this method and add logic to check if Rhino is already loaded.
```csharp
[UFunction, BlueprintCallable]
public void LaunchRhino()
{
  if (rhinoCore == null)
    rhinoCore = new RhinoCore(new string[] { "/NOSPLASH" }, WindowStyle.Hidden);
}
```

##### 3.4 Create a variable to store the Grasshopper plugin GUID. We will use this to launch Grasshopper.

```csharp
[UClass, BlueprintType, Blueprintable]
class ASample4Actor : AActor
{
  static RhinoCore rhinoCore;
  static readonly Guid GrasshopperGuid = new Guid(0xB45A29B1, 0x4343, 0x4035, 0x98, 0x9E, 0x04, 0x4E, 0x85, 0x80, 0xD9, 0xCF);
// ...
```

##### 3.5 Create a method to launch Grasshopper. We will decorate this method so we can call it from the Blueprint Editor.

We first check if we can load the Grasshopper plugin, then we subscribe to the `CanvasCreated` event, and finally, we launch the Grasshopper interface with `RunScript`.

```csharp
[UFunction, BlueprintCallable]
public static void LaunchGrasshopper()
{
  if (!PlugIn.LoadPlugIn(GrasshopperGuid))
    return;
  Rhino.RhinoApp.RunScript("!_-Grasshopper _W _T ENTER", false);
}
```

## 4. Debug the sample and create a Blueprint from the `ASample4Actor` object.

##### 4.1 Find the `Sample4Actor` class in the Unreal Engine Editor `Modes > Place` tab and drag it into the scene.
  ##### 4.2 Select the `Sample4Actor` object from the `World Outliner`.
  ##### 4.3 In the `Details` panel, click on `Blueprint/Add Script`. Accept the default conditions. You should now have a `Sample4Actor_Blueprint` object in the `World Outliner` and in the `Content Browser`. Unreal Engine automatically opens the Blueprint Editor for this object.
  ##### 4.4 In the `Sample4Actor_Blueprint` Blueprint Editor, switch to the `Event Graph` tab.
  ##### 4.5 Navigate to the `Event BeginPlay` node. This is the same method that is called when we press play.
![image](https://user-images.githubusercontent.com/1014562/66656003-6c8f4680-ec3d-11e9-9a36-6aeec93b9e5a.png)
  ##### 4.6 Click and drag from the arrow icon on the lower right hand side of the node, dragging the cable away from the icon, and release click to open the `Executable Actions` panel.
  ##### 4.7 Search for the `LaunchRhino()` method from our class and click on it.
  ##### 4.8 From the end of the `LaunchRhino()` method, cluck and drag, search for the `LaunchGrasshopper()` method, click on the result to add the node to the blueprint.
  ##### 4.9 Save and compile the blueprint. Close the Blueprint Editor. Press `Play`. Rhino and Grasshopper should open.

## 5. Handle Grasshopper events.

##### 5.1 Subscribe to the `CanvasCreated` event in the `LaunchGrasshopper()` method.

```csharp
[UFunction, BlueprintCallable]
public static void LaunchGrasshopper()
{
  if (!PlugIn.LoadPlugIn(GrasshopperGuid))
    return;

  Grasshopper.Instances.CanvasCreated += Instances_CanvasCreated;
  Rhino.RhinoApp.RunScript("!_-Grasshopper _W _T ENTER", false);

}
```

##### 5.2 Create a method to handle the `CanvasCreated` event. In this method, we'll subscribe to the `DocumentChanged` event.
```csharp
private void Instances_CanvasCreated(GH_Canvas canvas)
{
  Grasshopper.Instances.ActiveCanvas.DocumentChanged += ActiveCanvas_DocumentChanged;
}
```
##### 5.3 Create a `static` variable to store the current Grasshopper Definition object.
```csharp
[UClass, BlueprintType, Blueprintable]
class ASample4Actor : AActor
{
  static Rhino.Runtime.InProcess.RhinoCore rhinoCore;
  static readonly Guid GrasshopperGuid = new Guid(0xB45A29B1, 0x4343, 0x4035, 0x98, 0x9E, 0x04, 0x4E, 0x85, 0x80, 0xD9, 0xCF);
  static GH_Document definition;
// ...
```
##### 5.4 Create a method to handle the `DocumentChanged` event. In this event, we'll subscribe to the `SolutionEnd` event of the active definition.
```csharp
private void ActiveCanvas_DocumentChanged(GH_Canvas sender, GH_CanvasDocumentChangedEventArgs e)
{
  definition = e.NewDocument;
  definition.SolutionEnd += Definition_SolutionEnd;
}
```
##### 5.5 Create a method to handle the `SolutionEnd` event.
>NOTE: The `FMessage.Log()` method allows us to output information to the Unreal Editor Output Log.
```csharp
private void Definition_SolutionEnd(object sender, GH_SolutionEventArgs e)
{
  FMessage.Log(ELogVerbosity.Warning, "Solution Ended");
  // TODO: Add code to harvest display meshes when the Grasshopper Definition solution completes solving.
}
```

##### 5.6 Start debugging. 
Once Unreal Editor is open, drag the actor blueprint to the 3d scene and press `Play`. After Grasshopper opens, try to put some components on the canvas. The Unreal Editor Output Log should show `Solution Ended` after you add components to the Grasshopper canvas.

## 6. Pass geometry from Grasshopper to Unreal Engine.

##### 6.1 Add two lists to store the mesh vertex and face data.
```csharp
[UClass, BlueprintType, Blueprintable]
class ASample4Actor : AActor
{
  static RhinoCore rhinoCore;
  static readonly Guid GrasshopperGuid = new Guid(0xB45A29B1, 0x4343, 0x4035, 0x98, 0x9E, 0x04, 0x4E, 0x85, 0x80, 0xD9, 0xCF);
  static GH_Document definition;

  [UProperty, EditAnywhere, BlueprintReadWrite]
  public IList<FVector> VertList => null;

  [UProperty, EditAnywhere, BlueprintReadWrite]
  public IList<int> FaceIDList => null;

  // ...
```

##### 6.2

