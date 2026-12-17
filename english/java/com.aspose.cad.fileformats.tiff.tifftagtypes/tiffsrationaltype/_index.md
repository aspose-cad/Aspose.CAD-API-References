---
title: "TiffSRationalType Class"
linktitle: "TiffSRationalType"
articleTitle: "TiffSRationalType"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.tiff.tifftagtypes.TiffSRationalType class. The tiff signed rational type."
type: docs
weight: 120
url: "/java/com.aspose.cad.fileformats.tiff.tifftagtypes/tiffsrationaltype/"
keywords: "TiffSRationalType, com.aspose.cad.fileformats.tiff.tifftagtypes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TiffSRationalType class

The tiff signed rational type.

```java
public final class TiffSRationalType extends TiffCommonArrayType
```

## Constructors

| Name | Description |
| --- | --- |
| [TiffSRationalType](#constructor)(int) | Initializes a new instance of the `TiffSRationalType` class. |

## Methods

| Name | Description |
| --- | --- |
| [compareTo](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#compareto)(TiffDataType) | Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object. |
| [deepClone](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#deepclone)() | Performs a deep clone of this instance. |
| [equals](#equals)(Object) |  |
| [getAlignedDataSize](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#getaligneddatasize)() | Returns the additional data size in bytes (in case the 12 bytes is not enough to fit the tag data). |
| [getAlignedDataSize](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#getaligneddatasize)(byte) | Returns the data size aligned in 4-byte (int) or 8-byte (long) boundary. |
| [getClass](#getclass)() |  |
| [getCount](../../com.aspose.cad.fileformats.tiff.tifftagtypes/tiffcommonarraytype/#getcount)() | Returns the count of elements. |
| [getDataSize](../../com.aspose.cad.fileformats.tiff.tifftagtypes/tiffcommonarraytype/#getdatasize)() | Returns the additional data size in bytes (in case the 12 bytes is not enough to fit the tag data). |
| [getElementSize](#getelementsize)() | Returns the element size in bytes. |
| [getId](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#getid)() | Returns tag id integer representation. |
| [getTagId](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#gettagid)() | Returns the tag id. |
| [getTagType](#gettagtype)() | Returns the tag type. |
| [getValue](#getvalue)() | Returns the value this data type contains. |
| [getValues](#getvalues)() | Returns the values. |
| [getValuesContainer](#getvaluescontainer)() | Returns the values container. |
| [hashCode](#hashcode)() |  |
| [isValid](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#isvalid)() | Returns a value indicating whether tag data is valid. The valid tag contains data which may be preserved. The invalid tag cannot be stored. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [readTag](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#readtag)(TiffStreamReader, long) | Reads the tag data. |
| [setValue](#setvalue)(Object) | Sets the value this data type contains. |
| [setValues](#setvalues)(TiffSRational[]) | Sets the values. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAdditionalData](#writeadditionaldata)(TiffStreamWriter) | Writes the additional tag data. |
| [writeTag](../../com.aspose.cad.fileformats.tiff/tiffdatatype/#writetag)(TiffStreamWriter, long) | Writes the tag data. |

### TiffSRationalType(int) {#constructor}

Initializes a new instance of the `TiffSRationalType` class.

| Parameter | Type | Description |
| --- | --- | --- |
| tagId | int | The tag id. |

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

### getElementSize() {#getelementsize}

Returns the element size in bytes.

The element size in bytes.

```java
public long getElementSize()
```

**Returns:** the element size in bytes.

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
| ArgumentException | Only TiffSRational array is supported. |

### getValues() {#getvalues}

Returns the values.

The values.

```java
public TiffSRational[] getValues()
```

**Returns:** the values.

### getValuesContainer() {#getvaluescontainer}

Returns the values container.

The values container.

```java
public com.aspose.ms.System.Array getValuesContainer()
```

**Returns:** the values container.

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
| ArgumentException | Only TiffSRational array is supported. |

### setValues(TiffSRational[]) {#setvalues}

Sets the values.

The values.

```java
public void setValues(TiffSRational[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TiffSRational[] | the values. |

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

* class [TiffCommonArrayType](../tiffcommonarraytype/)
* namespace [com.aspose.cad.fileformats.tiff.tifftagtypes](../../com.aspose.cad.fileformats.tiff.tifftagtypes/)
* assembly [Aspose.CAD](../../)

