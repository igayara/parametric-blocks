# Release notes

## 0.2.1

- **Ordinary blocks from a definition.** A definition can place instances of ordinary Rhino blocks: the people of a crowd, the trees of a row, the cars of a parking lot. Wire Grasshopper's Block Instances to a geometry output and carry their Block Definitions in the .gh. The first use creates each block in the document under its own name, and the Parametric Block Instance then holds ordinary block instances, listed in the Block Manager, instead of a copy of the geometry. See [Ordinary blocks](docs/definition-authoring.md#ordinary-blocks).
- **The document's block wins.** When the document already has a block with that name, it is used as it is: instances you placed by hand and the ones a definition places share one block, and a BlockEdit shows in all of them.
- `Explode` on such a Parametric Block Instance leaves ordinary block instances. Blocks that no instance uses any more stay in the document, like any block, until `Purge`.
- **With 0.2.0 and earlier:** a file that holds such instances opens there with its geometry and loses nothing when saved. Those releases skip Block Instances: an instance made only of them can't be recomputed there (it keeps what it had and is marked out of date), one that mixes them with geometry is recomputed without them, and a definition whose outputs are only Block Instances is refused at import. Update to 0.2.1 to change them.

## 0.2.0

- **Blocks inside blocks.** A definition can place instances of other definitions with the new **Insert Parametric Block Instance** component in Grasshopper (Rhino tab › Parametric Blocks): a Room that places Beds, an Apartment made of Walls and Doors. You set the definition on the component's Definition input, which holds the definition itself, so importing a definition brings the ones it contains. Explode an instance to get its children as independent Parametric Block Instances. See [Blocks inside blocks](docs/definition-authoring.md#blocks-inside-blocks).
- **Read what a child computes.** The new **Deconstruct Parametric Block Instance** component gives a definition what an instance it places is made of, one output per output of the child's definition: a Wall can open where its Door's frame turns out to be. It reads one level, with an option to deconstruct nested instances recursively. When the child is updated, the instances built on it are rebuilt.
- **Updates reach the instances that contain a definition.** `PBUpdate` rebuilds them too, after listing the definitions that report a problem with the new version.
- `PBUpdate` says how many instances it left inside ordinary blocks. An update never changes a block you made yourself.
- **A definition that clashes with the document's asks what to do:** redefine the document's, or keep both (the incoming one comes in as `Door (1)`). `PBImport` asks the same for a file that is another version of a definition the document has. Scripts are never asked.
- **The child's own controls, one click away.** On the Insert component, right-click an input › **Extract parameter** (or the component › **Extract all parameters**) puts a copy of the control the definition has in `PB:IN` on your canvas, wired in: the slider with its range, the Value List with its items, the toggle.
- **Bake from Grasshopper.** Bake on the Insert Parametric Block Instance component puts real Parametric Block Instances in the Rhino document.
- **Read the model in Grasshopper.** The new **Query Parametric Block Instances** component gives the instances placed in the Rhino document, all or by definition, and follows the model as it changes. The **Parametric Block Instance** parameter can reference placed instances (right-click › Set one, Set Multiple) and accepts Grasshopper's own Block Instance and Model Object items. The new **Parametric Block Definition** parameter holds definitions, picked from the document's list or a .gh file.
- **A scripting API** for C# and Python: import and update definitions, insert instances, read and change their parameters. See [Scripting](docs/scripting.md).
- `PBInfo`, `PBSelectSimilar` and the Parametric Blocks panel say which instances are nested inside others, what a definition contains and what it is part of.
- **Instances are called Parametric Block Instances** everywhere, so that "Parametric Block" never leaves you guessing between a definition and a placed block: the Properties page, the Insert and Edit windows, prompts and messages ("3 instance(s) updated"), and the panel's **Update instances**, **Select instances** and **Regenerate instances**.
- **Parameters look like Grasshopper's Remote Control Panel.** A Number Slider is a slider in the Properties panel, with a number box beside it for exact values. Drag it and the selected instances update live; letting go applies the value as one Undo. A Boolean Toggle is a switch.
- Even and odd sliders only take even or odd values in Rhino, as in Grasshopper.
- **With 0.1.2 and earlier:** a file that holds nested instances opens there with its geometry. Those releases can't recompute an instance that contains others (Grasshopper says components are missing, and the instance keeps what it had), so update to 0.2.0 to edit them. A file saved there loses nothing.
- A Button in `PB:IN` is refused at import with a hint to use a Boolean Toggle: an instance can't hold a value that only lasts while the button is pressed.

