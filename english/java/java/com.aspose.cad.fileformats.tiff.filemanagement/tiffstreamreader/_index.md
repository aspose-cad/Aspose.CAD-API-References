---
title: "TiffStreamReader Class"
linktitle: "TiffStreamReader"
articleTitle: "TiffStreamReader"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.tiff.filemanagement.TiffStreamReader class. The tiff stream for handling little endian tiff file format."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.tiff.filemanagement/tiffstreamreader/"
keywords: "TiffStreamReader, com.aspose.cad.fileformats.tiff.filemanagement, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TiffStreamReader class

The tiff stream for handling little endian tiff file format.

```java
public class TiffStreamReader extends TiffStreamSeeker
```

## Constructors

| Name | Description |
| --- | --- |
| [TiffStreamReader](#constructor)(byte[]) | Initializes a new instance of the `TiffStreamReader` class. |
| [TiffStreamReader](#constructor_1)(byte[], int) | Initializes a new instance of the `TiffStreamReader` class. |
| [TiffStreamReader](#constructor_2)(byte[], int, int) | Initializes a new instance of the `TiffStreamReader` class. |
| [TiffStreamReader](#constructor_3)(StreamContainer) | Initializes a new instance of the `TiffStreamReader` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getLength](#getlength)() | Returns the reader length. |
| [getThrowExceptions](#getthrowexceptions)() | Returns a value indicating whether exceptions are thrown on incorrect data processing (reading or writing to stream). |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readBytes](#readbytes)(byte[], int, long, long) | Reads an array of byte values from the stream. |
| [readBytes](#readbytes_1)(long, long) | Reads an array of unsigned byte values from the stream. |
| [readDouble](#readdouble)(long) | Read a single double value from the stream. |
| [readDoubleArray](#readdoublearray)(long, long) | Reads an array of double values from the stream. |
| [readFloat](#readfloat)(long) | Read a single float value from the stream. |
| [readFloatArray](#readfloatarray)(long, long) | Reads an array of float values from the stream. |
| [readRational](#readrational)(long) | Read a single rational number value from the stream. |
| [readRationalArray](#readrationalarray)(long, long) | Reads an array of rational values from the stream. |
| [readSByte](#readsbyte)(long) | Reads signed byte data from the stream. |
| [readSByteArray](#readsbytearray)(long, long) | Reads an array of signed byte values from the stream. |
| [readSLong](#readslong)(long) | Read signed integer value from the stream. |
| [readSLongArray](#readslongarray)(long, long) | Reads an array of signed integer values from the stream. |
| [readSRational](#readsrational)(long) | Read a single signed rational number value from the stream. |
| [readSRationalArray](#readsrationalarray)(long, long) | Reads an array of signed rational values from the stream. |
| [readSShort](#readsshort)(long) | Read signed short value from the stream. |
| [readSShortArray](#readsshortarray)(long, long) | Reads an array of signed short values from the stream. |
| [readUInt](#readuint)(long) | Read unsigned integer value from the stream. |
| [readUIntArray](#readuintarray)(long, long) | Reads an array of unsigned integer values from the stream. |
| [readULong](#readulong)(long) | Read unsigned integer value from the stream. |
| [readULongArray](#readulongarray)(long, long) | Reads an array of unsigned integer values from the stream. |
| [readUShort](#readushort)(long) | Read unsigned short value from the stream. |
| [readUShortArray](#readushortarray)(long, long) | Reads an array of unsigned integer values from the stream. |
| [setThrowExceptions](#setthrowexceptions)(boolean) | Sets a value indicating whether exceptions are thrown on incorrect data processing (reading or writing to stream). |
| [toStreamContainer](#tostreamcontainer)(long) | Converts the underlying data to the stream container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### TiffStreamReader(byte[]) {#constructor}

Initializes a new instance of the `TiffStreamReader` class.

| Parameter | Type | Description |
| --- | --- | --- |
| data | byte[] | The byte array data. |

### TiffStreamReader(byte[], int) {#constructor_1}

Initializes a new instance of the `TiffStreamReader` class.

| Parameter | Type | Description |
| --- | --- | --- |
| data | byte[] | The byte array data. |
| startIndex | int | The start index into `data`. |

### TiffStreamReader(byte[], int, int) {#constructor_2}

Initializes a new instance of the `TiffStreamReader` class.

| Parameter | Type | Description |
| --- | --- | --- |
| data | byte[] | The byte array data. |
| startIndex | int | The start index into `data`. |
| dataLength | int | Length of the data. |

### TiffStreamReader(StreamContainer) {#constructor_3}

Initializes a new instance of the `TiffStreamReader` class.

| Parameter | Type | Description |
| --- | --- | --- |
| streamContainer | StreamContainer | The stream container. |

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

### getLength() {#getlength}

Returns the reader length.

The reader length.

```java
public long getLength()
```

**Returns:** the reader length.

### getThrowExceptions() {#getthrowexceptions}

Returns a value indicating whether exceptions are thrown on incorrect data processing (reading or writing to stream).

`true` if exceptions are thrown on incorrect data processing; otherwise, the error conditions are silently ignored.

```java
public boolean getThrowExceptions()
```

**Returns:** a value indicating whether exceptions are thrown on incorrect data processing (reading or writing to stream). `true` if exceptions are thrown on incorrect data processing; otherwise, the error conditions are silently ignored.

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

### readBytes(byte[], int, long, long) {#readbytes}

Reads an array of byte values from the stream.

```java
public long readBytes(byte[] array, int arrayIndex, long position, long count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | byte[] | The array to fill. |
| arrayIndex | int | The array index to start putting values to. |
| position | long | The stream position to read from. |
| count | long | The elements count to read. |

**Returns:** The array of byte values.

### readBytes(long, long) {#readbytes_1}

Reads an array of unsigned byte values from the stream.

```java
public byte[] readBytes(long position, long count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |
| count | long | The elements count. |

**Returns:** The array of unsigned byte values.

### readDouble(long) {#readdouble}

Read a single double value from the stream.

```java
public double readDouble(long position)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |

**Returns:** The single double value.

### readDoubleArray(long, long) {#readdoublearray}

Reads an array of double values from the stream.

```java
public double[] readDoubleArray(long position, long count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |
| count | long | The elements count. |

**Returns:** The array of double values.

### readFloat(long) {#readfloat}

Read a single float value from the stream.

```java
public float readFloat(long position)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |

**Returns:** The single float value.

### readFloatArray(long, long) {#readfloatarray}

Reads an array of float values from the stream.

```java
public float[] readFloatArray(long position, long count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |
| count | long | The elements count. |

**Returns:** The array of float values.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | count;Expected a positive number. |

### readRational(long) {#readrational}

Read a single rational number value from the stream.

```java
public TiffRational readRational(long position)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |

**Returns:** The rational number.

### readRationalArray(long, long) {#readrationalarray}

Reads an array of rational values from the stream.

```java
public TiffRational[] readRationalArray(long position, long count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |
| count | long | The elements count. |

**Returns:** The array of rational values.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | count;Expected a positive number. |

### readSByte(long) {#readsbyte}

Reads signed byte data from the stream.

```java
public byte readSByte(long position)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |

**Returns:** The signed byte value.

### readSByteArray(long, long) {#readsbytearray}

Reads an array of signed byte values from the stream.

```java
public byte[] readSByteArray(long position, long count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |
| count | long | The elements count. |

**Returns:** The array of signed byte values.

### readSLong(long) {#readslong}

Read signed integer value from the stream.

```java
public int readSLong(long position)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |

**Returns:** A signed integer value.

### readSLongArray(long, long) {#readslongarray}

Reads an array of signed integer values from the stream.

```java
public int[] readSLongArray(long position, long count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |
| count | long | The elements count. |

**Returns:** The array of signed integer values.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | count;Total bytes count is negative. + count + x4= + totalBytes |

### readSRational(long) {#readsrational}

Read a single signed rational number value from the stream.

```java
public TiffSRational readSRational(long position)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |

**Returns:** The signed rational number.

### readSRationalArray(long, long) {#readsrationalarray}

Reads an array of signed rational values from the stream.

```java
public TiffSRational[] readSRationalArray(long position, long count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |
| count | long | The elements count. |

**Returns:** The array of signed rational values.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | count;Expected a positive number. |

### readSShort(long) {#readsshort}

Read signed short value from the stream.

```java
public short readSShort(long position)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |

**Returns:** A signed short value.

### readSShortArray(long, long) {#readsshortarray}

Reads an array of signed short values from the stream.

```java
public short[] readSShortArray(long position, long count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |
| count | long | The elements count. |

**Returns:** The array of signed short values.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | count;Expected a positive number. |

### readUInt(long) {#readuint}

Read unsigned integer value from the stream.

```java
public final long readUInt(long position)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |

**Returns:** An unsigned integer value.

### readUIntArray(long, long) {#readuintarray}

Reads an array of unsigned integer values from the stream.

```java
public final long[] readUIntArray(long position, long count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |
| count | long | The elements count. |

**Returns:** The array of unsigned integer values.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | count;Total bytes count is negative. + count + x4= + totalBytes |

### readULong(long) {#readulong}

Read unsigned integer value from the stream.

```java
public long readULong(long position)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |

**Returns:** An unsigned integer value.

### readULongArray(long, long) {#readulongarray}

Reads an array of unsigned integer values from the stream.

```java
public long[] readULongArray(long position, long count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |
| count | long | The elements count. |

**Returns:** The array of unsigned integer values.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | count;Total bytes count is negative. + count + x4= + totalBytes |

### readUShort(long) {#readushort}

Read unsigned short value from the stream.

```java
public int readUShort(long position)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |

**Returns:** An unsigned short value.

### readUShortArray(long, long) {#readushortarray}

Reads an array of unsigned integer values from the stream.

```java
public int[] readUShortArray(long position, long count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to read from. |
| count | long | The elements count. |

**Returns:** The array of unsigned integer values.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | count;Total bytes count is negative. + count + x2= + totalBytes |

### setThrowExceptions(boolean) {#setthrowexceptions}

Sets a value indicating whether exceptions are thrown on incorrect data processing (reading or writing to stream).

`true` if exceptions are thrown on incorrect data processing; otherwise, the error conditions are silently ignored.

```java
public void setThrowExceptions(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether exceptions are thrown on incorrect data processing (reading or writing to stream). `true` if exceptions are thrown on incorrect data processing; otherwise, the error conditions are silently ignored. |

### toStreamContainer(long) {#tostreamcontainer}

Converts the underlying data to the stream container.

```java
public StreamContainer toStreamContainer(long startPosition)
```

| Parameter | Type | Description |
| --- | --- | --- |
| startPosition | long | The start position to start conversion from. |

**Returns:** The `StreamContainer` with converted data.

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

* class [TiffStreamSeeker](../tiffstreamseeker/)
* namespace [com.aspose.cad.fileformats.tiff.filemanagement](../../com.aspose.cad.fileformats.tiff.filemanagement/)
* assembly [Aspose.CAD](../../)

