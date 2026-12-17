---
title: "TiffStreamWriter Class"
linktitle: "TiffStreamWriter"
articleTitle: "TiffStreamWriter"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.tiff.filemanagement.TiffStreamWriter class. Tiff stream writer."
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.tiff.filemanagement/tiffstreamwriter/"
keywords: "TiffStreamWriter, com.aspose.cad.fileformats.tiff.filemanagement, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TiffStreamWriter class

Tiff stream writer.

```java
public class TiffStreamWriter implements com.aspose.imaging.interfaces.ISynchronizable
```

## Constructors

| Name | Description |
| --- | --- |
| [TiffStreamWriter](#constructor)(StreamContainer) | Initializes a new instance of the `TiffStreamWriter` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getPosition](#getposition)() | Returns the stream position. |
| [getSyncRoot](#getsyncroot)() | Returns an object that can be used to synchronize access to the synchronized resource. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setPosition](#setposition)(long) | Sets the stream position. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [write](#write)(byte[], int, int) | Writes the specified data. |
| [write](#write_1)(byte[]) | Writes the specified data. |
| [writeDouble](#writedouble)(double) | Writes a single double value to the stream. |
| [writeDoubleArray](#writedoublearray)(double[]) | Writes an array of double values to the stream. |
| [writeFloat](#writefloat)(float) | Writes a single float value to the stream. |
| [writeFloatArray](#writefloatarray)(float[]) | Writes an array of float values to the stream. |
| [writeRational](#writerational)(TiffRational) | Writes a single rational number value to the stream. |
| [writeRationalArray](#writerationalarray)(TiffRational[]) | Writes an array of unsigned rational values to the stream. |
| [writeSByte](#writesbyte)(byte) | Writes a single signed byte value to the stream. |
| [writeSByteArray](#writesbytearray)(byte[]) | Writes an array of signed byte values to the stream. |
| [writeSLongArray](#writeslongarray)(int[]) | Writes an array of integer values to the stream. |
| [writeSRational](#writesrational)(TiffSRational) | Writes a single signed rational number value to the stream. |
| [writeSRationalArray](#writesrationalarray)(TiffSRational[]) | Writes an array of signed rational values to the stream. |
| [writeSShort](#writesshort)(short) | Writes a single short value to the stream. |
| [writeSShortArray](#writesshortarray)(short[]) | Writes an array of short values to the stream. |
| [writeSlong](#writeslong)(int) | Writes a single integer value to the stream. |
| [writeUByte](#writeubyte)(byte) | Writes a single byte value to the stream. |
| [writeULong](#writeulong)(long) | Writes a single unsigned integer value to the stream. |
| [writeULongArray](#writeulongarray)(long[]) | Writes an array of unsigned integer values to the stream. |
| [writeUShort](#writeushort)(int) | Writes a single unsigned short value to the stream. |
| [writeUShortArray](#writeushortarray)(int[]) | Writes an array of unsigned short values to the stream. |

### TiffStreamWriter(StreamContainer) {#constructor}

Initializes a new instance of the `TiffStreamWriter` class.

| Parameter | Type | Description |
| --- | --- | --- |
| writer | StreamContainer | The stream writer. |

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

### getPosition() {#getposition}

Returns the stream position.

The stream position.

```java
public long getPosition()
```

**Returns:** the stream position.

### getSyncRoot() {#getsyncroot}

Returns an object that can be used to synchronize access to the synchronized resource.

The object that can be used to synchronize access to the synchronized resource.

```java
public Object getSyncRoot()
```

**Returns:** an object that can be used to synchronize access to the synchronized resource. The object that can be used to synchronize access to the synchronized resource.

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

### setPosition(long) {#setposition}

Sets the stream position.

The stream position.

```java
public void setPosition(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | the stream position. |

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

### write(byte[], int, int) {#write}

Writes the specified data.

```java
public void write(byte[] data, int offset, int dataLength)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | byte[] | The data to write. |
| offset | int | The data offset. |
| dataLength | int | Length of the data to writer. |

### write(byte[]) {#write_1}

Writes the specified data.

```java
public void write(byte[] data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | byte[] | The data to write. |

### writeDouble(double) {#writedouble}

Writes a single double value to the stream.

```java
public void writeDouble(double data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | double | The value to write. |

### writeDoubleArray(double[]) {#writedoublearray}

Writes an array of double values to the stream.

```java
public void writeDoubleArray(double[] data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | double[] | The array to write. |

### writeFloat(float) {#writefloat}

Writes a single float value to the stream.

```java
public void writeFloat(float data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | float | The value to write. |

### writeFloatArray(float[]) {#writefloatarray}

Writes an array of float values to the stream.

```java
public void writeFloatArray(float[] data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | float[] | The array to write. |

### writeRational(TiffRational) {#writerational}

Writes a single rational number value to the stream.

```java
public void writeRational(TiffRational data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | TiffRational | The value to write. |

### writeRationalArray(TiffRational[]) {#writerationalarray}

Writes an array of unsigned rational values to the stream.

```java
public void writeRationalArray(TiffRational[] data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | TiffRational[] | The array to write. |

### writeSByte(byte) {#writesbyte}

Writes a single signed byte value to the stream.

```java
public void writeSByte(byte data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | byte | The value to write. |

### writeSByteArray(byte[]) {#writesbytearray}

Writes an array of signed byte values to the stream.

```java
public void writeSByteArray(byte[] data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | byte[] | The array to write. |

### writeSLongArray(int[]) {#writeslongarray}

Writes an array of integer values to the stream.

```java
public void writeSLongArray(int[] data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | int[] | The array to write. |

### writeSRational(TiffSRational) {#writesrational}

Writes a single signed rational number value to the stream.

```java
public void writeSRational(TiffSRational data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | TiffSRational | The value to write. |

### writeSRationalArray(TiffSRational[]) {#writesrationalarray}

Writes an array of signed rational values to the stream.

```java
public void writeSRationalArray(TiffSRational[] data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | TiffSRational[] | The array to write. |

### writeSShort(short) {#writesshort}

Writes a single short value to the stream.

```java
public void writeSShort(short data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | short | The value to write. |

### writeSShortArray(short[]) {#writesshortarray}

Writes an array of short values to the stream.

```java
public void writeSShortArray(short[] data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | short[] | The array to write. |

### writeSlong(int) {#writeslong}

Writes a single integer value to the stream.

```java
public void writeSlong(int data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | int | The value to write. |

### writeUByte(byte) {#writeubyte}

Writes a single byte value to the stream.

```java
public void writeUByte(byte data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | byte | The value to write. |

### writeULong(long) {#writeulong}

Writes a single unsigned integer value to the stream.

```java
public void writeULong(long data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | long | The value to write. |

### writeULongArray(long[]) {#writeulongarray}

Writes an array of unsigned integer values to the stream.

```java
public void writeULongArray(long[] data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | long[] | The array to write. |

### writeUShort(int) {#writeushort}

Writes a single unsigned short value to the stream.

```java
public void writeUShort(int data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | int | The value to write. |

### writeUShortArray(int[]) {#writeushortarray}

Writes an array of unsigned short values to the stream.

```java
public void writeUShortArray(int[] data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | int[] | The array to write. |

### See Also

* namespace [com.aspose.cad.fileformats.tiff.filemanagement](../../com.aspose.cad.fileformats.tiff.filemanagement/)
* assembly [Aspose.CAD](../../)

