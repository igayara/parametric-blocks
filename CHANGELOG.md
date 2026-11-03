# Release notes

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
