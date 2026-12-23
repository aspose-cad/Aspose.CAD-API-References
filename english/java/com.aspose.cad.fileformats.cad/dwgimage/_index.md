---
title: "DwgImage Class"
linktitle: "DwgImage"
articleTitle: "DwgImage"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.DwgImage class. Dwg image class"
type: docs
weight: 200
url: "/java/com.aspose.cad.fileformats.cad/dwgimage/"
keywords: "DwgImage, com.aspose.cad.fileformats.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DwgImage class

Dwg image class

```java
public class DwgImage extends CadImage
```

## Constructors

| Name | Description |
| --- | --- |
| [DwgImage](#constructor)() | Initializes a new instance of the DwgImage class. |
| [DwgImage](#constructor_1)(CadAcadVersion) | Initializes a new instance of the `DwgImage` class. |

## Methods

| Name | Description |
| --- | --- |
| [addBlock](#addblock)(String) |  |
| [addBlock](#addblock_1)(String, String) | Adds a new block to the drawing. |
| [addCustomProperty](../../com.aspose.cad.fileformats.cad/cadimage/#addcustomproperty)(String, String) | Adds a custom property to the drawing |
| [addEntity](#addentity)(CadEntityBase) | Add entity to drawing |
| [addEntityToBlock](#addentitytoblock)(String, CadEntityBase) | Adds an entity to the specified block. |
| [addLayer](#addlayer)(String) | Add layer to drawing |
| [addOle2Frame](#addole2frame)(byte[]) |  |
| [addOle2Frame](#addole2frame_1)(byte[], Cad3DPoint) |  |
| [addOle2Frame](#addole2frame_2)(byte[], Cad3DPoint, Double) |  |
| [addOle2Frame](#addole2frame_3)(byte[], Cad3DPoint, Double, Double) |  |
| [addOle2Frame](#addole2frame_4)(byte[], Cad3DPoint, Double, Double, boolean) | Adds an OLE2FRAME entity to the drawing using BMP image data. |
| [addRasterImage](#addrasterimage)(String) |  |
| [addRasterImage](#addrasterimage_1)(String, Cad3DPoint) |  |
| [addRasterImage](#addrasterimage_2)(String, Cad3DPoint, double) |  |
| [addRasterImage](#addrasterimage_3)(String, Cad3DPoint, double, short) |  |
| [addRasterImage](#addrasterimage_4)(String, Cad3DPoint, double, short, short) |  |
| [addRasterImage](#addrasterimage_5)(String, Cad3DPoint, double, short, short, short) |  |
| [addRasterImage](#addrasterimage_6)(String, Cad3DPoint, double, short, short, short, short) | Adds a raster IMAGE entity to the drawing. |
| [cacheData](../../com.aspose.cad.fileformats.cad/cadimage/#cachedata)() | Caches the data and ensures no additional data loading will be performed from the underlying `DataStreamSupporter` data stream. |
| static [canLoad](../../com.aspose.cad/image/#canload)(String) | Determines whether image can be loaded from the specified file path. |
| static [canLoad](../../com.aspose.cad/image/#canload)(String, LoadOptions) | Determines whether an image can be loaded from the specified file path and optionally using the specified open options |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream) | Determines whether image can be loaded from the specified stream. |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream, LoadOptions) | Determines whether image can be loaded from the specified stream and optionally using the specified `loadOptions`. |
| [canSave](../../com.aspose.cad/image/#cansave)(ImageOptionsBase) | Determines whether this drawing can be exported with the supplied save options. |
| [changeCustomProperty](../../com.aspose.cad.fileformats.cad/cadimage/#changecustomproperty)(String, String) | Updates a custom property and related CAD field objects with a new value. |
| [close](../../com.aspose.cad/disposableobject/#close)() | Implements the Closable interface and can be used in the try-with-resources statement since JDK 1.7. This method simply call dispose method. |
| [dispose](../../com.aspose.cad/disposableobject/#dispose)() | Disposes the current instance. |
| [equals](#equals)(Object) |  |
| [explodeInsert](../../com.aspose.cad.fileformats.cad/cadimage/#explodeinsert)(String, boolean) | Explodes an insert and places the resulting entities in its container. |
| [fillBounds](../../com.aspose.cad.fileformats.cad/cadimage/#fillbounds)() | Fills Bounds property (contain minimum and maximum point of entity) for all entities. |
| [getActivePage](../../com.aspose.cad.fileformats.cad/cadimage/#getactivepage)() | Returns the active page. |
| [getAnnotationService](../../com.aspose.cad/image/#getannotationservice)() | Returns the annotation service. |
| [getAppIdTables](../../com.aspose.cad.fileformats.cad/cadimage/#getappidtables)() | Returns the application identifier tables. |
| [getApplicationVersion](../../com.aspose.cad.fileformats.cad/cadimage/#getapplicationversion)() | Returns the application version. |
| [getBlockEntities](../../com.aspose.cad.fileformats.cad/cadimage/#getblockentities)() | Returns the block entities. |
| [getBlocksTables](../../com.aspose.cad.fileformats.cad/cadimage/#getblockstables)() | Returns the blocks tables. |
| [getBounds](../../com.aspose.cad.fileformats.cad/cadimage/#getbounds)(CadEntityBase) | Fills Bounds property (contain minimum and maximum point of entity) for all entities. |
| [getBounds](../../com.aspose.cad/image/#getbounds)() | Returns the bounds of this drawing. The returned rectangle starts at the origin and uses the current [`image size`](../../com.aspose.cad/image/#getsize); calling this method also verifies that the image has not been disposed. |
| [getCadAcds](../../com.aspose.cad.fileformats.cad/cadimage/#getcadacds)() | Returns the CadAcds list. |
| [getClass](#getclass)() |  |
| [getClassEntities](../../com.aspose.cad.fileformats.cad/cadimage/#getclassentities)() | Returns the class entities. |
| [getContainer](../../com.aspose.cad/image/#getcontainer)() | Returns the parent image that contains this image. A `null` value identifies a top-level drawing. Follow the container chain when an operation must be applied to the owning drawing: |
| [getCustomProperties](../../com.aspose.cad.fileformats.cad/cadimage/#getcustomproperties)() | Returns the custom properties. |
| [getDataStreamContainer](../../com.aspose.cad/datastreamsupporter/#getdatastreamcontainer)() | Returns the object's data stream. |
| [getDefaultFont](../../com.aspose.cad.fileformats.cad/cadimage/#getdefaultfont)() | Returns the default font. |
| [getDefaultLineWeight](../../com.aspose.cad.fileformats.cad/cadimage/#getdefaultlineweight)() | Returns the default line weight. |
| [getDepth](../../com.aspose.cad.fileformats.cad/cadimage/#getdepth)() | Returns the image depth. |
| [getDimensionStyles](../../com.aspose.cad.fileformats.cad/cadimage/#getdimensionstyles)() | Returns the dimension styles. |
| [getDisposed](../../com.aspose.cad/disposableobject/#getdisposed)() | Returns a value indicating whether this instance is disposed. |
| [getEntities](../../com.aspose.cad.fileformats.cad/cadimage/#getentities)() | Returns the entities. |
| [getFileEncoding](../../com.aspose.cad.fileformats.cad/cadimage/#getfileencoding)() | Returns file's encoding. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(String) | Returns the file format. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(InputStream) | Returns the file format. |
| [getHeader](../../com.aspose.cad.fileformats.cad/cadimage/#getheader)() | Returns the header. |
| [getHeight](../../com.aspose.cad.fileformats.cad/cadimage/#getheight)() | Returns the image height. |
| [getLayers](../../com.aspose.cad.fileformats.cad/cadimage/#getlayers)() | Returns the layers. |
| [getLayouts](../../com.aspose.cad.fileformats.cad/cadimage/#getlayouts)() | Returns the layouts map. |
| [getLineTypes](../../com.aspose.cad.fileformats.cad/cadimage/#getlinetypes)() | Returns the dimension styles. |
| [getMaintenanceVersion](../../com.aspose.cad.fileformats.cad/cadimage/#getmaintenanceversion)() | Returns the maintenance version. |
| [getMaxPoint](../../com.aspose.cad.fileformats.cad/cadimage/#getmaxpoint)() | Returns the max point. |
| [getMinPoint](../../com.aspose.cad.fileformats.cad/cadimage/#getminpoint)() | Returns the min point. |
| [getObjects](../../com.aspose.cad.fileformats.cad/cadimage/#getobjects)() | Returns the objects. |
| [getPalette](../../com.aspose.cad/image/#getpalette)() | Returns the color palette associated with this image. |
| [getSize](../../com.aspose.cad/image/#getsize)() | Returns the current drawing dimensions as a new `Size` value. |
| [getSpecifiedEncoding](../../com.aspose.cad.fileformats.cad/cadimage/#getspecifiedencoding)() | Returns the specified encoding. |
| [getSpecifiedMifEncoding](../../com.aspose.cad.fileformats.cad/cadimage/#getspecifiedmifencoding)() | Returns the specified MIF character encoding. |
| [getStrings](../../com.aspose.cad.fileformats.cad/cadimage/#getstrings)() | Returns all string values from image. |
| [getStyles](../../com.aspose.cad.fileformats.cad/cadimage/#getstyles)() | Returns the styles. |
| [getThumbnailImage](../../com.aspose.cad.fileformats.cad/cadimage/#getthumbnailimage)() | Returns the thumbnail image. |
| [getUCSs](../../com.aspose.cad.fileformats.cad/cadimage/#getucss)() | Returns the uc ss. |
| [getUnitType](../../com.aspose.cad/image/#getunittype)() | Returns current unit type. |
| [getUnitlessDefaultUnitType](../../com.aspose.cad/image/#getunitlessdefaultunittype)() | Assumed unit type when UnitType is set to Unitless |
| [getViewPorts](../../com.aspose.cad.fileformats.cad/cadimage/#getviewports)() | Returns the view ports. |
| [getViews](../../com.aspose.cad.fileformats.cad/cadimage/#getviews)() | Returns the views. |
| [getWatermarkGuardService](../../com.aspose.cad/image/#getwatermarkguardservice)() | Returns the watermark service associated with this drawing. |
| [getWidth](../../com.aspose.cad.fileformats.cad/cadimage/#getwidth)() | Returns the image width. |
| [hashCode](#hashcode)() |  |
| [insertBlock](#insertblock)(String, Cad3DPoint...) | Inserts a block into the drawing at the specified points. |
| [isCached](../../com.aspose.cad.fileformats.cad/cadimage/#iscached)() | Returns a value indicating whether object's data is cached currently and no data reading is required. |
| static [load](../../com.aspose.cad/image/#load)(String, LoadOptions) | Loads a drawing from a file using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(String) | Loads a drawing from a file using default `LoadOptions`. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, LoadOptions) | Loads a drawing from an input stream using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, String, LoadOptions) | Loads a drawing from a stream and uses `fileName` as the format hint. This overload is useful when the stream itself has no file-system name. |
| static [load](../../com.aspose.cad/image/#load)(InputStream) | Loads a drawing from an input stream using default `LoadOptions`. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeCustomProperty](../../com.aspose.cad.fileformats.cad/cadimage/#removecustomproperty)(String) | Removes a custom property from the drawing. |
| [save](../../com.aspose.cad/image/#save)() | Saves the image data to the underlying stream. |
| [save](../../com.aspose.cad/image/#save)(String, ImageOptionsBase) | Exports this drawing to a file using the specified format options. The concrete [`ImageOptionsBase`](../../com.aspose.cad.imageoptions/imageoptionsbase/) implementation selects the target format. |
| [save](../../com.aspose.cad/image/#save)(OutputStream, ImageOptionsBase) | Exports this drawing to an output stream using the specified format options. The method writes synchronously and does not close the caller-owned stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(OutputStream) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(RandomAccessFile) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String) | Saves the object's data to the specified file location. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String, boolean) | Saves the object's data to the specified file location. |
| [setAppIdTables](../../com.aspose.cad.fileformats.cad/cadimage/#setappidtables)(CadAppIdDictionary) | Sets the application identifier tables. |
| [setApplicationVersion](../../com.aspose.cad.fileformats.cad/cadimage/#setapplicationversion)(int) | Sets the application version. |
| [setBlockEntities](../../com.aspose.cad.fileformats.cad/cadimage/#setblockentities)(CadBlockDictionary) | Sets the block entities. |
| [setBlocksTables](../../com.aspose.cad.fileformats.cad/cadimage/#setblockstables)(CadBlockRecordList) | Sets the blocks tables. |
| [setCadAcds](../../com.aspose.cad.fileformats.cad/cadimage/#setcadacds)(CadAcdsList) | Sets the CadAcds list |
| [setClassEntities](../../com.aspose.cad.fileformats.cad/cadimage/#setclassentities)(CadClassList) | Sets the class entities. |
| [setDefaultFont](../../com.aspose.cad.fileformats.cad/cadimage/#setdefaultfont)(String) | Sets the default font. |
| [setDefaultLineWeight](../../com.aspose.cad.fileformats.cad/cadimage/#setdefaultlineweight)(float) | Sets the default line weight. |
| [setDimensionStyles](../../com.aspose.cad.fileformats.cad/cadimage/#setdimensionstyles)(CadDimensionDictionary) | Sets the dimension styles. |
| [setEntities](../../com.aspose.cad.fileformats.cad/cadimage/#setentities)(List&lt;CadEntityBase&gt;) | Sets the entities. |
| [setFileEncoding](../../com.aspose.cad.fileformats.cad/cadimage/#setfileencoding)(CodePages) | Sets file's encoding |
| [setHeader](../../com.aspose.cad.fileformats.cad/cadimage/#setheader)(CadHeader) | Sets the header. |
| [setLayers](../../com.aspose.cad.fileformats.cad/cadimage/#setlayers)(CadLayersList) | Sets the layers. |
| [setLineTypes](../../com.aspose.cad.fileformats.cad/cadimage/#setlinetypes)(CadLineTypesDictionary) | Sets the dimension styles. |
| [setMaintenanceVersion](../../com.aspose.cad.fileformats.cad/cadimage/#setmaintenanceversion)(int) | Sets the maintenance version. |
| [setObjects](../../com.aspose.cad.fileformats.cad/cadimage/#setobjects)(CadBaseObject[]) | Sets the objects. |
| [setPalette](../../com.aspose.cad/image/#setpalette)(IColorPalette) | Replaces the color palette associated with this image. Palette change notifications are raised before and after the value is replaced; assigning the current instance has no effect. |
| [setSpecifiedEncoding](../../com.aspose.cad.fileformats.cad/cadimage/#setspecifiedencoding)(CodePages) | Sets the specified encoding. |
| [setSpecifiedMifEncoding](../../com.aspose.cad.fileformats.cad/cadimage/#setspecifiedmifencoding)(int) | Sets the specified MIF character encoding |
| [setStyles](../../com.aspose.cad.fileformats.cad/cadimage/#setstyles)(CadStylesList) | Sets the styles. |
| [setThumbnailImage](../../com.aspose.cad.fileformats.cad/cadimage/#setthumbnailimage)(CadThumbnailImage) | Sets the thumbnail image. |
| [setUCSs](../../com.aspose.cad.fileformats.cad/cadimage/#setucss)(CadUcsList) | Sets the uc ss. |
| [setViewPorts](../../com.aspose.cad.fileformats.cad/cadimage/#setviewports)(CadVportList) | Sets the view ports. |
| [setViews](../../com.aspose.cad.fileformats.cad/cadimage/#setviews)(CadViewList) | Sets the views. |
| [toString](#tostring)() |  |
| [tryRemoveEntity](../../com.aspose.cad.fileformats.cad/cadimage/#tryremoveentity)(CadEntityBase) | Removes entity from blocks for DWG format. |
| [tryRemoveEntity](../../com.aspose.cad/ihasentities/)(T) | Removes entity from drawing if present |
| [updateSize](../../com.aspose.cad.fileformats.cad/cadimage/#updatesize)() |  |
| [updateSize](../../com.aspose.cad.fileformats.cad/cadimage/#updatesize)(boolean) | Updates size of an image after changes, that may affect initial size, e.g. removing of entities. MinPoint, MaxPoint, Width and Height properties of image are updated. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DwgImage() {#constructor}

Initializes a new instance of the DwgImage class.

### DwgImage(CadAcadVersion) {#constructor_1}

Initializes a new instance of the [`DwgImage`](../dwgimage/) class.

| Parameter | Type | Description |
| --- | --- | --- |
| cadVersion | CadAcadVersion |  |

### addBlock(String) {#addblock}

```java
public final void addBlock(String blockName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| blockName | String |  |

### addBlock(String, String) {#addblock_1}

Adds a new block to the drawing.

```java
public final void addBlock(String blockName, String layerName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| blockName | String | The name of the block. |
| layerName | String | The layer name. |

| Exception | Condition |
| --- | --- |
| ArgumentException | Thrown if the block name is invalid or already exists. |

### addEntity(CadEntityBase) {#addentity}

Add entity to drawing

```java
public final void addEntity(CadEntityBase entity)
```

| Parameter | Type | Description |
| --- | --- | --- |
| entity | CadEntityBase |  |

### addEntityToBlock(String, CadEntityBase) {#addentitytoblock}

Adds an entity to the specified block.

```java
public final void addEntityToBlock(String blockName, CadEntityBase entity)
```

| Parameter | Type | Description |
| --- | --- | --- |
| blockName | String | The name of the block. |
| entity | CadEntityBase | The entity to add. |

| Exception | Condition |
| --- | --- |
| ArgumentNullException | Thrown if `entity` is null. |
| ArgumentException | Thrown if the block does not exist, is a system block, or the entity is already associated with another block. |

### addLayer(String) {#addlayer}

Add layer to drawing

```java
public final CadLayerTable addLayer(String layerName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| layerName | String | The layer name |

**Returns:** the newly added layer table entry

### addOle2Frame(byte[]) {#addole2frame}

```java
public final void addOle2Frame(byte[] imageData)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageData | byte[] |  |

### addOle2Frame(byte[], Cad3DPoint) {#addole2frame_1}

```java
public final void addOle2Frame(byte[] imageData, Cad3DPoint insertPoint)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageData | byte[] |  |
| insertPoint | Cad3DPoint |  |

### addOle2Frame(byte[], Cad3DPoint, Double) {#addole2frame_2}

```java
public final void addOle2Frame(byte[] imageData, Cad3DPoint insertPoint, Double width)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageData | byte[] |  |
| insertPoint | Cad3DPoint |  |
| width | Double |  |

### addOle2Frame(byte[], Cad3DPoint, Double, Double) {#addole2frame_3}

```java
public final void addOle2Frame(byte[] imageData, Cad3DPoint insertPoint, Double width, Double height)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageData | byte[] |  |
| insertPoint | Cad3DPoint |  |
| width | Double |  |
| height | Double |  |

### addOle2Frame(byte[], Cad3DPoint, Double, Double, boolean) {#addole2frame_4}

Adds an OLE2FRAME entity to the drawing using BMP image data.

```java
public final void addOle2Frame(byte[] imageData, Cad3DPoint insertPoint, Double width, Double height, boolean lockAspectRatio)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageData | byte[] | Byte array containing 24-bit BMP image data. |
| insertPoint | Cad3DPoint | Insertion point of the OLE2FRAME entity. |
| width | Double | Width of the OLE2FRAME. |
| height | Double | Height of the OLE2FRAME. |
| lockAspectRatio | boolean | If true, maintains the image aspect ratio by adjusting height based on width or vice versa. |

### addRasterImage(String) {#addrasterimage}

```java
public final void addRasterImage(String imagePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imagePath | String |  |

### addRasterImage(String, Cad3DPoint) {#addrasterimage_1}

```java
public final void addRasterImage(String imagePath, Cad3DPoint insertPoint)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imagePath | String |  |
| insertPoint | Cad3DPoint |  |

### addRasterImage(String, Cad3DPoint, double) {#addrasterimage_2}

```java
public final void addRasterImage(String imagePath, Cad3DPoint insertPoint, double scale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imagePath | String |  |
| insertPoint | Cad3DPoint |  |
| scale | double |  |

### addRasterImage(String, Cad3DPoint, double, short) {#addrasterimage_3}

```java
public final void addRasterImage(String imagePath, Cad3DPoint insertPoint, double scale, short rotation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imagePath | String |  |
| insertPoint | Cad3DPoint |  |
| scale | double |  |
| rotation | short |  |

### addRasterImage(String, Cad3DPoint, double, short, short) {#addrasterimage_4}

```java
public final void addRasterImage(String imagePath, Cad3DPoint insertPoint, double scale, short rotation, short brigtness)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imagePath | String |  |
| insertPoint | Cad3DPoint |  |
| scale | double |  |
| rotation | short |  |
| brigtness | short |  |

### addRasterImage(String, Cad3DPoint, double, short, short, short) {#addrasterimage_5}

```java
public final void addRasterImage(String imagePath, Cad3DPoint insertPoint, double scale, short rotation, short brigtness, short contrast)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imagePath | String |  |
| insertPoint | Cad3DPoint |  |
| scale | double |  |
| rotation | short |  |
| brigtness | short |  |
| contrast | short |  |

### addRasterImage(String, Cad3DPoint, double, short, short, short, short) {#addrasterimage_6}

Adds a raster IMAGE entity to the drawing.

```java
public final void addRasterImage(String imagePath, Cad3DPoint insertPoint, double scale, short rotation, short brightness, short contrast, short fade)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imagePath | String | Path to the raster image file. |
| insertPoint | Cad3DPoint | Insertion point of the image. |
| scale | double | Uniform image scale factor. |
| rotation | short | Image rotation angle in degrees (counter-clockwise). |
| brightness | short | Image brightness value in range [0..100]. |
| contrast | short | Image contrast value in range [0..100]. |
| fade | short | Image fade value in range [0..100]. |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### insertBlock(String, Cad3DPoint...) {#insertblock}

Inserts a block into the drawing at the specified points.

```java
public final void insertBlock(String blockName, Cad3DPoint... insertPoints)
```

| Parameter | Type | Description |
| --- | --- | --- |
| blockName | String | The name of the block to insert. |
| insertPoints | Cad3DPoint... | The insertion points for the block. |

| Exception | Condition |
| --- | --- |
| ArgumentException | Thrown if the block does not exist, is a system block |

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### wait() {#wait}

```java
public final void wait()
```

### wait(long) {#wait_1}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_2}

```java
public final void wait(long arg0, int arg1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

### See Also

* class [CadImage](../cadimage/)
* namespace [com.aspose.cad.fileformats.cad](../../com.aspose.cad.fileformats.cad/)
* assembly [Aspose.CAD](../../)

