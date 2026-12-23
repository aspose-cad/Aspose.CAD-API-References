---
title: "PostScriptImage Class"
linktitle: "PostScriptImage"
articleTitle: "PostScriptImage"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.postscript.PostScriptImage class. PostScript image class."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.postscript/postscriptimage/"
keywords: "PostScriptImage, com.aspose.cad.fileformats.postscript, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## PostScriptImage class

PostScript image class.

```java
public class PostScriptImage extends Image
```

## Methods

| Name | Description |
| --- | --- |
| [cacheData](#cachedata)() | Caches the data and ensures no additional data loading will be performed from the underlying data stream. |
| static [canLoad](../../com.aspose.cad/image/#canload)(String) | Determines whether image can be loaded from the specified file path. |
| static [canLoad](../../com.aspose.cad/image/#canload)(String, LoadOptions) | Determines whether an image can be loaded from the specified file path and optionally using the specified open options |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream) | Determines whether image can be loaded from the specified stream. |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream, LoadOptions) | Determines whether image can be loaded from the specified stream and optionally using the specified `loadOptions`. |
| [canSave](../../com.aspose.cad/image/#cansave)(ImageOptionsBase) | Determines whether this drawing can be exported with the supplied save options. |
| [close](../../com.aspose.cad/disposableobject/#close)() | Implements the Closable interface and can be used in the try-with-resources statement since JDK 1.7. This method simply call dispose method. |
| [dispose](../../com.aspose.cad/disposableobject/#dispose)() | Disposes the current instance. |
| [equals](#equals)(Object) |  |
| [getAnnotationService](../../com.aspose.cad/image/#getannotationservice)() | Returns the annotation service. |
| [getBounds](../../com.aspose.cad/image/#getbounds)() | Returns the bounds of this drawing. The returned rectangle starts at the origin and uses the current [`image size`](../../com.aspose.cad/image/#getsize); calling this method also verifies that the image has not been disposed. |
| [getClass](#getclass)() |  |
| [getContainer](../../com.aspose.cad/image/#getcontainer)() | Returns the parent image that contains this image. A `null` value identifies a top-level drawing. Follow the container chain when an operation must be applied to the owning drawing: |
| [getCustomProperties](../../com.aspose.cad/image/#getcustomproperties)() | Returns format-specific custom properties exposed by an overriding image implementation. The base class does not provide custom properties. |
| [getDataStreamContainer](../../com.aspose.cad/datastreamsupporter/#getdatastreamcontainer)() | Returns the object's data stream. |
| [getDepth](../../com.aspose.cad/image/#getdepth)() | Returns the drawing depth reported by this image implementation. The base implementation returns `0`; format-specific subclasses may override it when depth is meaningful. |
| [getDisposed](../../com.aspose.cad/disposableobject/#getdisposed)() | Returns a value indicating whether this instance is disposed. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(String) | Returns the file format. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(InputStream) | Returns the file format. |
| [getHeight](#getheight)() | Returns the image height in points (72 points per inch). |
| [getMaxPoint](#getmaxpoint)() | Returns the maximum point coordinate of drawing elements of all pages in points (72 points per inch). |
| [getMinPoint](#getminpoint)() | Returns the minimum point coordinate of drawing elements of all pages in points (72 points per inch). |
| [getPages](#getpages)() | Returns the image pages. |
| [getPalette](../../com.aspose.cad/image/#getpalette)() | Returns the color palette associated with this image. |
| [getSize](../../com.aspose.cad/image/#getsize)() | Returns the current drawing dimensions as a new `Size` value. |
| [getStrings](#getstrings)() | Returns all string values from image. |
| [getUnitTranslationCoefficient](#getunittranslationcoefficient)(UnitType) | Returns unit type convert coefficient |
| [getUnitType](../../com.aspose.cad/image/#getunittype)() | Returns current unit type. |
| [getUnitlessDefaultUnitType](../../com.aspose.cad/image/#getunitlessdefaultunittype)() | Assumed unit type when UnitType is set to Unitless |
| [getWatermarkGuardService](../../com.aspose.cad/image/#getwatermarkguardservice)() | Returns the watermark service associated with this drawing. |
| [getWidth](#getwidth)() | Returns the image width in points (72 points per inch). |
| [hashCode](#hashcode)() |  |
| [isCached](#iscached)() | Returns a value indicating whether object's data is cached currently and no data reading is required. |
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
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### cacheData() {#cachedata}

Caches the data and ensures no additional data loading will be performed from the underlying data stream.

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

### getHeight() {#getheight}

Returns the image height in points (72 points per inch).

```java
public int getHeight()
```

**Returns:** The image height in points (72 points per inch).

### getMaxPoint() {#getmaxpoint}

Returns the maximum point coordinate of drawing elements of all pages in points (72 points per inch).

```java
public final PointF getMaxPoint()
```

**Returns:** the maximum point coordinate of drawing elements of all pages in points (72 points per inch).

### getMinPoint() {#getminpoint}

Returns the minimum point coordinate of drawing elements of all pages in points (72 points per inch).

```java
public final PointF getMinPoint()
```

**Returns:** the minimum point coordinate of drawing elements of all pages in points (72 points per inch).

### getPages() {#getpages}

Returns the image pages.

```java
public final com.aspose.foundation.rendering.ApsPage[] getPages()
```

**Returns:** the image pages.

### getStrings() {#getstrings}

Returns all string values from image.

```java
public String[] getStrings()
```

**Returns:** The array with string values.

### getUnitTranslationCoefficient(UnitType) {#getunittranslationcoefficient}

Returns unit type convert coefficient

```java
public final float getUnitTranslationCoefficient(UnitType newUnitType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| newUnitType | UnitType |  |

**Returns:** conversion coefficient

### getWidth() {#getwidth}

Returns the image width in points (72 points per inch).

```java
public int getWidth()
```

**Returns:** The image width in points (72 points per inch).

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isCached() {#iscached}

Returns a value indicating whether object's data is cached currently and no data reading is required.

```java
public boolean isCached()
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
* namespace [com.aspose.cad.fileformats.postscript](../../com.aspose.cad.fileformats.postscript/)
* assembly [Aspose.CAD](../../)

