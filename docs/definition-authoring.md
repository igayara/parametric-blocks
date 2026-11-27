# Authoring a Parametric Block Definition

A Parametric Block Definition is a Grasshopper 1 definition (.gh) with three named groups. The plugin embeds it in the .3dm and solves it to build each Parametric Block Instance (each placed block). It reads only what is inside the groups, as described here; everything else on the canvas is your logic, grouped or not.

| Group | Holds | Required |
|---|---|---|
| `PB:META` | One Panel: the definition's identity | Yes (import can create it) |
| `PB:IN` | The parameters users set per instance | No: without it every instance is the same |
| `PB:OUT` | The geometry of each instance, and optionally messages | Yes |

Each group must appear only once. Group names are matched ignoring case and surrounding spaces.

A complete definition at a glance (the bookshelf used in the examples below, [`samples/Bookshelf.gh`](../samples/Bookshelf.gh)):

```
PB:META   Panel   name: Bookshelf
                  id: 2f8d0c1a-7b3e-4e5f-9a1b-6c4d2e8f0a11
                  version: 1
                  units: cm

PB:IN                                               PB:OUT
  Width     Number Slider ─┐                     ┌─  Body           Brep param
  Shelves   Number Slider ─┼──  your logic   ────┼─  Plan outline   Curve param
  Finish    Value List    ─┘                     └─  Messages       Text param
```

## Identity: `PB:META`

One Panel in the `PB:META` group, with one `key: value` per line. Keys are case-insensitive, lines starting with `#` are comments, and unknown keys are ignored.

```
name: Bookshelf
id: 2f8d0c1a-7b3e-4e5f-9a1b-6c4d2e8f0a11
version: 1
units: cm
description: Wall bookshelf sized by width and number of shelves
origin: back-left corner in plan, at floor level; the front faces +Y
```

| Key | | Rule |
|---|---|---|
| `name` | Required | Shown everywhere and used in block and file names, so it can't contain `\ / : * ? " < > \|`. |
| `id` | Required | A GUID made once (`[guid]::NewGuid()` in PowerShell) and never changed. It's how a later file is recognised as a new version of this definition rather than a different one. |
| `version` | Required | An integer, starting at 1. Raise it with every change you publish (see Versions). |
| `units` | Required | `mm`, `cm`, `m`, `in` or `ft`, in lower case: the units you model in. |
| `description` | Optional | One line, shown in the Parametric Blocks panel (`PBManager`). |
| `layers` | Optional | `as named` puts each output on the layer its NickName names (see Layers). |
| `origin`, `author`, etc | Optional | Notes for whoever edits the .gh. Not shown to users. |

Import can write the required keys for you. When any of them is missing (or the whole group), an interactive `PBImport` opens **Prepare Parametric Block Definition**: it proposes the file name as `name` and the document's units, adds a new `id` and `version: 1`, and saves them into the .gh (a new `PB:META` group goes above your canvas). The same dialog names any parameter or output that has no NickName (or shares one), suggesting the name of what it's wired to, and lets you write each parameter's description. Check the units it chose.

## Parameters: `PB:IN`

Every object in `PB:IN` is one parameter. Its current value (or internalised data) is the default. Currently accepted parameter types (anything else is rejected). The Remote Control Panel's widgets become the same controls in Rhino's Properties panel; its Button is refused, because an instance keeps no momentary state (it would always show its not-pressed result: use a Boolean Toggle), and its Colour Swatch isn't a parameter type yet:

| Grasshopper object | Parameter | Users get |
|---|---|---|
| Number Slider | Number (float slider) or Integer (integer, even or odd slider), with the slider's range and decimals | A slider like Grasshopper's Remote Control Panel, plus a number box for exact values. Dragging previews the instances live; the release applies the value (one Undo). Values outside the range are clamped; even and odd sliders only take even or odd values |
| Value List | Choice | A dropdown of the item labels |
| Boolean Toggle | Boolean | A switch, as in the Remote Control Panel |
| Panel | Text | A text box |
| Number, Integer, Boolean or Text param | Number, Integer, Boolean or Text, without a range | A number box, a switch or a text box |
| Geometry param: Point, Curve, Surface, Brep, Mesh, SubD or Geometry | Geometry | **Pick…** when inserting; edit mode (double-click) afterwards |

