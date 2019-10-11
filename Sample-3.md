# Sample-3: Rhino.Inside.UE
In this example, we will look at how to run Rhino inside of a host application. We will use Epic Games' Unreal Engine 4.23 as a test case. Unreal Engine is a popular game engine for authoring video games and archviz. Unreal Engine is Open Source and free to use and extend. There are also several ways to extend the functionality of Unreal Engine, including an extensive [C++ API](https://docs.unrealengine.com/en-US/API/index.html) and even a visual programming interface called [Blueprints](https://docs.unrealengine.com/en-US/Engine/Blueprints/index.html). 

This being said, Unreal Engine does not meet the technical criteria for being Rhino.Inside compatible as it does not ship with a .NET API. While it does have an extensive C++ API, Epic Games has not written any wrapper code to make it directly compatible with the RhinoCommon API. Luckily, some 3rd party developers have developed a project called [USharp](https://github.com/pixeltris/USharp). From the USharp README:
> USharp is a plugin for Unreal Engine (4.23) which allows for programming in C#.
> This project adapts various parts of mono-ue https://mono-ue.github.io/ and is roughly similar but has support for Mono, .NET Framework and .NET Core. The C++ code used is mostly PInvoke methods and the equivalent mono-ue backend code is mostly written in C#.
> This project currently isn't usable for most use cases. There are a lot of bugs and lacking features. Check back soon for updates!

We evaluated the library and found it to have sufficient functionality to begin testing running Rhino and Grasshopper inside Unreal Engine.

## 1. Setup the USharp library
Please ensure you've setup the Usharp library according to these instructions: https://github.com/mcneel/Rhino.Inside-Workshop/wiki/Setup#unreal-engine-423-and-usharp-setup