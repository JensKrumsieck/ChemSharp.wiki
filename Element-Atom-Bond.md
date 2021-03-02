## Element
Elements expose all API Propertie which are loaded from the main [ChemSharp Package](https://github.com/JensKrumsieck/ChemSharp/blob/master/ChemSharp/Resources/elements.json). _(Using a json File created by https://github.com/JensKrumsieck/periodic-table)_
The Constructor accepts the Element's Symbol only:
```csharp
var element = new Element("He"); //Helium
```
#### public Properties
```csharp
//API
public string Name
public string Symbol
public string Appearance 
public double AtomicWeight
public int AtomicNumber
public int Group
public int Period
public string Block
public string Category
public string ElectronConfiguration
public double? Electronegativity
public int? CovalentRadius
public int? AtomicRadius
public int? VdWRadius
public string CAS
//end API

public string Color //from https://github.com/JensKrumsieck/ChemSharp/blob/master/ChemSharp/Resources/colorData.txt
public bool IsMetal
public bool IsMetalloid
public bool IsNonMetal
public static Dictionary<string, int> DesiredSaturation
```

## Atom
Atom extends Element by adding a Location in 3D Space (```public Vector3 Location```) using ```Vector3``` from ```System.Numerics```.
A new Atom can also be created by using the base-Constructor. The Location is usually passed in object initializer.
```csharp
var carbon = new Atom("C"){ Location = new Vector3(0,1,0) };
```
The Location property can be used for Mathematics using [ChemSharp.Mathematics](https://github.com/JensKrumsieck/ChemSharp/tree/master/ChemSharp/Mathematics).

## Bond
The Bond Class holds two Atom references and can accept a bond order (```int Order```) and can be flagged as aromatic (```bool isAromatic```).  
```chsharp
var carbon = new Atom("C"){ Location = new Vector3(0,1,0) };
var nitrogen = new Atom("N"){ Location = new Vector3(0,0,0) };
var bond = new Bond(carbon, nitrogen);
```
There is also a public property containing the bonds Length
```csharp
public float Length => Atom1.DistanceTo(Atom2);
```