Every parameter has:
- **A NickName** (required), unique among the parameters. It is the parameter's label in Rhino and the key its value is stored under on every instance, so don't rename it once instances exist. New sliders have none, and the defaults of other objects (`Toggle`, `List`, `Crv`) pass but read badly. **Name everything.** Rhino shows no unit beside a value, so put one in the NickName where it helps: `Width (cm)`, `Angle (°)`. `PBSet` also accepts the name without the bracket, `Width`.
- **A Description** (recommended): the parameter's tooltip in Insert, Properties and edit mode. Grasshopper's interface can't set it natively: see Descriptions.
- **A value.** Internalise one in Number, Integer, Boolean and Text params; empty, they default to 0, false or empty text.
- **Nothing wired into it.** Parameters are sources.

### Value Lists

Each item has a label (what users see) and an expression (what instances store). Therefore expressions must be kept permanent when versioning; labels can change at any time.

### Geometry parameters

- **Input only.** An instance shows only what comes out of `PB:OUT`. To show the geometry itself (a wall's line), wire it to an output.
- **Encapsulated, not referenced.** The geometry is copied into the instance, in block coordinates and definition units. It moves, copies and mirrors with the instance, and nothing breaks when the objects it came from change or are deleted. Geometry picked during Insert stays where it is in the model, stored relative to the insertion point clicked next.
- **Edit mode.** Double-clicking an instance shows its geometry parameters as ordinary Rhino objects. Users edit them with any Rhino tool, the instance previews live, and **Done** applies the change.
- **The number of defaults decides one or many.** One internalised object (**Set one Curve**): users edit exactly one. Two or more (**Set Multiple Curves**): they can draw any number. A param whose Access is list or tree, set by code, also takes any number.
- **Always internalise a default.** Insert uses it until the user picks something, and import test-solves with it.
- **Prefer Curve** to the narrower params: with Curve users can draw anything. Line, Arc and Circle take only their own shape (also after an edit turns it into a NURBS curve); any other curve fails the solve and the instance keeps its geometry. Rectangle takes any curve and silently fits a rectangle of its own to it.
- **Name them for the user.** A definition can have several (a `Wall` curve and a `Floor` outline). Users edit one at a time, choosing it by NickName in edit mode.

### Descriptions

Grasshopper's interface can't set an object's Description. Set it with Python 3 in Rhino's Script Editor, with the definition open on the canvas, then save the .gh (this sets the first object with that NickName):

```python
import Grasshopper
doc = Grasshopper.Instances.ActiveCanvas.Document
next(o for o in doc.Objects if o.NickName == "Width").Description = "Overall width, in cm"
```

The MetaHopper plug-in (Food4Rhino) does the same from the canvas.

## Outputs: `PB:OUT`

`PB:OUT` holds params only, wired from your logic.

- **Geometry.** Each geometry param is one output, with a NickName unique among the outputs. Everything it carries, in every branch, becomes block geometry. An output may be empty for some values, but with the default values the outputs together must produce at least one object. Annotations (text entities, dimensions, leaders) and hatches can't be block geometry yet: they're skipped with a warning.
- **Ordinary blocks.** A Grasshopper Block Instance in a geometry output becomes an ordinary Rhino block instance inside the Parametric Block Instance (see Ordinary blocks).
- **Messages.** Any other param (a Text param, a Panel) carries messages. Each non-empty item is shown under Information in the Properties panel after a solve. Start it with `WARN:` to show it as a warning, for example a failed code check.

### Layers

- By default every output goes on the user's home layer (Options › Parametric Blocks; Rhino's Default layer unless changed), and output NickNames are plain names (`Body`, `Plan outline`).
- With `layers: as named` in `PB:META`, each output's NickName is a full layer path (`Furniture::Shelving`, `Plan::Furniture outline`), created if missing.
- On the home layer the geometry is By Parent: the instance's own layer sets colour, linetype, print settings and material, like an ordinary block.
- On named layers each part is By Layer: its layer sets how it looks, so an office layer standard styles every instance, and turning `Plan::Furniture outline` off hides that part of every instance. Instances computed before this rule (version 0.1.2) keep their old look until `PBRegenerate`; opening such a file says how many there are.

