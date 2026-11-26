# Scripting Parametric Blocks

Parametric Blocks has a small API for C# and Python scripts: in Rhino's Script Editor, in Grasshopper script components, or in your own plug-in. It covers Parametric Block Definitions (list, import, update) and Parametric Block Instances (insert, read and change parameters, regenerate). The plug-in must be installed and loaded; it loads when Rhino starts.

Everything is on one class, `ParamBlocks.Api.ParametricBlocks`. This class is kept stable between versions. The other classes in the plug-in's assemblies are not.

## Getting it

**Python 3**

```python
import clr
clr.AddReference("ParamBlocks.Core")
from ParamBlocks.Api import ParametricBlocks

pb = ParametricBlocks.Active          # the active document
```

**C#**

```csharp
#r "ParamBlocks.Core.dll"
using ParamBlocks.Api;

var pb = ParametricBlocks.Active;     // or ParametricBlocks.For(doc)
```

Both find the assembly by name, because the plug-in has already loaded it; no path is needed. A script that should not reference anything can ask Rhino for the same object:

```python
pb = Rhino.RhinoApp.GetPlugInObject("Parametric Blocks")
```

```csharp
dynamic pb = Rhino.RhinoApp.GetPlugInObject("Parametric Blocks");
```

## An example

```python
import Rhino
from Rhino.Geometry import Plane, Point3d, Vector3d, LineCurve

pb.ImportDefinition(r"C:\library\Bed.gh")                     # embeds it; does nothing if it is already there
print(list(pb.Definitions))                                   # ['Bed']
for p in pb.ParametersOf("Bed"):
    print(p.Name, p.Kind, p.Default, list(p.Choices))

# an instance on a plane; parameter names each followed by a value
bed = pb.Insert("Bed", Plane(Point3d(500, 0, 0), Vector3d.ZAxis), "Size", "BR King 193×203", "Rug", True)

print(pb.GetValue(bed, "Size"))                               # 'BR King 193×203'
pb.SetValues(bed, "Bedside", "None", "Rug", False)            # the instance keeps its id

# a geometry parameter: give it where it is in the model
railing = pb.Insert("Railing", Plane.WorldXY, "Guides", LineCurve(Point3d(0, 0, 0), Point3d(3000, 0, 0)))

for instance in pb.Instances("Bed"):                          # ids of every Bed in the document
    pb.SetValues(instance, "Rug", True)
```

One run of a script is one Undo step, as for any Rhino command.

## Values

| Parameter | Give | Get back |
|---|---|---|
| Number, Integer | a number | a number |
| Boolean | `True` / `False` | a bool |
| Text | text | text |
| Choice (a Value List) | the item's label, or its expression | the label |
| Geometry | a `GeometryBase` or a list of them, in **world coordinates and document units**, where the instance is going to be | `GetGeometry(id, name)`: copies in world coordinates |

An instance stores its geometry parameters in its own frame, so moving the instance moves them with it. The API converts for you in both directions.

A value outside a slider's range is clamped, as in Properties.

## Members

**Definitions**

| | |
|---|---|
| `Definitions` | The names of the Parametric Block Definitions in the document. |
| `HasDefinition(name)` | |
| `ImportDefinition(ghPath)` | Embeds a .gh, with the definitions it carries. Returns its name. Changes no instance: a definition it carries that differs from the document's comes in beside it under another name (`Door (1)`), and another version of a definition the document has is registered without moving its instances. |
| `UpdateDefinition(ghPath)` | What `PBUpdate` does: the .gh replaces the definition with the same id, and every instance that uses or contains it is updated. Returns how many instances were updated. |
| `ParametersOf(definition)` | The parameters: `Name`, `Kind`, `Default`, `Min`, `Max`, `Choices`, `Description`. |

**Instances**

| | |
|---|---|
| `Insert(definition, plane, name, value, …)` | Places an instance. Parameters you leave out take their defaults. Returns the object's id. |
| `Insert(definition, transform, values)` | The same with a transform (it may scale or mirror) and a dictionary of values. |
| `Instances()`, `Instances(definition)` | The ids of the Parametric Block Instances in the document. Instances nested inside other blocks are not objects of the document and are not listed. |
| `IsInstance(id)`, `DefinitionOf(id)`, `StateOf(id)` | `StateOf` is `ok`, or `stale` when the instance's last solve failed and it shows older geometry. |
| `GetValues(id)`, `GetValue(id, name)`, `GetGeometry(id, name)` | |
| `SetValues(id, name, value, …)`, `SetValues(id, values)` | Changes parameters. If the new values can't be solved, the instance keeps its geometry and the call raises an error. |
| `Regenerate(id)` | Solves the instance again. |

Problems are raised as errors (`InvalidOperationException` in C#) with the reason in the message: an unknown definition name, an object that is not a Parametric Block Instance, a solve that failed.

## Making instances in a Grasshopper script

A script component inside a definition can also make the Parametric Block Instances the definition places (see [Blocks inside blocks](definition-authoring.md#blocks-inside-blocks)): output `ParamBlocks.Core.ChildPlacement` items into a Parametric Block Instance parameter in `PB:OUT`. Each has the child's `DefinitionId`, a `Transform`, `Values` and `Guides` (geometry parameters, in your definition's space). The definition must still carry the child: keep a Parametric Block Definition parameter that holds it on the canvas. `ChildPlacement` is not part of the stable API yet.
