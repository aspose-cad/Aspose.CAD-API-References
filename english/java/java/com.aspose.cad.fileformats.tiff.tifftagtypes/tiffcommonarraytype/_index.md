---
title: "TiffCommonArrayType Class"
linktitle: "TiffCommonArrayType"
articleTitle: "TiffCommonArrayType"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.tiff.tifftagtypes.TiffCommonArrayType class. The tiff common array type."
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.tiff.tifftagtypes/tiffcommonarraytype/"
keywords: "TiffCommonArrayType, com.aspose.cad.fileformats.tiff.tifftagtypes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TiffCommonArrayType class

The tiff common array type.

```java
public abstract class TiffCommonArrayType extends TiffDataType
```

## Methods

| Name | Description |
| --- | --- |
| [compareTo](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#compareto)(TiffDataType) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| [deepClone](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#deepclone)() | Performs a deep clone of this instance. |
| [equals](#equals)(Object) |  |
| [getAlignedDataSize](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#getaligneddatasize)() | Returns the additional data size in bytes (in case the 12 bytes is not enough to fit the tag data). |
| [getAlignedDataSize](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#getaligneddatasize)(byte) | Returns the data size aligned in 4-byte (int) or 8-byte (long) boundary. |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() | Returns the count of elements. |
| [getDataSize](#getdatasize)() | Returns the additional data size in bytes (in case the 12 bytes is not enough to fit the tag data). |
| abstract [getElementSize](#getelementsize)() | Returns the element size in bytes. |
| [getId](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#getid)() | Returns tag id integer representation. |
| [getTagId](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#gettagid)() | Returns the tag id. |
| abstract [getTagType](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#gettagtype)() | Returns the tag type. |
| abstract [getValue](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#getvalue)() | Returns the value this data type contains. |
| abstract [getValuesContainer](#getvaluescontainer)() | Returns the values container. |
| [hashCode](#hashcode)() |  |
| [isValid](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#isvalid)() | Returns a value indicating whether tag data is valid. The valid tag contains data which may be preserved. The invalid tag cannot be stored. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [readTag](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#readtag)(TiffStreamReader, long) | Reads the tag data. |
| abstract [setValue](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#setvalue)(Object) | Sets the value this data type contains. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| abstract [writeAdditionalData](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#writeadditionaldata)(TiffStreamWriter) | Writes the additional tag data. |
| [writeTag](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#writetag)(TiffStreamWriter, long) | Writes the tag data. |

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

### getCount() {#getcount}

Returns the count of elements.

```java
public final long getCount()
```

**Returns:** The count of elements.

### getDataSize() {#getdatasize}

Returns the additional data size in bytes (in case the 12 bytes is not enough to fit the tag data).

```java
public final long getDataSize()
```

**Returns:** The additional data size in bytes.

### getElementSize() {#getelementsize}

Returns the element size in bytes.

```java
public abstract long getElementSize()
```

**Returns:** The element size in bytes.

### getValuesContainer() {#getvaluescontainer}

Returns the values container.

```java
public abstract com.aspose.ms.System.Array getValuesContainer()
```

**Returns:** The values container.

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

* class [TiffDataType](../../com.aspose.cad.fileformats.tiff/tiffdatatype/)
* namespace [com.aspose.cad.fileformats.tiff.tifftagtypes](../../com.aspose.cad.fileformats.tiff.tifftagtypes/)
* assembly [Aspose.CAD](../../)

