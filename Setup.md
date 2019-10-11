# Setup
From this point forward we assume you've already installed all of the required software.

## Visual Studio 2017 Setup
You should set Visual Studio 2017 to use `Package Reference` for referencing NuGet packages.
In Visual Studio 2017, go to `Tools > Options > NuGet Package Manager`. Under `Package Management` set `Default package manager format` to `Package Reference`. If you want an option, check `Allow format selection on first package install`. Click OK.

![image](https://user-images.githubusercontent.com/1014562/66566679-db996c00-eb65-11e9-97e8-6685e401b4c9.png)

## Unreal Engine 4.23 and USharp Setup
Since Rhino.Inside is based on .NET, the host application should have a .NET API. Unreal Engine has a C++ API. In order to facilitate working with Rhino.Inside, we can use the [USharp project](https://github.com/pixeltris/USharp), which provides a .NET wrapper around some of UE's C++ API as well as some tools to properly format our assemblies. 
The [USharp setup](https://github.com/pixeltris/USharp/wiki/Plugin-Setup) goes through some steps to compile the source code for some of these tools. We've had to change one variable in the source code to make Grasshopper work within Unreal. In order to skip the compilation steps, we've prepared a compiled version of USharp which you will need to install. 

1. Download this zip:
2. Unzip the contents to the `C:\Program Files\Epic Games\UE_4.23\Engine\Plugins` directory. The contents should unzip into a directory named `USharp`.
3. Run the USharp plugin installer found in `C:\Program Files\Epic Games\UE_4.23\Engine\Plugins\USharp\Binaries\Managed\PluginInstaller\PluginInstaller.exe`
