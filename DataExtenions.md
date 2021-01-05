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

# UnconstrainedContext

## CloseAllDrawings

Close all open drawings

**Parameters:**
|Parameter|Type|Description|
|---|---|---|
|save|bool|Save the drawings before closing it|
|savePartReference|ISD.CAD.Contexts.Settings.SavePartReferences|How to handle the saving of external referenced parts|

**Returns** `void`

**Example**

```cs
Context.CloseAllDrawings(true, SavePartReferences.Modified);
```

## CreateCoordinateSystemOrthonogal

Creata a CoordinateSystem Orthonogal from 3 given points

**Parameters:**
|Parameter|Type|Description|
|---|---|---|
|pointO|ISD.Math.Point3D|Origion Point|
|pointX|ISD.Math.Point3D|Point on the X-axis|
|pointY|ISD.Math.Point3D|Point on the Y-axis|

**Returns** `ISD.CAD.Data.CoordinateSystem`

**Example**

```cs
//      Y
//      ^
//  O - - - > X
CoordinateSystem cs = Context.CreateCoordinateSystemOrthonogal(
	new Point3D(0,0,0),
	new Point3D(8,0,0),
	new Point3D(4,2,0)
);
```

## GetActiveSheetMetalNode

Get the active SheetMetal node if present

**Returns** `ISD.CAD.Data.Node`

**Example**

```cs
Node n = Context.GetActiveSheetMetalNode();
```

## GetCatalogDirectory

Get the active Cataloge directory

**Returns** `string`

**Example**

```cs
string catDir = Context.GetCatalogDirectory();
```

## GetCfgdbDirectory

Get the active CfgDB directory

**Returns** `string`

**Example**

```cs
string cfgDBDir = Context.GetCfgdbDirectory();
```

## OpenNewSlot

Open a new slot with an existing drawing

**Parameters:**
|Parameter|Type|Description|
|---|---|---|
|sceneName|string|FileName to open/create|
|readOnly|bool|When opening existing document, open in readonly mode|
|update|ISD.CAD.Contexts.Settings.UpdatePartReferences|How to handle the updating of external referenced parts|

**Returns** `ISD.CAD.Data.Scene`

**Example**

```cs
Scene s = Context.OpenNewSlot(@"C:\temp\test.sza", false, UpdatePartReferences.Newer);
```



