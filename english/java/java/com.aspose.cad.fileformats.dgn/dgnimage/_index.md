---
title: "DgnImage Class"
linktitle: "DgnImage"
articleTitle: "DgnImage"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.DgnImage class. Represents a MicroStation DGN drawing loaded through the `Image` API. The class exposes the drawing elements, ..."
type: docs
weight: 120
url: "/java/com.aspose.cad.fileformats.dgn/dgnimage/"
keywords: "DgnImage, com.aspose.cad.fileformats.dgn, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DgnImage class

Represents a MicroStation DGN drawing loaded through the `Image` API.

The class exposes the drawing elements, views and layouts together with the
geometric extents calculated from graphical objects. The reported
[`width`](./getwidth/), [`height`](./getheight/) and
[`depth`](./getdepth/) are expressed in the drawing units described by
[`Image.getUnitType()`](../../com.aspose.cad/image/getunittype/).

Use the base `Image` API to load and close the drawing:

```java
public class DgnImage extends Image implements IHasEntities<DgnDrawableEntityBase>, IHasLayouts<IDrawingLayout<DgnDrawableEntityBase>,DgnDrawableEntityBase>
```

## Examples

```java
try (Image loaded = Image.load("drawing.dgn")) {
    DgnImage drawing = (DgnImage) loaded;
    System.out.printf("Size: %.2f x %.2f %s%n",
            drawing.getWidth(), drawing.getHeight(), drawing.getUnitType());
}
```

## Methods

