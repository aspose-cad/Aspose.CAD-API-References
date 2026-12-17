---
title: "ThreeDSImage Class"
linktitle: "ThreeDSImage"
articleTitle: "ThreeDSImage"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.threeds.ThreeDSImage class. 3DS image class. Allows to load 3D models from 3DS files. In example below 3D model loaded from file a..."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.threeds/threedsimage/"
keywords: "ThreeDSImage, com.aspose.cad.fileformats.threeds, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ThreeDSImage class

3DS image class.
Allows to load 3D models from 3DS files. In example below 3D model loaded from file and exported to PDF.
The resulting PDF file will contain projection of 3D model occupying the entire page with margins.

```java
public class ThreeDSImage extends Image
```

## Constructors

| Name | Description |
| --- | --- |
| [ThreeDSImage](#constructor)() | Initializes a new instance of the ThreeDSImage class. |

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
| [getAmbientLight](#getambientlight)() | The ambient light color. |
| [getAnnotationService](../../com.aspose.cad/image/#getannotationservice)() | Returns the annotation service. |
| [getBounds](../../com.aspose.cad/image/#getbounds)() | Returns the bounds of this drawing. The returned rectangle starts at the origin and uses the current [`image size`](../../com.aspose.cad/image/getsize/); calling this method also verifies that the image has not been disposed. |
| [getClass](#getclass)() |  |
| [getContainer](../../com.aspose.cad/image/#getcontainer)() | Returns the parent image that contains this image. A `null` value identifies a top-level drawing. Follow the container chain when an operation must be applied to the owning drawing: |
| [getCustomProperties](../../com.aspose.cad/image/#getcustomproperties)() | Returns format-specific custom properties exposed by an overriding image implementation. The base class does not provide custom properties. |
| [getDataStreamContainer](../../com.aspose.cad/datastreamsupporter/#getdatastreamcontainer)() | Returns the object's data stream. |
| [getDepth](#getdepth)() | Returns the image depth. The image depth. |
| [getDisposed](../../com.aspose.cad/disposableobject/#getdisposed)() | Returns a value indicating whether this instance is disposed. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(String) | Returns the file format. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(InputStream) | Returns the file format. |
| [getHeight](#getheight)() | Returns the image height. The image height. |
| [getMaterials](#getmaterials)() |  |
| [getMeshVersion](#getmeshversion)() | The Version. |
| [getMeshes](#getmeshes)() | The list of the meshes. |
| [getPalette](../../com.aspose.cad/image/#getpalette)() | Returns the color palette associated with this image. |
| [getSize](../../com.aspose.cad/image/#getsize)() | Returns the current drawing dimensions as a new `Size` value. |
| [getStrings](../../com.aspose.cad/image/#getstrings)() | Returns all string values from image. |
| [getThreeDSVersion](#getthreedsversion)() | The Version. |
| [getUnitType](../../com.aspose.cad/image/#getunittype)() | Returns current unit type. |
| [getUnitlessDefaultUnitType](../../com.aspose.cad/image/#getunitlessdefaultunittype)() | Assumed unit type when UnitType is set to Unitless |
| [getWatermarkGuardService](../../com.aspose.cad/image/#getwatermarkguardservice)() | Returns the watermark service associated with this drawing. |
| [getWidth](#getwidth)() | Returns the image width. The image width. |
| [hasMaterials](#hasmaterials)() |  |
| [hasMeshes](#hasmeshes)() | Gets a value indicating whether object has materials. |
| [hashCode](#hashcode)() |  |
| [isCached](#iscached)() | Returns a value indicating whether object's data is cached currently and no data readig is required. |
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
| [setAmbientLight](#setambientlight)(Vector3F) | The ambient light color. |
| [setPalette](../../com.aspose.cad/image/#setpalette)(IColorPalette) | Replaces the color palette associated with this image. Palette change notifications are raised before and after the value is replaced; assigning the current instance has no effect. |
| [toString](#tostring)() |  |
| [updateImage](#updateimage)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### ThreeDSImage() {#constructor}

Initializes a new instance of the ThreeDSImage class.

### cacheData() {#cachedata}

Caches the data and ensures no additional data loading will be performed
from the underlying `DataStreamSupporter.DataStreamContainer`.

```java
public void cacheData()
```

| Exception | Condition |
| --- | --- |
| NotImplementedException |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAmbientLight() {#getambientlight}

The ambient light color.

```java
public final Vector3F getAmbientLight()
```

**Returns:** the ambient light color.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDepth() {#getdepth}

Returns the image depth.
The image depth.

```java
public int getDepth()
```

**Returns:** the image depth.

### getHeight() {#getheight}

Returns the image height.
The image height.

```java
public int getHeight()
```

**Returns:** the image height.

### getMaterials() {#getmaterials}

```java
public final List<ThreeDSMaterial> getMaterials()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[ThreeDSMaterial](../../../com.aspose.cad.fileformats.threeds.elements/threedsmaterial/)>

### getMeshVersion() {#getmeshversion}

The Version.

```java
public final long getMeshVersion()
```

**Returns:** the Version.

### getMeshes() {#getmeshes}

The list of the meshes.

```java
public final List<ThreeDSMesh> getMeshes()
```

**Returns:** the list of the meshes.

### getThreeDSVersion() {#getthreedsversion}

The Version.

```java
public final long getThreeDSVersion()
```

**Returns:** the Version.

### getWidth() {#getwidth}

Returns the image width.
The image width.

```java
public int getWidth()
```

**Returns:** the image width.

### hasMaterials() {#hasmaterials}

```java
public final boolean hasMaterials()
```

**Returns:** boolean

### hasMeshes() {#hasmeshes}

Gets a value indicating whether object has materials.

```java
public final boolean hasMeshes()
```

**Returns:** boolean

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isCached() {#iscached}

Returns a value indicating whether object's data is cached currently and no data readig is required.

`true` if object's data is cached; otherwise, `false`.

```java
public boolean isCached()
```

**Returns:** a value indicating whether object's data is cached currently and no data readig is required. `true` if object's data is cached; otherwise, `false`.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setAmbientLight(Vector3F) {#setambientlight}

The ambient light color.

```java
public final void setAmbientLight(Vector3F value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vector3F | the ambient light color. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### updateImage() {#updateimage}

```java
public final void updateImage()
```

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
* namespace [com.aspose.cad.fileformats.threeds](../../com.aspose.cad.fileformats.threeds/)
* assembly [Aspose.CAD](../../)

