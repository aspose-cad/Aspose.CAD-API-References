---
title: "TiffUnknownType Class"
linktitle: "TiffUnknownType"
articleTitle: "TiffUnknownType"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.tiff.tifftagtypes.TiffUnknownType class. The unknown tiff type. In case the tiff tag cannot be recognized this type is instantinat..."
type: docs
weight: 160
url: "/java/com.aspose.cad.fileformats.tiff.tifftagtypes/tiffunknowntype/"
keywords: "TiffUnknownType, com.aspose.cad.fileformats.tiff.tifftagtypes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TiffUnknownType class

The unknown tiff type. In case the tiff tag cannot be recognized this type is instantinated.

Note the `TiffUnknownType` is not serialized back to stream.

```java
public final class TiffUnknownType extends TiffDataType
```

## Constructors

| Name | Description |
| --- | --- |
| [TiffUnknownType](#constructor)(TiffStreamReader, int, int, long, long) | Initializes a new instance of the `TiffUnknownType` class. |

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
| [getId](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#getid)() | Returns tag id integer representation. |
| [getOffsetOrValue](#getoffsetorvalue)() | Returns the offset value for an additional data or value itself in case count is 1. |
| [getStream](#getstream)() | Returns the stream to read additional data from. |
| [getTagId](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#gettagid)() | Returns the tag id. |
| [getTagType](#gettagtype)() | Returns the tag type. |
| [getValue](#getvalue)() | Returns the value this data type contains. |
| [hashCode](#hashcode)() |  |
| [isValid](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#isvalid)() | Returns a value indicating whether tag data is valid. The valid tag contains data which may be preserved. The invalid tag cannot be stored. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [readTag](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#readtag)(TiffStreamReader, long) | Reads the tag data. |
| [setValue](#setvalue)(Object) | Sets the value this data type contains. |
| [toString](#tostring)() | Returns a `java.lang.String` that represents this instance. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAdditionalData](#writeadditionaldata)(TiffStreamWriter) | Writes the additional tag data. |
| [writeTag](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#writetag)(TiffStreamWriter, long) | Writes the tag data. |

### TiffUnknownType(TiffStreamReader, int, int, long, long) {#constructor}

Initializes a new instance of the `TiffUnknownType` class.

| Parameter | Type | Description |
| --- | --- | --- |
| stream | TiffStreamReader | The stream to read from. |
| tagType | int | Type of the tag. |
| tagId | int | The tag id. |
| count | long | The count value. |
| offsetOrValue | long | The offset or value. |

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

The count of elements.

```java
public long getCount()
```

**Returns:** the count of elements.

### getDataSize() {#getdatasize}

Returns the additional data size in bytes (in case the 12 bytes is not enough to fit the tag data).

```java
public long getDataSize()
```

**Returns:** the additional data size in bytes (in case the 12 bytes is not enough to fit the tag data). The additional data size in bytes.

| Exception | Condition |
| --- | --- |
| NotImplementedException | The additional data size in bytes. |

### getOffsetOrValue() {#getoffsetorvalue}

Returns the offset value for an additional data or value itself in case count is 1.

The offset or value.

```java
public long getOffsetOrValue()
```

**Returns:** the offset value for an additional data or value itself in case count is 1. The offset or value.

### getStream() {#getstream}

Returns the stream to read additional data from.

The stream to read data from.

```java
public TiffStreamReader getStream()
```

**Returns:** the stream to read additional data from. The stream to read data from.

### getTagType() {#gettagtype}

Returns the tag type.

The tag type.

```java
public int getTagType()
```

**Returns:** the tag type.

### getValue() {#getvalue}

Returns the value this data type contains.

```java
public Object getValue()
```

**Returns:** the value this data type contains. The value.

| Exception | Condition |
| --- | --- |
| NotImplementedException | The value. |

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

### setValue(Object) {#setvalue}

Sets the value this data type contains.

```java
public void setValue(Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object | the value this data type contains. The value. |

| Exception | Condition |
| --- | --- |
| NotImplementedException | The value. |

### toString() {#tostring}

Returns a `java.lang.String` that represents this instance.

```java
public String toString()
```

**Returns:** A `java.lang.String` that represents this instance.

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

### writeAdditionalData(TiffStreamWriter) {#writeadditionaldata}

Writes the additional tag data.

```java
public long writeAdditionalData(TiffStreamWriter dataStream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dataStream | TiffStreamWriter | The data stream. |

**Returns:** The actual bytes written.

### See Also

* class [TiffDataType](../../com.aspose.cad.fileformats.tiff/tiffdatatype/)
* namespace [com.aspose.cad.fileformats.tiff.tifftagtypes](../../com.aspose.cad.fileformats.tiff.tifftagtypes/)
* assembly [Aspose.CAD](../../)

