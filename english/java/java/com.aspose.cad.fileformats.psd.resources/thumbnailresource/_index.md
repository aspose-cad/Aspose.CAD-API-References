---
title: "ThumbnailResource Class"
linktitle: "ThumbnailResource"
articleTitle: "ThumbnailResource"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.psd.resources.ThumbnailResource class. The thumbnail resource block."
type: docs
weight: 50
url: "/java/com.aspose.cad.fileformats.psd.resources/thumbnailresource/"
keywords: "ThumbnailResource, com.aspose.cad.fileformats.psd.resources, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ThumbnailResource class

The thumbnail resource block.

```java
public class ThumbnailResource extends ResourceBlock
```

## Constructors

| Name | Description |
| --- | --- |
| [ThumbnailResource](#constructor)() | Initializes a new instance of the `ThumbnailResource` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBitsPixel](#getbitspixel)() | Returns the bits pixel. |
| [getClass](#getclass)() |  |
| [getDataSize](#getdatasize)() | Returns the resource data size in bytes. |
| [getHeight](#getheight)() | Returns the height of thumbnail in pixels. |
| [getID](../../com.aspose.cad.fileformats.psd/resourceblock/#getid)() | Returns the unique identifier for the resource. |
| [getJpegOptions](#getjpegoptions)() | Returns the JPEG options. Suitable when thumbnail resource is saved into JPEG file format only. This option has no effect when RAW format is defined. |
| [getMinimalVersion](#getminimalversion)() | Returns the minimal required psd version. |
| [getName](../../com.aspose.cad.fileformats.psd/resourceblock/#getname)() | Returns the resource name. Pascal string, padded to make the size even (a null name consists of two bytes of 0). |
| [getPlanesCount](#getplanescount)() | Returns the planes count. |
| [getSignature](../../com.aspose.cad.fileformats.psd/resourceblock/#getsignature)() | Returns the resource signature. Should be always '8BIM'. |
| [getSize](../../com.aspose.cad.fileformats.psd/resourceblock/#getsize)() | Returns the resource block size in bytes including its data. |
| [getSizeAfterCompression](#getsizeaftercompression)() | Returns the size after compression. Used for consistency check. |
| [getThumbnailArgb32Data](#getthumbnailargb32data)() | Returns the 32-bit ARGB thumbnail data. |
| [getThumbnailData](#getthumbnaildata)() | Returns the thumbnail data. |
| [getTotalSize](#gettotalsize)() | Returns the total data size. |
| [getWidth](#getwidth)() | Returns the width of thumbnail in pixels. |
| [getWidthBytes](#getwidthbytes)() | Returns the row width in bytes. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [save](../../com.aspose.cad.fileformats.psd/resourceblock/#save)(StreamContainer) | Saves the resource block to the specified stream. |
| [setBitsPixel](#setbitspixel)(short) | Sets the bits pixel. |
| [setHeight](#setheight)(int) | Sets the height of thumbnail in pixels. |
| [setID](../../com.aspose.cad.fileformats.psd/resourceblock/#setid)(short) | Sets the unique identifier for the resource. |
| [setJpegOptions](#setjpegoptions)(JpegOptions) | Sets the JPEG options. Suitable when thumbnail resource is saved into JPEG file format only. This option has no effect when RAW format is defined. |
| [setName](../../com.aspose.cad.fileformats.psd/resourceblock/#setname)(String) | Sets the resource name. Pascal string, padded to make the size even (a null name consists of two bytes of 0). |
| [setPlanesCount](#setplanescount)(short) | Sets the planes count. |
| [setThumbnailArgb32Data](#setthumbnailargb32data)(int[]) | Sets the 32-bit ARGB thumbnail data. |
| [setThumbnailData](#setthumbnaildata)(Color[]) | Sets the thumbnail data. |
| [setWidth](#setwidth)(int) | Sets the width of thumbnail in pixels. |
| [toString](#tostring)() |  |
| [validateValues](#validatevalues)() | Validates the resource values. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static [RESOUCE_BLOCK_SIGNATURE](../../com.aspose.cad.fileformats.psd/resourceblock/resouce_block_signature/) | The resource signature. |

### ThumbnailResource() {#constructor}

Initializes a new instance of the `ThumbnailResource` class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBitsPixel() {#getbitspixel}

Returns the bits pixel.

```java
public short getBitsPixel()
```

**Returns:** The thumbnail bits pixel.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDataSize() {#getdatasize}

Returns the resource data size in bytes.

```java
public int getDataSize()
```

**Returns:** The resource data size.

### getHeight() {#getheight}

Returns the height of thumbnail in pixels.

```java
public int getHeight()
```

**Returns:** The thumbnail height.

### getJpegOptions() {#getjpegoptions}

Returns the JPEG options. Suitable when thumbnail resource is saved into JPEG file format only. This option has no effect when RAW format is defined.

```java
public JpegOptions getJpegOptions()
```

**Returns:** The JPEG options.

### getMinimalVersion() {#getminimalversion}

Returns the minimal required psd version.

```java
public int getMinimalVersion()
```

**Returns:** The minimal psd version.

### getPlanesCount() {#getplanescount}

Returns the planes count.

```java
public short getPlanesCount()
```

**Returns:** The thumbnail planes count.

### getSizeAfterCompression() {#getsizeaftercompression}

Returns the size after compression. Used for consistency check.

```java
public int getSizeAfterCompression()
```

**Returns:** The size after compression.

### getThumbnailArgb32Data() {#getthumbnailargb32data}

Returns the 32-bit ARGB thumbnail data.

```java
public int[] getThumbnailArgb32Data()
```

**Returns:** The 32-bit ARGB thumbnail data.

### getThumbnailData() {#getthumbnaildata}

Returns the thumbnail data.

```java
public Color[] getThumbnailData()
```

**Returns:** The thumbnail data.

### getTotalSize() {#gettotalsize}

Returns the total data size.

```java
public int getTotalSize()
```

**Returns:** The total data size.

### getWidth() {#getwidth}

Returns the width of thumbnail in pixels.

```java
public int getWidth()
```

**Returns:** The thumbnail width.

### getWidthBytes() {#getwidthbytes}

Returns the row width in bytes.

```java
public int getWidthBytes()
```

**Returns:** The row width in bytes.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setBitsPixel(short) {#setbitspixel}

Sets the bits pixel.

```java
public void setBitsPixel(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The thumbnail bits pixel. |

### setHeight(int) {#setheight}

Sets the height of thumbnail in pixels.

```java
public void setHeight(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The thumbnail height. |

### setJpegOptions(JpegOptions) {#setjpegoptions}

Sets the JPEG options. Suitable when thumbnail resource is saved into JPEG file format only. This option has no effect when RAW format is defined.

```java
public void setJpegOptions(JpegOptions value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | JpegOptions | The JPEG options. |

### setPlanesCount(short) {#setplanescount}

Sets the planes count.

```java
public void setPlanesCount(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The thumbnail planes count. |

### setThumbnailArgb32Data(int[]) {#setthumbnailargb32data}

Sets the 32-bit ARGB thumbnail data.

```java
public void setThumbnailArgb32Data(int[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int[] | The 32-bit ARGB thumbnail data. |

### setThumbnailData(Color[]) {#setthumbnaildata}

Sets the thumbnail data.

```java
public void setThumbnailData(Color[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color[] | The thumbnail data. |

### setWidth(int) {#setwidth}

Sets the width of thumbnail in pixels.

```java
public void setWidth(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The thumbnail width. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### validateValues() {#validatevalues}

Validates the resource values.

```java
public void validateValues()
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

* class [ResourceBlock](../../com.aspose.cad.fileformats.psd/resourceblock/)
* namespace [com.aspose.cad.fileformats.psd.resources](../../com.aspose.cad.fileformats.psd.resources/)
* assembly [Aspose.CAD](../../)