## 0.1.2

- **Importing is easier.** When a Grasshopper file is missing its `PB:META` (or part of it), or a parameter or output has no name, `PBImport` opens a dialog that fills the gaps: name and units, suggested names for unnamed sliders and outputs, and optional descriptions. It saves them into the .gh.
- **Parts on named layers follow their layer** (`layers: as named`): colour, linetype, print colour and width and material are By Layer, so a layer standard styles every block. Parts on the home layer still follow the block. Blocks computed before keep their look until `PBRegenerate`; opening the file tells you how many.
- **A toolbar.** A Parametric Blocks toolbar floats in when the plug-in is installed (on the first or second start of Rhino): Insert, Manager, Import (right-click: Export), Edit, Select similar, Update, Extract, Regenerate (right-click: Purge), Detach and Options (right-click: Info). Dock it like any Rhino toolbar.
- **Every Rhino 8.** The Package Manager offers Parametric Blocks to all Rhino 8 versions, not only 8.35 and later. Checked on Rhino 8.36, which runs on .NET 10.
- **Warnings for definitions that won't work on other computers.** `PBImport` now warns about script components that load files from your computer (`#r "C:\…"`, `# env:`, `sys.path`) and about components that read the Rhino document or files.
- A block whose definition is missing keeps the definition's name and version in its attribute user text (`PB.Definition`, `PB.Version`).
- Grasshopper's default descriptions ("Numeric slider for single values") no longer appear as tooltips.
- When Grasshopper can't read a file at all, `PBImport` says so, instead of asking for `PB:META`.
- Messages refer to the Parametric Blocks panel by its name.
- The [authoring guide](docs/definition-authoring.md) says how Line, Arc, Circle and Rectangle parameters behave in edit mode (a Rectangle parameter turns any curve into a rectangle), and how `PBImport` checks a definition.

## 0.1.1

- **Undo works for changes made in the Properties panel.** Each change is one Undo step. Before, Undo skipped them, and undoing earlier steps (a copy, a delete) could leave blocks in the wrong state.
- The Package Manager now finds the plug-in when you search for "parametric blocks".

## 0.1.0

Initial release:

- **Parametric Block Definitions.** Any Grasshopper definition with its parameters in a `PB:IN` group and its geometry in `PB:OUT` can be embedded in the Rhino file ([authoring guide](docs/definition-authoring.md)). `PBImport` checks it and offers to fill in the metadata it needs.
- **Blocks that behave like blocks.** `PBInsert` places them, the Properties panel changes their parameters (with multi-selection support), and `PBManager` lists the definitions like Block Manager. Move, copy, array, mirror and export work as they do for any block.
- **Geometry parameters** (a curve, points) are edited in place: double-click the block, use any Rhino tool, then **Done**. `PBExtract` copies them back into the model.
- **Files stay safe without the plug-in.** Rhino without Parametric Blocks shows ordinary blocks with the right geometry, and nothing is lost when it saves the file.
- `PBUpdate` brings a new version of a definition into a file and migrates its blocks. Also `PBSelectSimilar`, `PBDetach`, `PBRegenerate`, `PBPurge`, `PBInfo` and `PBOptions`.

Known limitations:
- Windows and Rhino 8 (8.35 or later) only, with Grasshopper 1 definitions.
- Text, dimensions, leaders and hatches can't be outputs yet. They are skipped with a warning.
- Every part of a block takes its attributes from the block (By Parent). Per-part colours and materials will come later.
- A parametric block nested inside an ordinary block isn't updated by `PBUpdate` or `PBRegenerate`.
- Plane, Vector and Box parameters aren't supported: import rejects them.
- A definition that uses other Grasshopper plug-ins needs them on every computer that changes its blocks. Without them the blocks keep their last geometry.
