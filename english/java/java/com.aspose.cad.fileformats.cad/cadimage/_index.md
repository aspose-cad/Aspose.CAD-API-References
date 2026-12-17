---
title: "CadImage Class"
linktitle: "CadImage"
articleTitle: "CadImage"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.CadImage class. Cad image class"
type: docs
weight: 120
url: "/java/com.aspose.cad.fileformats.cad/cadimage/"
keywords: "CadImage, com.aspose.cad.fileformats.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadImage class

Cad image class

```java
public class CadImage extends Image implements IHasEntities<CadEntityBase>, IHasLayouts<CadLayout,CadEntityBase>
```

## Constructors

| Name | Description |
| --- | --- |
| [CadImage](#constructor)() | Initializes a new instance of the `CadImage` class. |

## Methods

| Name | Description |
| --- | --- |
| [addCustomProperty](#addcustomproperty)(String, String) | Adds a custom property to the drawing |
| [cacheData](#cachedata)() | Caches the data and ensures no additional data loading will be performed from the underlying `DataStreamSupporter` data stream. |
| static [canLoad](../../com.aspose.cad/image/#canload)(String) | Determines whether image can be loaded from the specified file path. |
| static [canLoad](../../com.aspose.cad/image/#canload)(String, LoadOptions) | Determines whether an image can be loaded from the specified file path and optionally using the specified open options |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream) | Determines whether image can be loaded from the specified stream. |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream, LoadOptions) | Determines whether image can be loaded from the specified stream and optionally using the specified `loadOptions`. |
| [canSave](../../com.aspose.cad/image/#cansave)(ImageOptionsBase) | Determines whether this drawing can be exported with the supplied save options. |
| [changeCustomProperty](#changecustomproperty)(String, String) | Updates a custom property and related CAD field objects with a new value. |
| [close](../../com.aspose.cad/disposableobject/#close)() | Implements the Closable interface and can be used in the try-with-resources statement since JDK 1.7. This method simply call dispose method. |
| [dispose](../../com.aspose.cad/disposableobject/#dispose)() | Disposes the current instance. |
| [equals](#equals)(Object) |  |
| [explodeInsert](#explodeinsert)(String, boolean) | Explodes an insert and places the resulting entities in its container. |
| [fillBounds](#fillbounds)() | Fills Bounds property (contain minimum and maximum point of entity) for all entities. |
| [getActivePage](#getactivepage)() | Returns the active page. |
| [getAnnotationService](../../com.aspose.cad/image/#getannotationservice)() | Returns the annotation service. |
| [getAppIdTables](#getappidtables)() | Returns the application identifier tables. |
| [getApplicationVersion](#getapplicationversion)() | Returns the application version. |
| [getBlockEntities](#getblockentities)() | Returns the block entities. |
| [getBlocksTables](#getblockstables)() | Returns the blocks tables. |
| [getBounds](#getbounds)(CadEntityBase) | Fills Bounds property (contain minimum and maximum point of entity) for all entities. |
| [getBounds](../../com.aspose.cad/image/#getbounds)() | Returns the bounds of this drawing. The returned rectangle starts at the origin and uses the current [`image size`](../../com.aspose.cad/image/getsize/); calling this method also verifies that the image has not been disposed. |
| [getCadAcds](#getcadacds)() | Returns the CadAcds list. |
| [getClass](#getclass)() |  |
| [getClassEntities](#getclassentities)() | Returns the class entities. |
| [getContainer](../../com.aspose.cad/image/#getcontainer)() | Returns the parent image that contains this image. A `null` value identifies a top-level drawing. Follow the container chain when an operation must be applied to the owning drawing: |
| [getCustomProperties](#getcustomproperties)() | Returns the custom properties. |
| [getDataStreamContainer](../../com.aspose.cad/datastreamsupporter/#getdatastreamcontainer)() | Returns the object's data stream. |
| [getDefaultFont](#getdefaultfont)() | Returns the default font. |
| [getDefaultLineWeight](#getdefaultlineweight)() | Returns the default line weight. |
| [getDepth](#getdepth)() | Returns the image depth. |
| [getDimensionStyles](#getdimensionstyles)() | Returns the dimension styles. |
| [getDisposed](../../com.aspose.cad/disposableobject/#getdisposed)() | Returns a value indicating whether this instance is disposed. |
| [getEntities](#getentities)() | Returns the entities. |
| [getFileEncoding](#getfileencoding)() | Returns file's encoding. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(String) | Returns the file format. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(InputStream) | Returns the file format. |
| [getHeader](#getheader)() | Returns the header. |
| [getHeight](#getheight)() | Returns the image height. |
| [getLayers](#getlayers)() | Returns the layers. |
| [getLayouts](#getlayouts)() | Returns the layouts map. |
| [getLineTypes](#getlinetypes)() | Returns the dimension styles. |
| [getMaintenanceVersion](#getmaintenanceversion)() | Returns the maintenance version. |
| [getMaxPoint](#getmaxpoint)() | Returns the max point. |
| [getMinPoint](#getminpoint)() | Returns the min point. |
| [getObjects](#getobjects)() | Returns the objects. |
| [getPalette](../../com.aspose.cad/image/#getpalette)() | Returns the color palette associated with this image. |
| [getSize](../../com.aspose.cad/image/#getsize)() | Returns the current drawing dimensions as a new `Size` value. |
| [getSpecifiedEncoding](#getspecifiedencoding)() | Returns the specified encoding. |
| [getSpecifiedMifEncoding](#getspecifiedmifencoding)() | Returns the specified MIF character encoding. |
| [getStrings](#getstrings)() | Returns all string values from image. |
| [getStyles](#getstyles)() | Returns the styles. |
| [getThumbnailImage](#getthumbnailimage)() | Returns the thumbnail image. |
| [getUCSs](#getucss)() | Returns the uc ss. |
| [getUnitType](../../com.aspose.cad/image/#getunittype)() | Returns current unit type. |
| [getUnitlessDefaultUnitType](../../com.aspose.cad/image/#getunitlessdefaultunittype)() | Assumed unit type when UnitType is set to Unitless |
| [getViewPorts](#getviewports)() | Returns the view ports. |
| [getViews](#getviews)() | Returns the views. |
| [getWatermarkGuardService](../../com.aspose.cad/image/#getwatermarkguardservice)() | Returns the watermark service associated with this drawing. |
| [getWidth](#getwidth)() | Returns the image width. |
| [hashCode](#hashcode)() |  |
| [isCached](#iscached)() | Returns a value indicating whether object's data is cached currently and no data reading is required. |
| static [load](../../com.aspose.cad/image/#load)(String, LoadOptions) | Loads a drawing from a file using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(String) | Loads a drawing from a file using default `LoadOptions`. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, LoadOptions) | Loads a drawing from an input stream using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, String, LoadOptions) | Loads a drawing from a stream and uses `fileName` as the format hint. This overload is useful when the stream itself has no file-system name. |
| static [load](../../com.aspose.cad/image/#load)(InputStream) | Loads a drawing from an input stream using default `LoadOptions`. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeCustomProperty](#removecustomproperty)(String) | Removes a custom property from the drawing. |
| [save](../../com.aspose.cad/image/#save)() | Saves the image data to the underlying stream. |
| [save](../../com.aspose.cad/image/#save)(String, ImageOptionsBase) | Exports this drawing to a file using the specified format options. The concrete [`ImageOptionsBase`](../../com.aspose.cad.imageoptions/imageoptionsbase/) implementation selects the target format. |
| [save](../../com.aspose.cad/image/#save)(OutputStream, ImageOptionsBase) | Exports this drawing to an output stream using the specified format options. The method writes synchronously and does not close the caller-owned stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(OutputStream) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(RandomAccessFile) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String) | Saves the object's data to the specified file location. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String, boolean) | Saves the object's data to the specified file location. |
| [setAppIdTables](#setappidtables)(CadAppIdDictionary) | Sets the application identifier tables. |
| [setApplicationVersion](#setapplicationversion)(int) | Sets the application version. |
| [setBlockEntities](#setblockentities)(CadBlockDictionary) | Sets the block entities. |
| [setBlocksTables](#setblockstables)(CadBlockRecordList) | Sets the blocks tables. |
| [setCadAcds](#setcadacds)(CadAcdsList) | Sets the CadAcds list |
| [setClassEntities](#setclassentities)(CadClassList) | Sets the class entities. |
| [setDefaultFont](#setdefaultfont)(String) | Sets the default font. |
| [setDefaultLineWeight](#setdefaultlineweight)(float) | Sets the default line weight. |
| [setDimensionStyles](#setdimensionstyles)(CadDimensionDictionary) | Sets the dimension styles. |
| [setEntities](#setentities)(List&lt;CadEntityBase&gt;) | Sets the entities. |
| [setFileEncoding](#setfileencoding)(CodePages) | Sets file's encoding |
| [setHeader](#setheader)(CadHeader) | Sets the header. |
| [setLayers](#setlayers)(CadLayersList) | Sets the layers. |
| [setLineTypes](#setlinetypes)(CadLineTypesDictionary) | Sets the dimension styles. |
| [setMaintenanceVersion](#setmaintenanceversion)(int) | Sets the maintenance version. |
| [setObjects](#setobjects)(CadBaseObject[]) | Sets the objects. |
| [setPalette](../../com.aspose.cad/image/#setpalette)(IColorPalette) | Replaces the color palette associated with this image. Palette change notifications are raised before and after the value is replaced; assigning the current instance has no effect. |
| [setSpecifiedEncoding](#setspecifiedencoding)(CodePages) | Sets the specified encoding. |
| [setSpecifiedMifEncoding](#setspecifiedmifencoding)(int) | Sets the specified MIF character encoding |
| [setStyles](#setstyles)(CadStylesList) | Sets the styles. |
| [setThumbnailImage](#setthumbnailimage)(CadThumbnailImage) | Sets the thumbnail image. |
| [setUCSs](#setucss)(CadUcsList) | Sets the uc ss. |
| [setViewPorts](#setviewports)(CadVportList) | Sets the view ports. |
| [setViews](#setviews)(CadViewList) | Sets the views. |
| [toString](#tostring)() |  |
| [tryRemoveEntity](#tryremoveentity)(CadEntityBase) | Removes entity from blocks for DWG format. |
| [tryRemoveEntity](../../com.aspose.cad/ihasentities/#tryremoveentity)(T) | Removes entity from drawing if present |
| [updateSize](#updatesize)() |  |
| [updateSize](#updatesize_1)(boolean) | Updates size of an image after changes, that may affect initial size, e.g. removing of entities. MinPoint, MaxPoint, Width and Height properties of image are updated. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadImage() {#constructor}

Initializes a new instance of the [`CadImage`](../cadimage/) class.

### addCustomProperty(String, String) {#addcustomproperty}

Adds a custom property to the drawing

```java
public final void addCustomProperty(String customPropName, String customPropValue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| customPropName | String | The name of the custom property to add. |
| customPropValue | String | The value of the custom property. |

### cacheData() {#cachedata}

Caches the data and ensures no additional data loading will be performed from the underlying `DataStreamSupporter` data stream.

```java
public final void cacheData()
```

### changeCustomProperty(String, String) {#changecustomproperty}

Updates a custom property and related CAD field objects with a new value.

```java
public final void changeCustomProperty(String customPropName, String newCustomPropValue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| customPropName | String | The custom property name. |
| newCustomPropValue | String | The new property value. |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### explodeInsert(String, boolean) {#explodeinsert}

Explodes an insert and places the resulting entities in its container.

```java
public final CadEntityBase[] explodeInsert(String objectID, boolean recurse)
```

| Parameter | Type | Description |
| --- | --- | --- |
| objectID | String | the insert handle, or its numeric identifier in older formats; see [`CadEntityBase.getId()`](../../com.aspose.cad.fileformats.cad.cadobjects/cadentitybase/getid/) |
| recurse | boolean | whether to explode child inserts recursively |

**Returns:** the entities from the exploded insert, or `null` if the insert
is not found or cannot be exploded

### fillBounds() {#fillbounds}

Fills Bounds property (contain minimum and maximum point of entity) for all entities.

```java
public final void fillBounds()
```

### getActivePage() {#getactivepage}

Returns the active page.

```java
public final CadLayout getActivePage()
```

**Returns:** the active page.

### getAppIdTables() {#getappidtables}

Returns the application identifier tables.

```java
public final CadAppIdDictionary getAppIdTables()
```

**Returns:** The application identifier tables.

### getApplicationVersion() {#getapplicationversion}

Returns the application version.

```java
public final int getApplicationVersion()
```

**Returns:** The application version.

### getBlockEntities() {#getblockentities}

Returns the block entities.

```java
public final CadBlockDictionary getBlockEntities()
```

**Returns:** The block entities.

### getBlocksTables() {#getblockstables}

Returns the blocks tables.

```java
public final CadBlockRecordList getBlocksTables()
```

**Returns:** The blocks tables.

### getBounds(CadEntityBase) {#getbounds}

Fills Bounds property (contain minimum and maximum point of entity) for all entities.

```java
public final void getBounds(CadEntityBase entity)
```

| Parameter | Type | Description |
| --- | --- | --- |
| entity | CadEntityBase | the entity. |

### getCadAcds() {#getcadacds}

Returns the CadAcds list.

```java
public final CadAcdsList getCadAcds()
```

**Returns:** the CadAcds list.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getClassEntities() {#getclassentities}

Returns the class entities.

```java
public final CadClassList getClassEntities()
```

**Returns:** The class entities.

### getCustomProperties() {#getcustomproperties}

Returns the custom properties.

The custom data.

```java
public Map<String,String> getCustomProperties()
```

**Returns:** the custom properties. The custom data.

### getDefaultFont() {#getdefaultfont}

Returns the default font.

```java
public final String getDefaultFont()
```

**Returns:** The default font.

### getDefaultLineWeight() {#getdefaultlineweight}

Returns the default line weight.

```java
public final float getDefaultLineWeight()
```

**Returns:** The default line weight.

### getDepth() {#getdepth}

Returns the image depth.

```java
public int getDepth()
```

**Returns:** The image depth.

### getDimensionStyles() {#getdimensionstyles}

Returns the dimension styles.

```java
public final CadDimensionDictionary getDimensionStyles()
```

**Returns:** The dimension styles.

### getEntities() {#getentities}

Returns the entities.

```java
public final Stream<CadEntityBase> getEntities()
```

**Returns:** The entities.

### getFileEncoding() {#getfileencoding}

Returns file's encoding.

```java
public final CodePages getFileEncoding()
```

**Returns:** file's encoding.

### getHeader() {#getheader}

Returns the header.

```java
public final CadHeader getHeader()
```

**Returns:** The header.

### getHeight() {#getheight}

Returns the image height.

```java
public int getHeight()
```

**Returns:** The image height.

### getLayers() {#getlayers}

Returns the layers.

```java
public final CadLayersList getLayers()
```

**Returns:** The layers.

### getLayouts() {#getlayouts}

Returns the layouts map.

```java
public final LinkedHashMap<String,CadLayout> getLayouts()
```

**Returns:** The layouts.

### getLineTypes() {#getlinetypes}

Returns the dimension styles.

```java
public final CadLineTypesDictionary getLineTypes()
```

**Returns:** The dimension styles.

### getMaintenanceVersion() {#getmaintenanceversion}

Returns the maintenance version.

```java
public final int getMaintenanceVersion()
```

**Returns:** The maintenance version.

### getMaxPoint() {#getmaxpoint}

Returns the max point.

```java
public final Cad3DPoint getMaxPoint()
```

**Returns:** the max point.

### getMinPoint() {#getminpoint}

Returns the min point.

```java
public final Cad3DPoint getMinPoint()
```

**Returns:** the min point.

### getObjects() {#getobjects}

Returns the objects.

```java
public final CadBaseObject[] getObjects()
```

**Returns:** The objects.

| Exception | Condition |
| --- | --- |
| [CadException](../../../com.aspose.cad.cadexceptions.imageformats/cadexception/) | Invalid value for Objects |

### getSpecifiedEncoding() {#getspecifiedencoding}

Returns the specified encoding.

```java
public final CodePages getSpecifiedEncoding()
```

**Returns:** The specified encoding.

### getSpecifiedMifEncoding() {#getspecifiedmifencoding}

Returns the specified MIF character encoding.

```java
public final int getSpecifiedMifEncoding()
```

**Returns:** the specified MIF character encoding.

### getStrings() {#getstrings}

Returns all string values from image.

```java
public String[] getStrings()
```

**Returns:** The array with string values.

### getStyles() {#getstyles}

Returns the styles.

```java
public final CadStylesList getStyles()
```

**Returns:** the styles.

### getThumbnailImage() {#getthumbnailimage}

Returns the thumbnail image.

```java
public final CadThumbnailImage getThumbnailImage()
```

**Returns:** The thumbnail image.

### getUCSs() {#getucss}

Returns the uc ss.

```java
public final CadUcsList getUCSs()
```

**Returns:** The uc ss.

### getViewPorts() {#getviewports}

Returns the view ports.

```java
public final CadVportList getViewPorts()
```

**Returns:** The view ports.

### getViews() {#getviews}

Returns the views.

```java
public final CadViewList getViews()
```

**Returns:** The views.

### getWidth() {#getwidth}

Returns the image width.

```java
public int getWidth()
```

**Returns:** The image width.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isCached() {#iscached}

Returns a value indicating whether object's data is cached currently and no data reading is required.

```java
public final boolean isCached()
```

**Returns:** `true` if object's data is cached; otherwise, `false`.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### removeCustomProperty(String) {#removecustomproperty}

Removes a custom property from the drawing.

```java
public final void removeCustomProperty(String customPropName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| customPropName | String | The name of the custom property to remove. |

### setAppIdTables(CadAppIdDictionary) {#setappidtables}

Sets the application identifier tables.

```java
public final void setAppIdTables(CadAppIdDictionary value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadAppIdDictionary | The application identifier tables. |

### setApplicationVersion(int) {#setapplicationversion}

Sets the application version.

```java
public final void setApplicationVersion(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The application version. |

### setBlockEntities(CadBlockDictionary) {#setblockentities}

Sets the block entities.

```java
public final void setBlockEntities(CadBlockDictionary value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadBlockDictionary | The block entities. |

### setBlocksTables(CadBlockRecordList) {#setblockstables}

Sets the blocks tables.

```java
public final void setBlocksTables(CadBlockRecordList value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadBlockRecordList | The blocks tables. |

### setCadAcds(CadAcdsList) {#setcadacds}

Sets the CadAcds list

```java
public final void setCadAcds(CadAcdsList value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadAcdsList | The value to set. |

### setClassEntities(CadClassList) {#setclassentities}

Sets the class entities.

```java
public final void setClassEntities(CadClassList value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadClassList | The class entities. |

### setDefaultFont(String) {#setdefaultfont}

Sets the default font.

```java
public final void setDefaultFont(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The default font. |

### setDefaultLineWeight(float) {#setdefaultlineweight}

Sets the default line weight.

```java
public final void setDefaultLineWeight(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The default line weight. |

### setDimensionStyles(CadDimensionDictionary) {#setdimensionstyles}

Sets the dimension styles.

```java
public final void setDimensionStyles(CadDimensionDictionary value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadDimensionDictionary | The dimension styles. |

### setEntities(List&lt;CadEntityBase&gt;) {#setentities}

Sets the entities.

```java
public final void setEntities(List<CadEntityBase> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<CadEntityBase> | The entities. |

### setFileEncoding(CodePages) {#setfileencoding}

Sets file's encoding

```java
public final void setFileEncoding(CodePages value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CodePages | The value to set. |

### setHeader(CadHeader) {#setheader}

Sets the header.

```java
public final void setHeader(CadHeader value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadHeader | The header. |

### setLayers(CadLayersList) {#setlayers}

Sets the layers.

```java
public final void setLayers(CadLayersList value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadLayersList | The layers. |

### setLineTypes(CadLineTypesDictionary) {#setlinetypes}

Sets the dimension styles.

```java
public final void setLineTypes(CadLineTypesDictionary value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadLineTypesDictionary | The dimension styles. |

### setMaintenanceVersion(int) {#setmaintenanceversion}

Sets the maintenance version.

```java
public final void setMaintenanceVersion(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The maintenance version. |

### setObjects(CadBaseObject[]) {#setobjects}

Sets the objects.

```java
public final void setObjects(CadBaseObject[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadBaseObject[] | The objects. |

| Exception | Condition |
| --- | --- |
| [CadException](../../../com.aspose.cad.cadexceptions.imageformats/cadexception/) | Invalid value for Objects |

### setSpecifiedEncoding(CodePages) {#setspecifiedencoding}

Sets the specified encoding.

```java
public final void setSpecifiedEncoding(CodePages value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CodePages | The specified encoding. |

### setSpecifiedMifEncoding(int) {#setspecifiedmifencoding}

Sets the specified MIF character encoding

```java
public final void setSpecifiedMifEncoding(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setStyles(CadStylesList) {#setstyles}

Sets the styles.

```java
public final void setStyles(CadStylesList value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadStylesList | The value to set. |

### setThumbnailImage(CadThumbnailImage) {#setthumbnailimage}

Sets the thumbnail image.

```java
public final void setThumbnailImage(CadThumbnailImage value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadThumbnailImage | The thumbnail image. |

### setUCSs(CadUcsList) {#setucss}

Sets the uc ss.

```java
public final void setUCSs(CadUcsList value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadUcsList | The uc ss. |

### setViewPorts(CadVportList) {#setviewports}

Sets the view ports.

```java
public final void setViewPorts(CadVportList value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadVportList | The view ports. |

### setViews(CadViewList) {#setviews}

Sets the views.

```java
public final void setViews(CadViewList value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadViewList | The views. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### tryRemoveEntity(CadEntityBase) {#tryremoveentity}

Removes entity from blocks for DWG format.

```java
public void tryRemoveEntity(CadEntityBase entityToRemove)
```

| Parameter | Type | Description |
| --- | --- | --- |
| entityToRemove | CadEntityBase | Entity to be removed. |

### updateSize() {#updatesize}

```java
public final void updateSize()
```

### updateSize(boolean) {#updatesize_1}

Updates size of an image after changes, that may affect initial size, e.g. removing of entities.
MinPoint, MaxPoint, Width and Height properties of image are updated.

```java
public final void updateSize(boolean includeBeyondSize)
```

| Parameter | Type | Description |
| --- | --- | --- |
| includeBeyondSize | boolean | Determines whether entities that lie outside the boundaries of the image size should affect the new image size. |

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

* class [Image](../../com.aspose.cad/image/)
* interface [IHasEntities](../../com.aspose.cad/ihasentities/)
* interface [IHasLayouts](../../com.aspose.cad/ihaslayouts/)
* namespace [com.aspose.cad.fileformats.cad](../../com.aspose.cad.fileformats.cad/)
* assembly [Aspose.CAD](../../)