| Name | Description |
| --- | --- |
| [cacheData](#cachedata)() | Caches the data and ensures no additional data loading will be performed from the underlying `DataStreamSupporter.DataStreamContainer`. |
| static [canLoad](../../com.aspose.cad/image/#canload)(String) | Determines whether image can be loaded from the specified file path. |
| static [canLoad](../../com.aspose.cad/image/#canload)(String, LoadOptions) | Determines whether an image can be loaded from the specified file path and optionally using the specified open options |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream) | Determines whether image can be loaded from the specified stream. |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream, LoadOptions) | Determines whether image can be loaded from the specified stream and optionally using the specified `loadOptions`. |
| [canSave](../../com.aspose.cad/image/#cansave)(ImageOptionsBase) | Determines whether this drawing can be exported with the supplied save options. |
| [close](../../com.aspose.cad/disposableobject/#close)() | Implements the Closable interface and can be used in the try-with-resources statement since JDK 1.7. This method simply call dispose method. |
| [dispose](../../com.aspose.cad/disposableobject/#dispose)() | Disposes the current instance. |
| [equals](#equals)(Object) |  |
| [getAnnotationService](../../com.aspose.cad/image/#getannotationservice)() | Returns the annotation service. |
| [getBounds](../../com.aspose.cad/image/#getbounds)() | Returns the bounds of this drawing. The returned rectangle starts at the origin and uses the current [`image size`](../../com.aspose.cad/image/getsize/); calling this method also verifies that the image has not been disposed. |
| [getClass](#getclass)() |  |
| [getContainer](../../com.aspose.cad/image/#getcontainer)() | Returns the parent image that contains this image. A `null` value identifies a top-level drawing. Follow the container chain when an operation must be applied to the owning drawing: |
| [getCustomProperties](../../com.aspose.cad/image/#getcustomproperties)() | Returns format-specific custom properties exposed by an overriding image implementation. The base class does not provide custom properties. |
| [getDataStreamContainer](../../com.aspose.cad/datastreamsupporter/#getdatastreamcontainer)() | Returns the object's data stream. |
| [getDepth](#getdepth)() | Returns the Z-axis extent of the drawing. For a two-dimensional DGN file this value is normally zero. |
| [getDisposed](../../com.aspose.cad/disposableobject/#getdisposed)() | Returns a value indicating whether this instance is disposed. |
| [getEntities](#getentities)() | Returns a stream over the drawable entities in this DGN drawing. Import restrictions configured for the image are applied while the stream is traversed. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(String) | Returns the file format. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(InputStream) | Returns the file format. |
| [getHeight](#getheight)() | Returns the vertical extent of all graphical objects in the drawing. The value is the distance between the bottommost and topmost points and is expressed in the drawing units reported by `Image` through `getUnitType()`. |
| [getIs3DImage](#getis3dimage)() | Indicates whether the loaded DGN drawing contains three-dimensional data. |
| [getLayouts](#getlayouts)() | Gets the layouts map. |
| [getMaxPoint](#getmaxpoint)() | Returns the maximum X, Y and Z coordinates of the drawing bounds. |
| [getMinPoint](#getminpoint)() | Returns the minimum X, Y and Z coordinates of the drawing bounds. |
| [getPalette](../../com.aspose.cad/image/#getpalette)() | Returns the color palette associated with this image. |
| [getSize](../../com.aspose.cad/image/#getsize)() | Returns the current drawing dimensions as a new `Size` value. |
| [getStrings](#getstrings)() | Gets all string values from image. |
| [getSubUnitType](#getsubunittype)() | Returns the current DGN sub-unit type. |
| [getTags](#gettags)() | Gets the tags. |
| [getUnitType](../../com.aspose.cad/image/#getunittype)() | Returns current unit type. |
| [getUnitlessDefaultUnitType](../../com.aspose.cad/image/#getunitlessdefaultunittype)() | Assumed unit type when UnitType is set to Unitless |
| [getVersion](#getversion)() | Returns the DGN format version detected while loading the drawing. |
| [getViews](#getviews)() | Gets the views. |
| [getWatermarkGuardService](../../com.aspose.cad/image/#getwatermarkguardservice)() | Returns the watermark service associated with this drawing. |
| [getWidth](#getwidth)() | Returns the horizontal extent of all graphical objects in the drawing. The value is the distance between the leftmost and rightmost points and is expressed in the drawing units reported by `Image` through `getUnitType()`. |
| [hashCode](#hashcode)() |  |
| [isCached](#iscached)() | Gets a value indicating whether object's data is cached currently and no data reading is required. |
| static [load](../../com.aspose.cad/image/#load)(String, LoadOptions) | Loads a drawing from a file using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(String) | Loads a drawing from a file using default `LoadOptions`. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, LoadOptions) | Loads a drawing from an input stream using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, String, LoadOptions) | Loads a drawing from a stream and uses `fileName` as the format hint. This overload is useful when the stream itself has no file-system name. |
| static [load](../../com.aspose.cad/image/#load)(InputStream) | Loads a drawing from an input stream using default `LoadOptions`. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [save](../../com.aspose.cad/image/#save)() | Saves the image data to the underlying stream. |
| [save](../../com.aspose.cad/image/#save)(String, ImageOptionsBase) | Exports this drawing to a file using the specified format options. The concrete [`ImageOptionsBase`](../../com.aspose.cad.imageoptions/imageoptionsbase/) implementation selects the target format. |
| [save](../../com.aspose.cad/image/#save)(OutputStream, ImageOptionsBase) | Exports this drawing to an output stream using the specified format options. The method writes synchronously and does not close the caller-owned stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(OutputStream) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(RandomAccessFile) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String) | Saves the object's data to the specified file location. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String, boolean) | Saves the object's data to the specified file location. |
| [setPalette](../../com.aspose.cad/image/#setpalette)(IColorPalette) | Replaces the color palette associated with this image. Palette change notifications are raised before and after the value is replaced; assigning the current instance has no effect. |
| [toString](#tostring)() |  |
| [tryRemoveEntity](#tryremoveentity)(DgnDrawableEntityBase) | `` |
| [tryRemoveEntity](../../com.aspose.cad/ihasentities/#tryremoveentity)(T) | Removes entity from drawing if present |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### cacheData() {#cachedata}

Caches the data and ensures no additional data loading will be performed from the underlying `DataStreamSupporter.DataStreamContainer`.

```java
public final void cacheData()
```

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

### getDepth() {#getdepth}

Returns the Z-axis extent of the drawing.
For a two-dimensional DGN file this value is normally zero.

```java
public int getDepth()
```

**Returns:** the distance between the minimum and maximum Z coordinates

### getEntities() {#getentities}

Returns a stream over the drawable entities in this DGN drawing.
Import restrictions configured for the image are applied while the stream is traversed.

```java
public final Stream<DgnDrawableEntityBase> getEntities()
```

**Returns:** a lazily evaluated stream of drawable DGN entities

### getHeight() {#getheight}

Returns the vertical extent of all graphical objects in the drawing.
The value is the distance between the bottommost and topmost points and is expressed
in the drawing units reported by `Image` through `getUnitType()`.

```java
public int getHeight()
```

**Returns:** the drawing height in the current drawing units

### getIs3DImage() {#getis3dimage}

Indicates whether the loaded DGN drawing contains three-dimensional data.

```java
public boolean getIs3DImage()
```

**Returns:** `true` for a 3D drawing; otherwise, `false`

### getLayouts() {#getlayouts}

Gets the layouts map.

```java
public final LinkedHashMap<String,IDrawingLayout<DgnDrawableEntityBase>> getLayouts()
```

**Returns:** The layouts.

### getMaxPoint() {#getmaxpoint}

Returns the maximum X, Y and Z coordinates of the drawing bounds.

```java
public Cad3DPoint getMaxPoint()
```

**Returns:** a copy of the maximum bounds point

### getMinPoint() {#getminpoint}

Returns the minimum X, Y and Z coordinates of the drawing bounds.

```java
public Cad3DPoint getMinPoint()
```

**Returns:** a copy of the minimum bounds point

### getStrings() {#getstrings}

Gets all string values from image.

```java
public String[] getStrings()
```

**Returns:** The array with string values.

### getSubUnitType() {#getsubunittype}

Returns the current DGN sub-unit type.

```java
public UnitType getSubUnitType()
```

**Returns:** the sub-unit used by this drawing

### getTags() {#gettags}

Gets the tags.

```java
public final DgnElementBase[] getTags()
```

**Returns:** The tags.

### getVersion() {#getversion}

Returns the DGN format version detected while loading the drawing.

```java
public DgnFileVersion getVersion()
```

**Returns:** the loaded DGN version

### getViews() {#getviews}

Gets the views.

```java
public final DgnViewInfo[] getViews()
```

**Returns:** The views.

### getWidth() {#getwidth}

Returns the horizontal extent of all graphical objects in the drawing.
The value is the distance between the leftmost and rightmost points and is expressed
in the drawing units reported by `Image` through `getUnitType()`.

The dimensions can be used directly when preparing rasterization options:

```java
public int getWidth()
```

**Returns:** the drawing width in the current drawing units

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isCached() {#iscached}

Gets a value indicating whether object's data is cached currently and no data reading is required.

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

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### tryRemoveEntity(DgnDrawableEntityBase) {#tryremoveentity}

``

```java
public final void tryRemoveEntity(DgnDrawableEntityBase entityToRemove)
```

| Parameter | Type | Description |
| --- | --- | --- |
| entityToRemove | DgnDrawableEntityBase | Entity to remove |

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
* namespace [com.aspose.cad.fileformats.dgn](../../com.aspose.cad.fileformats.dgn/)
* assembly [Aspose.CAD](../../)

