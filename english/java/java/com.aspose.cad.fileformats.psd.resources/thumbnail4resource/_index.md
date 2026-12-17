---
title: "Thumbnail4Resource Class"
linktitle: "Thumbnail4Resource"
articleTitle: "Thumbnail4Resource"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.psd.resources.Thumbnail4Resource class. Represents the thumbnail resource for psd 4.0."
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.psd.resources/thumbnail4resource/"
keywords: "Thumbnail4Resource, com.aspose.cad.fileformats.psd.resources, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Thumbnail4Resource class

Represents the thumbnail resource for psd 4.0.

```java
public final class Thumbnail4Resource extends ThumbnailResource
```

## Constructors

| Name | Description |
| --- | --- |
| [Thumbnail4Resource](#constructor)() | Initializes a new instance of the `Thumbnail4Resource` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBitsPixel](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#getbitspixel)() | Returns the bits pixel. |
| [getClass](#getclass)() |  |
| [getDataSize](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#getdatasize)() | Returns the resource data size in bytes. |
| [getHeight](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#getheight)() | Returns the height of thumbnail in pixels. |
| [getID](../../com.aspose.cad.fileformats.psd/resourceblock/#getid)() | Returns the unique identifier for the resource. |
| [getJpegOptions](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#getjpegoptions)() | Returns the JPEG options. Suitable when thumbnail resource is saved into JPEG file format only. This option has no effect when RAW format is defined. |
| [getMinimalVersion](#getminimalversion)() | Returns the minimal required psd version. |
| [getName](../../com.aspose.cad.fileformats.psd/resourceblock/#getname)() | Returns the resource name. Pascal string, padded to make the size even (a null name consists of two bytes of 0). |
| [getPlanesCount](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#getplanescount)() | Returns the planes count. |
| [getSignature](../../com.aspose.cad.fileformats.psd/resourceblock/#getsignature)() | Returns the resource signature. Should be always '8BIM'. |
| [getSize](../../com.aspose.cad.fileformats.psd/resourceblock/#getsize)() | Returns the resource block size in bytes including its data. |
| [getSizeAfterCompression](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#getsizeaftercompression)() | Returns the size after compression. Used for consistency check. |
| [getThumbnailArgb32Data](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#getthumbnailargb32data)() | Returns the 32-bit ARGB thumbnail data. |
| [getThumbnailData](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#getthumbnaildata)() | Returns the thumbnail data. |
| [getTotalSize](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#gettotalsize)() | Returns the total data size. |
| [getWidth](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#getwidth)() | Returns the width of thumbnail in pixels. |
| [getWidthBytes](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#getwidthbytes)() | Returns the row width in bytes. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [save](../../com.aspose.cad.fileformats.psd/resourceblock/#save)(StreamContainer) | Saves the resource block to the specified stream. |
| [setBitsPixel](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#setbitspixel)(short) | Sets the bits pixel. |
| [setHeight](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#setheight)(int) | Sets the height of thumbnail in pixels. |
| [setID](../../com.aspose.cad.fileformats.psd/resourceblock/#setid)(short) | Sets the unique identifier for the resource. |
| [setJpegOptions](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#setjpegoptions)(JpegOptions) | Sets the JPEG options. Suitable when thumbnail resource is saved into JPEG file format only. This option has no effect when RAW format is defined. |
| [setName](../../com.aspose.cad.fileformats.psd/resourceblock/#setname)(String) | Sets the resource name. Pascal string, padded to make the size even (a null name consists of two bytes of 0). |
| [setPlanesCount](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#setplanescount)(short) | Sets the planes count. |
| [setThumbnailArgb32Data](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#setthumbnailargb32data)(int[]) | Sets the 32-bit ARGB thumbnail data. |
| [setThumbnailData](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#setthumbnaildata)(Color[]) | Sets the thumbnail data. |
| [setWidth](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#setwidth)(int) | Sets the width of thumbnail in pixels. |
| [toString](#tostring)() |  |
| [validateValues](../../com.aspose.cad.fileformats.psd.resources/thumbnailresource/#validatevalues)() | Validates the resource values. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static [RESOUCE_BLOCK_SIGNATURE](../../com.aspose.cad.fileformats.psd/resourceblock/resouce_block_signature/) | The resource signature. |

### Thumbnail4Resource() {#constructor}

Initializes a new instance of the `Thumbnail4Resource` class.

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

### getMinimalVersion() {#getminimalversion}

Returns the minimal required psd version.

```java
public int getMinimalVersion()
```

**Returns:** The minimal psd version.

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

* class [ThumbnailResource](../thumbnailresource/)
* namespace [com.aspose.cad.fileformats.psd.resources](../../com.aspose.cad.fileformats.psd.resources/)
* assembly [Aspose.CAD](../../)

