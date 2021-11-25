# ChemSharp
ChemSharp has been designed in a modular way. First, you have to select the packages that are relevant for your project. The following are available for selection
* **ChemSharp (Base)** - Contains an intersection of interfaces and extensions, as well as constants. Usually it is not enough to install only the base package.
* **ChemSharp.Molecules** - Contains all the classes needed to load and save molecules from the [supported file types](https://github.com/JensKrumsieck/ChemSharp/wiki/Supported-Files), as well as some classes to create, for example, molecular formulae, molecular weights and elemental analyses. The basic types "Element, Atom, Bond, Molecule" are also included. - This package is used, for example, by [CHN Tool](https://github.com/JensKrumsieck/CHN-Tool) and [PorphyStruct](https://github.com/JensKrumsieck/PorphyStruct).
* **ChemSharp.Spectroscopy** - Contains classes needed to load and save spectra from the [supported file types](https://github.com/JensKrumsieck/ChemSharp/wiki/Supported-Files), as well as the base class "Spectrum". - This package is used by [SPCViewer](https://github.com/JensKrumsieck/SPCViewer), for example.
* **ChemSharp.UnitConversion** - Contains classes needed to convert units (energy, mass, etc.) -  - This package is used by [SPCViewer](https://github.com/JensKrumsieck/SPCViewer), for example.
* **ChemSharp.Rendering** (experimental) - Is able to render SVG Images of Molecules.

You can access the packages via NuGet:
| | |
|-|-|
| `ChemSharp` | [![Nuget (with prereleases)](https://img.shields.io/nuget/vpre/ChemSharp)](https://www.nuget.org/packages/ChemSharp/) |
| `ChemSharp.Molecules` | [![Nuget (with prereleases)](https://img.shields.io/nuget/vpre/ChemSharp.Molecules)](https://www.nuget.org/packages/ChemSharp.Molecules/) |
| `ChemSharp.Molecules.Blazor` | [![Nuget (with prereleases)](https://img.shields.io/nuget/vpre/ChemSharp.Molecules.Blazor)](https://www.nuget.org/packages/ChemSharp.Molecules.Blazor/) |
| `ChemSharp.Spectroscopy` | [![Nuget (with prereleases)](https://img.shields.io/nuget/vpre/ChemSharp.Spectroscopy)](https://www.nuget.org/packages/ChemSharp.Spectroscopy/) |
|`ChemSharp.UnitConversion` | [![Nuget (with prereleases)](https://img.shields.io/nuget/vpre/ChemSharp.UnitConversion)](https://www.nuget.org/packages/ChemSharp.UnitConversion/) |
| `ChemSharp.Rendering` *deprecated* | [![Nuget (with prereleases)](https://img.shields.io/nuget/vpre/ChemSharp.Rendering)](https://www.nuget.org/packages/ChemSharp.Rendering/)|

### [Getting Started: Molecules](https://github.com/JensKrumsieck/ChemSharp/wiki/Getting-Started---Molecules)
### [Getting Started: Spectra](https://github.com/JensKrumsieck/ChemSharp/wiki/Getting-Started---Spectra)