<img src="https://raw.githubusercontent.com/JensKrumsieck/ChemSharp/master/.github/unity.png" width="128"/>

;tldr; look at this example: https://github.com/JensKrumsieck/ChemSharpUnityExample

## Unity Support

ChemSharp does support the [Unity](https://unity.com) Game Engine for Visualization of e.g. Molecules. 
You simply need to use it in a MonoBehaviour. The example shown below creates a sphere with correct size wherever an atom is located and adds a basic material.

```csharp
using ChemSharp.Molecules;
using UnityEngine;

public class Test : MonoBehaviour
{
    // Start is called before the first frame update
    private string path = @"C:\molecule.cif";
    void Start()
    {
        var mol = Molecule.FromFile(path);
        foreach (var a in mol.Atoms)
        {
            var obj = GameObject.CreatePrimitive(PrimitiveType.Sphere);
            obj.transform.position = new Vector3(a.Location.X, a.Location.Y, a.Location.Z);
            obj.transform.localScale =
                new Vector3((a.CovalentRadius ?? 0f), (a.CovalentRadius ?? 0f), (a.CovalentRadius ?? 0f)) / 100f;
            var mat = new Material(Shader.Find("Standard"));
            ColorUtility.TryParseHtmlString(a.Color, out var col);
            mat.color = col;
            obj.GetComponent<Renderer>().material = mat;
        }
    }
}
```

## But!
You need to bring in the Dependencies yourself. The easiest way to bring in NuGet Packages into Unity is to create a separate C# Project (somewhere on your device) and reference all your needed NuGet Packages in this project. However the Project has to target the same Framework as Unity (e.g. netstandard2.1).

Add a nuget.config file in the solutions root directory:
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
     <config>
        <add key="globalPackagesFolder" value="packages"/>
    </config>    
    <packageRestore>
        <add key="enabled" value="true" />
        <add key="automatic" value="true" />
    </packageRestore>
</configuration>
```
and use this PowerShell Script to restore dependencies and copy the needed dll-Files into a "deps" Folder. Unity will do the rest for you if your destination folder is located in your project folder...
```powershell
$source=$MyInvocation.MyCommand.Path
$path=Split-Path $source -Parent
$dest=$path+"\deps\"
$source=$path+"\packages\"
dotnet restore
New-Item $dest -ItemType Directory -Force

Remove-Item "${source}netstandard.library" -Force -Recurse


$filter = [regex] "lib\\netstandard2.0"
Get-ChildItem -Path $source -Recurse -Include *.dll | Where-Object {$_.FullName -match $filter} | Copy-Item -Destination $dest

Remove-Item ${source} -Force -Recurse
```

A Example csproj-File can look like the following:
```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="ChemSharp.Molecules" Version="2.0.0" />
  </ItemGroup>
</Project>
```