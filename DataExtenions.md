# Scene

## Activate

Activate the Scene: Used for switching between drawing when External References are used

**Parameters:**
|Parameter|Type|Description|
|---|---|---|
|update|ISD.CAD.Contexts.Settings.UpdatePartReferences|How to handle the updating of external referenced parts|

**Returns** `self`

**Example**

```cs
// Get a Scene
Scene scene = Context.ActiveScene;
// Activate the Scene and automatically update all Newer references
scene.Activate(UpdatePartReferences.Newer);
```

## ImportDxfDwg

Import a DXF/DWG

> DXF/DWG import settings are handled by acadhcad.dat files

**Parameters:**
|Parameter|Type|default|Description|
|---|---|---|---|
|file|string||The file which needs to be imported in the scene|
|AutoMoveToZeroPoint*|bool|false|Automatically move the imported figure from BottomLeft to 0,0|
|file*|bool|false|Make the figure scale independent|
|configurationFile*|string|null|Import configuration file, default is 'C:\HiCAD\sys\acadhcad.dat'|

**Returns** `ISD.CAD.Data.Figure`

**Example**

```cs
// Get the active Scene
Scene scene = Context.ActiveScene;
// Import a dxf File
Figure f = scene.ImportDxfDwg(@"c:\temp\example.dxf");
```

**Parameters:**
|Parameter|Type|default|Description|
|---|---|---|---|
|file|FileInfo||The file which needs to be imported in the scene|
|AutoMoveToZeroPoint*|bool|false|Automatically move the imported figure from BottomLeft to 0,0|
|file*|bool|false|Make the figure scale independent|
|configurationFile*|string|null|Import configuration file, default is 'C:\HiCAD\sys\acadhcad.dat'|

**Returns** `ISD.CAD.Data.Figure`

**Example**

```cs
// Get the active Scene
Scene scene = Context.ActiveScene;
// Import a dxf File
Figure f = scene.ImportDxfDwg(new FileInfo(@"c:\temp\example.dxf"));
```

## ImportStep

Import a STP

> STP import settings are handled by the CFGDB

**Parameters:**
|Parameter|Type|Description|
|---|---|---|
|file|string|The file which needs to be imported in the scene|

**Returns** `ISD.CAD.Data.Node`

**Example**

```cs
// Get the active Scene
Scene scene = Context.ActiveScene;
// Import a stp File
Node f = scene.ImportStp(@"c:\temp\example.stp");
```

**Parameters:**
|Parameter|Type|Description|
|---|---|---|
|file|FileInfo|The file which needs to be imported in the scene|

**Returns** `ISD.CAD.Data.Node`

**Example**

```cs
// Get the active Scene
Scene scene = Context.ActiveScene;
// Import a stp File
Node f = scene.ImportStp(new FileInfo(@"c:\temp\example.stp"));
```

## Save

Save the current drawing

**Parameters:**
|Parameter|Type|Description|
|---|---|---|
|save|ISD.CAD.Contexts.Settings.SavePartReferences|How to handle the saving of external referenced parts|

**Returns** `self`