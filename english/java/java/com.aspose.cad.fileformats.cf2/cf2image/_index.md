---
title: "CF2Image Class"
linktitle: "CF2Image"
articleTitle: "CF2Image"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cf2.CF2Image class. CF2 image class."
type: docs
weight: 60
url: "/java/com.aspose.cad.fileformats.cf2/cf2image/"
keywords: "CF2Image, com.aspose.cad.fileformats.cf2, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CF2Image class

CF2 image class.

```java
public final class CF2Image extends Image
```

## Constructors

| Name | Description |
| --- | --- |
| [CF2Image](#constructor)() | Initializes a new instance of the `CF2Image` class |

## Methods

| Name | Description |
| --- | --- |
| [cacheData](#cachedata)() | Caches data |
| static [canLoad](../../com.aspose.cad/image/#canload)(String) | Determines whether image can be loaded from the specified file path. |
| static [canLoad](../../com.aspose.cad/image/#canload)(String, LoadOptions) | Determines whether an image can be loaded from the specified file path and optionally using the specified open options |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream) | Determines whether image can be loaded from the specified stream. |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream, LoadOptions) | Determines whether image can be loaded from the specified stream and optionally using the specified `loadOptions`. |
| [canSave](../../com.aspose.cad/image/#cansave)(ImageOptionsBase) | Determines whether this drawing can be exported with the supplied save options. |
| [close](../../com.aspose.cad/disposableobject/#close)() | Implements the Closable interface and can be used in the try-with-resources statement since JDK 1.7. This method simply call dispose method. |
| [dispose](../../com.aspose.cad/disposableobject/#dispose)() | Disposes the current instance. |
| [equals](#equals)(Object) |  |
| [getAnnotationService](../../com.aspose.cad/image/#getannotationservice)() | Returns the annotation service. |
| [getAuxSecton](#getauxsecton)() | Returns the aux secton. |
| [getBounds](../../com.aspose.cad/image/#getbounds)() | Returns the bounds of this drawing. The returned rectangle starts at the origin and uses the current [`image size`](../../com.aspose.cad/image/getsize/); calling this method also verifies that the image has not been disposed. |
| [getClass](#getclass)() |  |
| [getContainer](../../com.aspose.cad/image/#getcontainer)() | Returns the parent image that contains this image. A `null` value identifies a top-level drawing. Follow the container chain when an operation must be applied to the owning drawing: |
| [getCustomProperties](../../com.aspose.cad/image/#getcustomproperties)() | Returns format-specific custom properties exposed by an overriding image implementation. The base class does not provide custom properties. |
| [getDataStreamContainer](../../com.aspose.cad/datastreamsupporter/#getdatastreamcontainer)() | Returns the object's data stream. |
| [getDepth](../../com.aspose.cad/image/#getdepth)() | Returns the drawing depth reported by this image implementation. The base implementation returns `0`; format-specific subclasses may override it when depth is meaningful. |
| [getDisposed](../../com.aspose.cad/disposableobject/#getdisposed)() | Returns a value indicating whether this instance is disposed. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(String) | Returns the file format. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(InputStream) | Returns the file format. |
| [getHeight](#getheight)() | Returns the image height. |
| [getLineTypeColors](#getlinetypecolors)() | Colors of the line types. |
| [getLinesOutputDescribing](#getlinesoutputdescribing)() | Description of the line types output. |
| [getMainSecton](#getmainsecton)() | Returns the main secton. |
| [getMaxPoint](#getmaxpoint)() | Returns the max point. |
| [getMinPoint](#getminpoint)() | Returns the min point. |
| [getOrderOutputDescribing](#getorderoutputdescribing)() | Description of the order section output. |
| [getOrderSecton](#getordersecton)() | Returns the order secton. |
| [getPalette](../../com.aspose.cad/image/#getpalette)() | Returns the color palette associated with this image. |
| [getSize](../../com.aspose.cad/image/#getsize)() | Returns the current drawing dimensions as a new `Size` value. |
| [getStrings](#getstrings)() | Returns all string values from image. |
| [getSubSectons](#getsubsectons)() | Returns the sub sectons. |
| [getUnitType](../../com.aspose.cad/image/#getunittype)() | Returns current unit type. |
| [getUnitlessDefaultUnitType](../../com.aspose.cad/image/#getunitlessdefaultunittype)() | Assumed unit type when UnitType is set to Unitless |
| [getWatermarkGuardService](../../com.aspose.cad/image/#getwatermarkguardservice)() | Returns the watermark service associated with this drawing. |
| [getWidth](#getwidth)() | Returns the image width. |
| [hashCode](#hashcode)() |  |
| [isCached](#iscached)() | Returns is image cached. |
| static [load](../../com.aspose.cad/image/#load)(String, LoadOptions) | Loads a drawing from a file using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(String) | Loads a drawing from a file using default `LoadOptions`. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, LoadOptions) | Loads a drawing from an input stream using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, String, LoadOptions) | Loads a drawing from a stream and uses `fileName` as the format hint. This overload is useful when the stream itself has no file-system name. |
| static [load](../../com.aspose.cad/image/#load)(InputStream) | Loads a drawing from an input stream using default `LoadOptions`. |
| [loadMessageFile](#loadmessagefile)(String) | Loads a message file from the specified path. |
| [loadMessageFile](#loadmessagefile_1)(InputStream) | Loads a message file from the specified stream. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [save](../../com.aspose.cad/image/#save)() | Saves the image data to the underlying stream. |
| [save](../../com.aspose.cad/image/#save)(String, ImageOptionsBase) | Exports this drawing to a file using the specified format options. The concrete [`ImageOptionsBase`](../../com.aspose.cad.imageoptions/imageoptionsbase/) implementation selects the target format. |
| [save](../../com.aspose.cad/image/#save)(OutputStream, ImageOptionsBase) | Exports this drawing to an output stream using the specified format options. The method writes synchronously and does not close the caller-owned stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(OutputStream) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(RandomAccessFile) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String) | Saves the object's data to the specified file location. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String, boolean) | Saves the object's data to the specified file location. |
| [setLinesOutputDescribing](#setlinesoutputdescribing)(CF2LinesOutputDescribing) | Description of the line types output |
| [setOrderOutputDescribing](#setorderoutputdescribing)(CF2OrderOutputDescribing) | Description of the order section output |
| [setPalette](../../com.aspose.cad/image/#setpalette)(IColorPalette) | Replaces the color palette associated with this image. Palette change notifications are raised before and after the value is replaced; assigning the current instance has no effect. |
| [toString](#tostring)() |  |
| [updateSize](#updatesize)() | Update size |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CF2Image() {#constructor}

Initializes a new instance of the [`CF2Image`](../cf2image/) class

### cacheData() {#cachedata}

Caches data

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

### getAuxSecton() {#getauxsecton}

Returns the aux secton.

```java
public final CF2Aux getAuxSecton()
```

**Returns:** The aux section.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getHeight() {#getheight}

Returns the image height.

```java
public int getHeight()
```

**Returns:** The image height.

### getLineTypeColors() {#getlinetypecolors}

Colors of the line types.

```java
public final com.aspose.ms.System.Collections.Generic.Dictionary<Integer,com.aspose.foundation.drawing.DrColor> getLineTypeColors()
```

**Returns:** The colors of the line types.

### getLinesOutputDescribing() {#getlinesoutputdescribing}

Description of the line types output.

```java
public final CF2LinesOutputDescribing getLinesOutputDescribing()
```

**Returns:** description of the line types output.

### getMainSecton() {#getmainsecton}

Returns the main secton.

```java
public final CF2Main getMainSecton()
```

**Returns:** The main section.

### getMaxPoint() {#getmaxpoint}

Returns the max point.

```java
public Cad3DPoint getMaxPoint()
```

**Returns:** the max point.

### getMinPoint() {#getminpoint}

Returns the min point.

```java
public Cad3DPoint getMinPoint()
```

**Returns:** the min point.

### getOrderOutputDescribing() {#getorderoutputdescribing}

Description of the order section output.

```java
public final CF2OrderOutputDescribing getOrderOutputDescribing()
```

**Returns:** description of the order section output.

### getOrderSecton() {#getordersecton}

Returns the order secton.

```java
public final CF2Order getOrderSecton()
```

**Returns:** The order section.

### getStrings() {#getstrings}

Returns all string values from image.

```java
public String[] getStrings()
```

**Returns:** The array with string values.

### getSubSectons() {#getsubsectons}

Returns the sub sectons.

```java
public final List<CF2Sub> getSubSectons()
```

**Returns:** The sub sections.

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

Returns is image cached.

```java
public boolean isCached()
```

**Returns:** is image cached.

### loadMessageFile(String) {#loadmessagefile}

Loads a message file from the specified path.

```java
public final void loadMessageFile(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The file path of the message file. |

### loadMessageFile(InputStream) {#loadmessagefile_1}

Loads a message file from the specified stream.

```java
public final void loadMessageFile(InputStream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | The stream of the message file. |

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setLinesOutputDescribing(CF2LinesOutputDescribing) {#setlinesoutputdescribing}

Description of the line types output

```java
public final void setLinesOutputDescribing(CF2LinesOutputDescribing value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CF2LinesOutputDescribing | The value to set. |

### setOrderOutputDescribing(CF2OrderOutputDescribing) {#setorderoutputdescribing}

Description of the order section output

```java
public final void setOrderOutputDescribing(CF2OrderOutputDescribing value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CF2OrderOutputDescribing | The value to set. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### updateSize() {#updatesize}

Update size

```java
public final void updateSize()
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
* namespace [com.aspose.cad.fileformats.cf2](../../com.aspose.cad.fileformats.cf2/)
* assembly [Aspose.CAD](../../)

