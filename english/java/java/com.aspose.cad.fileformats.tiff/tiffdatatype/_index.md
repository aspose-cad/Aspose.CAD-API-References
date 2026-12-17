---
title: "TiffDataType Class"
linktitle: "TiffDataType"
articleTitle: "TiffDataType"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.tiff.TiffDataType class. The tiff data type."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.tiff/tiffdatatype/"
keywords: "TiffDataType, com.aspose.cad.fileformats.tiff, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TiffDataType class

The tiff data type.

```java
public abstract class TiffDataType implements Comparable<TiffDataType>
```

## Methods

| Name | Description |
| --- | --- |
| [compareTo](#compareto)(TiffDataType) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| [deepClone](#deepclone)() | Performs a deep clone of this instance. |
| [equals](#equals)(Object) |  |
| [getAlignedDataSize](#getaligneddatasize)() | Returns the additional data size in bytes (in case the 12 bytes is not enough to fit the tag data). |
| [getAlignedDataSize](#getaligneddatasize_1)(byte) | Returns the data size aligned in 4-byte (int) or 8-byte (long) boundary. |
| [getClass](#getclass)() |  |
| abstract [getCount](#getcount)() | Returns the count of elements. |
| abstract [getDataSize](#getdatasize)() | Returns the additional data size in bytes (in case the 12 bytes is not enough to fit the tag data). |
| [getId](#getid)() | Returns tag id integer representation. |
| [getTagId](#gettagid)() | Returns the tag id. |
| abstract [getTagType](#gettagtype)() | Returns the tag type. |
| abstract [getValue](#getvalue)() | Returns the value this data type contains. |
| [hashCode](#hashcode)() |  |
| [isValid](#isvalid)() | Returns a value indicating whether tag data is valid. The valid tag contains data which may be preserved. The invalid tag cannot be stored. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [readTag](#readtag)(TiffStreamReader, long) | Reads the tag data. |
| abstract [setValue](#setvalue)(Object) | Sets the value this data type contains. |
| [toString](#tostring)() | Returns a `java.lang.String` that represents this instance. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| abstract [writeAdditionalData](#writeadditionaldata)(TiffStreamWriter) | Writes the additional tag data. |
| [writeTag](#writetag)(TiffStreamWriter, long) | Writes the tag data. |

### compareTo(TiffDataType) {#compareto}

Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.

```java
public int compareTo(TiffDataType obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | TiffDataType | An object to compare with this instance. |

**Returns:** A 32-bit signed integer that indicates the relative order of the objects being compared. The return value has these meanings:
Value
Meaning
Less than zero
This instance is less than `obj`.
Zero
This instance is equal to `obj`.
Greater than zero
This instance is greater than `obj`.

| Exception | Condition |
| --- | --- |
| [TiffImageException](../../../com.aspose.cad.cadexceptions.imageformats/tiffimageexception/) | Expected TiffDataType type. |

### deepClone() {#deepclone}

Performs a deep clone of this instance.

```java
public TiffDataType deepClone()
```

**Returns:** A deep clone of the current instance.

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### getAlignedDataSize() {#getaligneddatasize}

Returns the additional data size in bytes (in case the 12 bytes is not enough to fit the tag data).

```java
public long getAlignedDataSize()
```

**Returns:** The additional data size in bytes.

This is the data bytes count aligned to word boundary.

### getAlignedDataSize(byte) {#getaligneddatasize_1}

Returns the data size aligned in 4-byte (int) or 8-byte (long) boundary.

```java
public final long getAlignedDataSize(byte sizeOfTagValue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sizeOfTagValue | byte | Size of tag value. |

**Returns:** The aligned data size in bytes.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCount() {#getcount}

Returns the count of elements.

```java
public abstract long getCount()
```

**Returns:** The count of elements.

### getDataSize() {#getdatasize}

Returns the additional data size in bytes (in case the 12 bytes is not enough to fit the tag data).

```java
public abstract long getDataSize()
```

**Returns:** The additional data size in bytes.

This is exact bytes count.

### getId() {#getid}

Returns tag id integer representation.

```java
public int getId()
```

**Returns:** The tag id integer representation

### getTagId() {#gettagid}

Returns the tag id.

```java
public int getTagId()
```

**Returns:** The tag id.

### getTagType() {#gettagtype}

Returns the tag type.

```java
public abstract int getTagType()
```

**Returns:** The tag type.

### getValue() {#getvalue}

Returns the value this data type contains.

```java
public abstract Object getValue()
```

**Returns:** The value.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isValid() {#isvalid}

Returns a value indicating whether tag data is valid. The valid tag contains data which may be preserved. The invalid tag cannot be stored.

```java
public boolean isValid()
```

**Returns:** `true` if tag data is valid; otherwise, `false`.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### readTag(TiffStreamReader, long) {#readtag}

Reads the tag data.

```java
public static TiffDataType readTag(TiffStreamReader dataStream, long position)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dataStream | TiffStreamReader | The data stream. |
| position | long | The tag position. |

**Returns:** The read tag.

| Exception | Condition |
| --- | --- |
| ArgumentNullException | dataStream |

### setValue(Object) {#setvalue}

Sets the value this data type contains.

```java
public abstract void setValue(Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object | The value. |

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
public abstract long writeAdditionalData(TiffStreamWriter dataStream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dataStream | TiffStreamWriter | The data stream. |

**Returns:** The actual bytes written.

### writeTag(TiffStreamWriter, long) {#writetag}

Writes the tag data.

```java
public void writeTag(TiffStreamWriter dataStream, long additionalDataOffset)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dataStream | TiffStreamWriter | The data stream. |
| additionalDataOffset | long | The offset to write additional data to. |

| Exception | Condition |
| --- | --- |
| [ImageSaveException](../../../com.aspose.cad.cadexceptions/imagesaveexception/) | Unable to Write values for + this.TagType + Message : + exception.Message |

### See Also

* namespace [com.aspose.cad.fileformats.tiff](../../com.aspose.cad.fileformats.tiff/)
* assembly [Aspose.CAD](../../)