### Ordinary blocks

A definition can place instances of ordinary Rhino blocks: the people of a crowd, the trees of a row, the cars of a parking lot. Each one stays a block in the model, listed in the Block Manager under its own name, instead of a copy of its geometry in every instance.

- **Wire Block Instances to a geometry output.** Grasshopper's Model Block Instance component (Rhino tab) makes them from a Block Definition and a plane or transform; so can a script (`GH_InstanceReference` with its `ModelInstanceDefinition`). An output may mix them with geometry. Its NickName decides the layer of the instances, as for geometry.
- **The definition carries the blocks.** A Block Definition must live in the .gh, not in the Rhino model: make it in Grasshopper (Define Block Definition, or a script), or reference one from the model and **Internalise** it. One that only exists in your model fails the solve on every other computer.
- **The first use creates the block** in the Rhino document, under the Block Definition's name, in document units. Each object goes on the layer it names in Grasshopper (created if missing, By Layer); an object that names none goes on the output's layer.
- **The document's block wins.** If the document already has a block with that name, it is used as it is, and the one in the definition is ignored: instances placed by hand and by definitions share one block, and what you change with BlockEdit stays. To get the definition's version, rename or delete the document's first.
- **An instance has no parameters.** Once placed it is Rhino's: `Explode` on the Parametric Block Instance leaves ordinary block instances.
- **A block may contain blocks**, carried the same way.
- The blocks stay in the document when no instance uses them any more, like any block: `Purge` removes them.
- Placements are in your definition's space and units; a block keeps its own size.
- Names starting with `*PB:` are reserved.

## Blocks inside blocks

A definition can place Parametric Block Instances of other definitions: a Room that places Beds, an Apartment made of Walls, Doors and furniture. The children are ordinary Parametric Block Definitions, usable on their own too.

**In Grasshopper**

1. Drop an **Insert Parametric Block Instance** component (Rhino tab › Parametric Blocks).
2. Right-click its **Definition** input › **Set Parametric Block Definition**, and pick one of the Rhino document's definitions or a .gh file. The definition's name shows under the component, and its parameters appear as inputs.
3. Give it a **Plane**: where the instance goes, in your definition's space. The other inputs are the child's parameters, one each. An input you leave unwired keeps the child's default.
4. Wire its output to a **Parametric Block Instance** parameter (Params › Rhino) grouped in `PB:OUT`, or group the component itself in `PB:OUT`. The NickName is the output's name, and decides the layer as it does for geometry.

The Definition input holds the definition itself, not a link to the Rhino document, so it is saved into your .gh. Whoever imports your definition gets the ones it contains with it; there is nothing to package and nothing to forget.

To use one definition in several places, set it once on a **Parametric Block Definition** parameter (Params › Rhino; the same right-click menu) and wire that into each Definition input. This is how Grasshopper's own Model Block Instance component takes its block definition.

- **Numbers are the child's own values**, in the child's units: a Door's `Width` is what you would type into that Door's Properties.
- **Geometry is given where your definition has it.** A wall's axis is the curve as it runs in the Apartment. The plug-in moves it into the child's frame and units.
- The Rhino viewport shows the instances while you work, like any Grasshopper preview.
- **You don't rebuild the child's controls.** Right-click an input › **Extract parameter** puts a copy of the control the child has in `PB:IN` beside the component, wired in: its slider with its range, its Value List with its items, its toggle. Right-click the component › **Extract all parameters** does it for every input that has no wire. A geometry parameter comes empty, for you to fill. The copies are yours from then on: if the child's definition later changes a list or a range, change them here too.
- Setting another version of the same definition keeps the wires into the inputs both versions have.
- One component, one set of inputs. If two definitions arrive on the Definition wire, the inputs are those of the first, and the other takes the values of the inputs with the same names.
- **Bake** on the component or the parameter puts real Parametric Block Instances in the Rhino document, once. This works on any canvas, not only in a definition.

**Reading what an instance is made of**

