---
title: "DwfImage Class"
linktitle: "DwfImage"
articleTitle: "DwfImage"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.DwfImage class. DWF image class. Provides reading of DWF/DWFX format files, their processing and their export to other formats."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.dwf/dwfimage/"
keywords: "DwfImage, com.aspose.cad.fileformats.dwf, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DwfImage class

DWF image class.
Provides reading of DWF/DWFX format files, their processing and their export to other formats.

```java
public final class DwfImage extends Image
```

## Methods

| Name | Description |
| --- | --- |
| [addElement](#addelement)(int, DwfWhipDrawable) | Adds graphic element to specified page. Provides an opportunity to add a new graphic element to the existing ones in the image. To add it, you need to create a new graphic element and specify the index of the page in `Pages`([`DwfImage.getPages()`](./getpages/)) array to which the element should be added. |
| [cacheData](#cachedata)() | Caches the data and ensures no additional data loading will be performed from the underlying `DataStreamSupporter` data stream. Depending on the loading options only the necessary part of the data can be loaded into the cache from the image data. In this case, we can use this method to load all image data into the cache. |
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
| [getDepth](#getdepth)() | Returns the image depth. |
| [getDisposed](../../com.aspose.cad/disposableobject/#getdisposed)() | Returns a value indicating whether this instance is disposed. |
| [getElementCount](#getelementcount)(int) | Returns count of graphic elements from specified page. Provides the ability to determine the number of graphic elements on a specific image page. To get this value, you need to specify the page index in the array `Pages`([`DwfImage.getPages()`](./getpages/)), the number of elements of which you want to get. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(String) | Returns the file format. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(InputStream) | Returns the file format. |
| [getHeight](#getheight)() | Returns the image height. Defines the Y-axis distance between the bottommost point of all graphical objects in the image and their topmost point. The distance is measured in the unit type reported by the `Image` API. The image height. |
| [getLayers](#getlayers)() | Returns DWF pages layers. Returns the enumerable collection of DWF layers. The DWF data can be assigned to a specific DWF layer, which is a grouping drawing objects. |
| [getMetadata](#getmetadata)() | Returns the metadata information. Returns the array of metadata records from manifest and descriptors resources of Dwf/Dwfx package. |
| [getPages](#getpages)() | Returns the DWF pages. Returns an array of all DWF pages that are contained in the DWF image. Each DWF page defines all its available graphical parameters and all the objects that are drawn on it. |
| [getPalette](../../com.aspose.cad/image/#getpalette)() | Returns the color palette associated with this image. |
| [getSize](../../com.aspose.cad/image/#getsize)() | Returns the current drawing dimensions as a new `Size` value. |
| [getStrings](#getstrings)() | Returns all string values from image. Provides an opportunity to get the values of all text graphic elements present in the image in the form of an array of strings. |
| [getUnitType](#getunittype)() | Returns current unit type. |
| [getUnitlessDefaultUnitType](../../com.aspose.cad/image/#getunitlessdefaultunittype)() | Assumed unit type when UnitType is set to Unitless |
| [getWatermarkGuardService](../../com.aspose.cad/image/#getwatermarkguardservice)() | Returns the watermark service associated with this drawing. |
| [getWidth](#getwidth)() | Returns the image width. Defines the X-axis distance between the leftmost point of all graphic objects in the image and their rightmost point. The distance is measured in the unit type reported by the `Image` API. |
| [hashCode](#hashcode)() |  |
| [isCached](#iscached)() | Returns a value indicating whether object's data is cached currently and no data reading is required. Depending on the loading options only the necessary part of the data can be loaded into the cache from the image data. In this case, we can use this property to determine that only part of the image data is loaded into the cache. `true` if object's data is cached; otherwise, `false`. |
| static [load](../../com.aspose.cad/image/#load)(String, LoadOptions) | Loads a drawing from a file using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(String) | Loads a drawing from a file using default `LoadOptions`. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, LoadOptions) | Loads a drawing from an input stream using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, String, LoadOptions) | Loads a drawing from a stream and uses `fileName` as the format hint. This overload is useful when the stream itself has no file-system name. |
| static [load](../../com.aspose.cad/image/#load)(InputStream) | Loads a drawing from an input stream using default `LoadOptions`. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeElement](#removeelement)(int, int) | Removes graphic element from specified page. Provides the ability to remove a graphic element from the image. To remove it, you need to specify the page index in `Pages`([`DwfImage.getPages()`](./getpages/)) array from which the element should be removed and the index of the element in `DwfPage.Entities`([`DwfPage.getEntities()`](../dwfpage/getentities/)) array. |
| [save](../../com.aspose.cad/image/#save)() | Saves the image data to the underlying stream. |
| [save](../../com.aspose.cad/image/#save)(String, ImageOptionsBase) | Exports this drawing to a file using the specified format options. The concrete [`ImageOptionsBase`](../../com.aspose.cad.imageoptions/imageoptionsbase/) implementation selects the target format. |
| [save](../../com.aspose.cad/image/#save)(OutputStream, ImageOptionsBase) | Exports this drawing to an output stream using the specified format options. The method writes synchronously and does not close the caller-owned stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(OutputStream) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(RandomAccessFile) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String) | Saves the object's data to the specified file location. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String, boolean) | Saves the object's data to the specified file location. |
| [setMetadata](#setmetadata)(DwfMetadata[]) | Sets the metadata information. Returns the array of metadata records from manifest and descriptors resources of Dwf/Dwfx package. |
| [setPalette](../../com.aspose.cad/image/#setpalette)(IColorPalette) | Replaces the color palette associated with this image. Palette change notifications are raised before and after the value is replaced; assigning the current instance has no effect. |
| [toString](#tostring)() |  |
| [updateSize](#updatesize)() | Updates the image size. Provides forced calculation of image size parameters. This calculation must be performed before using the image size parameters after changing the graphic content of the image that affects the image size parameters. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### addElement(int, DwfWhipDrawable) {#addelement}

Adds graphic element to specified page.
Provides an opportunity to add a new graphic element to the existing ones in the image.
To add it, you need to create a new graphic element and
specify the index of the page in `Pages`([`DwfImage.getPages()`](./getpages/)) array to which the element should be added.

```java
public void addElement(int pageNumber, DwfWhipDrawable element)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pageNumber | int | Index of the page in `Pages`([`DwfImage.getPages()`](./getpages/)) array to add element to. |
| element | DwfWhipDrawable | Element to be added. |

### cacheData() {#cachedata}

Caches the data and ensures no additional data loading will be performed from the underlying `DataStreamSupporter` data stream.
Depending on the loading options only the necessary part of the data can be loaded into the cache from the image data.
In this case, we can use this method to load all image data into the cache.

```java
public void cacheData()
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

Returns the image depth.

The image depth.

```java
public int getDepth()
```

**Returns:** the image depth.

### getElementCount(int) {#getelementcount}

Returns count of graphic elements from specified page.
Provides the ability to determine the number of graphic elements on a specific image page.
To get this value, you need to specify the page index in the array `Pages`([`DwfImage.getPages()`](./getpages/)), the number of elements of which you want to get.

```java
public int getElementCount(int pageNumber)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pageNumber | int | Index of page to get count of graphic elements from. |

**Returns:** Count of graphic elements in specified page.

### getHeight() {#getheight}

Returns the image height.
Defines the Y-axis distance between the bottommost point of all graphical objects in the image and their topmost point.
The distance is measured in the unit type reported by the `Image` API.
The image height.

```java
public int getHeight()
```

**Returns:** the image height in the drawing's unit type

### getLayers() {#getlayers}

Returns DWF pages layers.
Returns the enumerable collection of DWF layers.
The DWF data can be assigned to a specific DWF layer, which is a grouping drawing objects.

```java
public DwfLayersList getLayers()
```

**Returns:** dWF pages layers. Returns the enumerable collection of DWF layers. The DWF data can be assigned to a specific DWF layer, which is a grouping drawing objects.

### getMetadata() {#getmetadata}

Returns the metadata information.
Returns the array of metadata records from manifest and descriptors resources of Dwf/Dwfx package.

```java
public DwfMetadata[] getMetadata()
```

**Returns:** the metadata information. Returns the array of metadata records from manifest and descriptors resources of Dwf/Dwfx package.

### getPages() {#getpages}

Returns the DWF pages.
Returns an array of all DWF pages that are contained in the DWF image.
Each DWF page defines all its available graphical parameters and all the objects that are drawn on it.

```java
public DwfPage[] getPages()
```

**Returns:** the DWF pages. Returns an array of all DWF pages that are contained in the DWF image. Each DWF page defines all its available graphical parameters and all the objects that are drawn on it.

### getStrings() {#getstrings}

Returns all string values from image.
Provides an opportunity to get the values of all text graphic elements present
in the image in the form of an array of strings.

```java
public String[] getStrings()
```

**Returns:** The array with string values.

### getUnitType() {#getunittype}

Returns current unit type.

```java
public UnitType getUnitType()
```

**Returns:** current unit type.

### getWidth() {#getwidth}

Returns the image width.
Defines the X-axis distance between the leftmost point of all graphic objects in the image and their rightmost point.
The distance is measured in the unit type reported by the `Image` API.

The image width.

```java
public int getWidth()
```

**Returns:** the image width in the drawing's unit type

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isCached() {#iscached}

Returns a value indicating whether object's data is cached currently and no data reading is required.
Depending on the loading options only the necessary part of the data can be loaded into the cache from the image data.
In this case, we can use this property to determine that only part of the image data is loaded into the cache.
`true` if object's data is cached; otherwise, `false`.

```java
public boolean isCached()
```

**Returns:** a value indicating whether object's data is cached currently and no data reading is required. Depending on the loading options only the necessary part of the data can be loaded into the cache from the image data. In this case, we can use this property to determine that only part of the image data is loaded into the cache. `true` if object's data is cached; otherwise, `false`.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### removeElement(int, int) {#removeelement}

Removes graphic element from specified page.
Provides the ability to remove a graphic element from the image.
To remove it, you need to specify the page index in `Pages`([`DwfImage.getPages()`](./getpages/)) array from which the element should be removed
and the index of the element in `DwfPage.Entities`([`DwfPage.getEntities()`](../dwfpage/getentities/)) array.

```java
public void removeElement(int pageNumber, int elementIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pageNumber | int | Index of page in `Pages`([`DwfImage.getPages()`](./getpages/)) array to remove element from. |
| elementIndex | int | Index of element to be removed. |

### setMetadata(DwfMetadata[]) {#setmetadata}

Sets the metadata information.
Returns the array of metadata records from manifest and descriptors resources of Dwf/Dwfx package.

```java
public void setMetadata(DwfMetadata[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DwfMetadata[] | the metadata information. Returns the array of metadata records from manifest and descriptors resources of Dwf/Dwfx package. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### updateSize() {#updatesize}

Updates the image size.
Provides forced calculation of image size parameters. This calculation must be performed
before using the image size parameters after changing the graphic content of the image
that affects the image size parameters.

```java
public void updateSize()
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
* namespace [com.aspose.cad.fileformats.dwf](../../com.aspose.cad.fileformats.dwf/)
* assembly [Aspose.CAD](../../)