A typical definition only places its children. When your logic needs what a child computes (a Wall that opens where a Door's frame turns out to be), read it:

1. Drop a **Deconstruct Parametric Block Instance** component (same tab) and wire the Insert component's output into it.
2. It gets one output per output of the child's definition, with the same names. Each carries what that output holds, where the instance is and in your definition's units: geometry, or the Parametric Block Instances nested in the child.
3. Use those like any geometry in your logic.

- It only reads. The plug-in still builds the child, from the same definition, so what you read is what ends up in the instance. When the child's definition is updated, the instances of every definition that reads it are rebuilt too.
- It reads one level, like Grasshopper's own block components: an instance nested in the child comes out as a Parametric Block Instance, which you can wire into another Deconstruct component. Right-click › **Recursively deconstruct nested Parametric Block Instances** replaces each nested instance, in its own output, by the geometry of everything it contains.
- An instance read this way is a description, not the object. Wired to `PB:OUT`, it places another one beside the one inside the child.
- The outputs follow the definition of the instance wired in. An output the new definition also has keeps its wires.
- This works on any canvas, not only in a definition.

**On an ordinary canvas**

The same components work in everyday Grasshopper files, outside any definition, and two more read the Rhino model:

- **Query Parametric Block Instances** gives the instances placed in the Rhino document: all of them, or those of the definitions on its Definition input (a definition's name as text works there too). It follows the model as instances are added, changed and deleted. Instances nested inside other blocks are not objects of the document; read them with Deconstruct.
- The **Parametric Block Instance** parameter can reference placed instances: right-click › **Set one Parametric Block Instance** or **Set Multiple Parametric Block Instances**, then pick them in Rhino. It also accepts a wire from Grasshopper's own Block Instance parameter or Query Model Objects.
- An instance that comes from the model is read where it is, with its own values. Wire it into Deconstruct to get its geometry by output, or Bake it to place a copy.
- A Parametric Block Definition can't depend on what is in the model, so `PBImport` refuses a definition that contains a Query component, a parameter that references instances, or a Definition that is given by name.

**In Rhino**

- An instance and the instances inside it are one object: one selection, one set of parameters (the parent's). If users should set something on a child, expose it as a parameter of the parent and wire it through.
- **Explode** frees the children: each becomes an independent Parametric Block Instance with its own Properties, where the parent put it. That is one-way; the parent no longer exists.
- Identical children share one cached geometry, across parents and with instances placed on their own.
- A child's messages show on the parent, with the child's name in front.

**Versions**

- **An update never changes your own blocks.** A Parametric Block Instance you put inside an ordinary Rhino block keeps the version it has; `PBUpdate` says how many it left there. `Explode` the block to make the instance an object of the document again; `PBUpdate` then reaches it.
- A document has one current version of each definition, and the instances that contain it follow it. `PBUpdate` with a new Door rebuilds every instance that contains a Door. Before it changes anything it test-solves the definitions that contain it and lists the ones that report a problem (a parameter the new Door no longer has, for instance).
- Importing a definition that carries another Door than the document's asks what to do: **Redefine** the document's Door (its instances, and the instances that contain it, are updated), or **Keep both** (the incoming one comes in as `Door (1)`, which the imported definition then uses; nothing already in the document changes). A script is never asked: it keeps both. A carried Door that is simply older than the document's gives way to the document's.

**Rules**

- A definition can't contain itself, directly or through another one.
- A definition carries one version of each child. Two Definition inputs or parameters may hold the same child, but not two different versions of it.
- Nest a definition when it is also placed on its own, or when people will want it back after Explode. Parts that only ever exist inside one definition are simpler as logic in that definition.

## The logic in between

Build it however you like (components, C# or Python scripts) within four rules:

1. **Everything comes in through `PB:IN`.** Don't read the Rhino document or files (Geometry Pipeline, Model Object, Read File…), bake, or write files.
2. **Same inputs, same outputs.** Fix random seeds: identical instances share one cached geometry.
3. **Nothing local.** Scripts are embedded with the definition, but files they reference on your disk (`#r` paths, local packages) are not. Other Grasshopper plug-ins are allowed; every computer that changes those instances needs them, and without them the instances keep their last geometry.
4. **Scratch is harmless.** Only errors on objects that feed `PB:OUT` fail a solve. Errors elsewhere are reported as warnings.

## Checking a definition

`PBImport` checks a definition before embedding it: it reads the three groups, test-solves with the default values and reports what it finds. Errors stop the import; warnings are printed after it and point at what may fail on another computer. Then insert an instance with values other than the defaults.

| Message | Fix |
|---|---|
| `missing group PB:META`, `META: missing 'id'` (or `name`, `version`, `units`) | Let an interactive `PBImport` add them, or write them in the panel. |
| `PB:IN: a Number Slider has no NickName`, `duplicate NickName 'X'` | Name it, or let an interactive `PBImport` suggest a name. |
| `PB:IN: input 'X' has wires into it` | Parameters are primary sources: move the logic after them. |
| `PB:IN: 'X' is a Plane parameter…` (or Vector, Box) | Use a Point or Curve param and compute the plane, direction or box inside. |
| `PB:IN: unsupported object 'X'` | Only the objects in the Parameters table can be parameters. |
| `PB:OUT: 'X' is not a parameter` | Wire the component into a param and put the param in the group. |
| `component 'X' (…) is not installed here` | Install the Grasshopper plug-in it comes from. |
| `test solve: X: …` | X feeds `PB:OUT` and fails with the default values: fix it in Grasshopper. |
| `test solve with default values produced no geometry` | Make the defaults produce something (internalise default geometry). |
| `a definition can't contain itself: A > B > A` | Remove the Insert Parametric Block Instance component that closes the circle. |
| `this definition carries two versions of 'X'` | Set the definition again everywhere it is used, from the same source, or set it once on a Parametric Block Definition parameter and wire that. |
| `the Definition of an Insert Parametric Block Instance component ('X') is not carried in the file` | The definition arrives by name or from the model. Set it on the Definition input, or wire a Parametric Block Definition parameter that holds it. |
| `… reads the Rhino model` / `… references instances in the Rhino model` | A definition can't depend on the model. Remove the Query component or the referenced parameter; give the definition a geometry parameter in `PB:IN` if it needs something from outside. |
| `X: the Block Definition 'Y' is empty or is not carried in the file (internalise it)` | Output X holds a Block Instance whose block lives in your Rhino model. Right-click the Block Definition parameter › Internalise data, or make the block in Grasshopper. |
| `it places a block that has no name`, `it places a block named '*PB:…'` | Name the Block Definition; names starting with `*PB:` are reserved. |
| `test solve: it places 'X', which is not packaged in it` | A script made a Parametric Block Instance of a definition the file doesn't carry: add a Parametric Block Definition parameter that holds it. |
| Warning: `an Insert Parametric Block Instance component ('X') has no Parametric Block Definition set` | Right-click its Definition input and set one, or delete the component. |
| Warning: `The instance's definition has no output "X"…` | A Deconstruct component still has an output the child lost in an update. Open your definition in Grasshopper: the component shows the outputs the child has now. Rewire. |
| Warning: `'…' may read the Rhino document or files` | Bring that data in through `PB:IN` instead. |
| Warning: `'X' loads a file from this computer (#r "C:\…")` | Paste that code into the script, or use a package Rhino installs (`#r "nuget: …"`, `# r: name`). |

## Versions

A new version is the same .gh, changed: keep the `id`, raise the `version`. To bring it into a file, use **Edit in Grasshopper** in the Parametric Blocks panel, save, then **Update instances**; or run `PBUpdate` with the new .gh. Every instance moves to the new version, and an instance whose new solve fails keeps the previous one.

A definition that contains others follows them: updating a Door also rebuilds every instance whose definition contains a Door (see Blocks inside blocks).

Instances carry their values over by NickName:

| Change | Existing instances |
|---|---|
| Add a parameter | Get its default |
| Remove a parameter | Lose its value (warning) |
| Rename a parameter | Lose its value: the new name is a new parameter, with its default |
| Change a parameter's kind (a slider becomes a Value List) | Get the new default (warning) |
| Relabel a Value List item | Keep their choice |
| Change or remove a Value List expression | Get the default (warning) |
| Change a slider's range or decimals | Have their values clamped or rounded to fit (warning) |
| Change `units` | Have their stored numbers and geometry read in the new units, unconverted: wrong sizes. Don't. |
| Change `id` | Stay on the old definition: this is a different one |
