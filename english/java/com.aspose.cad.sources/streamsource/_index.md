---
title: "StreamSource Class"
linktitle: "StreamSource"
articleTitle: "StreamSource"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.sources.StreamSource class. Represents a stream source."
type: docs
weight: 50
url: "/java/com.aspose.cad.sources/streamsource/"
keywords: "StreamSource, com.aspose.cad.sources, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StreamSource class

Represents a stream source.

```java
public final class StreamSource extends Source
```

## Constructors

| Name | Description |
| --- | --- |
| [StreamSource](#constructor)(Stream) | Initializes a new instance of the `StreamSource` class. |
| [StreamSource](#constructor_1)(InputStream) | Deprecated. Will be removed for it is not possible to write image into InputStream, so it is simply wasted. Instead please use [`StreamSource(RandomAccessFile)`](./) or [`StreamSource(byte[])`](./) or [`StreamSource(ByteBuffer)`](./)} |
| [StreamSource](#constructor_2)(byte[]) | Initializes a new instance of the `StreamSource` class. |
| [StreamSource](#constructor_3)(ByteBuffer) | Initializes a new instance of the `StreamSource` class. |
| [StreamSource](#constructor_4)() | Initializes a new instance of the `StreamSource` class with Null stream. This constructor allows to create new images without input stream, images stored only in memory. |
| [StreamSource](#constructor_5)(RandomAccessFile) | Initializes a new instance of the `StreamSource` class. |
| [StreamSource](#constructor_6)(RandomAccessFile, boolean) | Initializes a new instance of the `StreamSource` class. |
| [StreamSource](#constructor_7)(Stream, boolean) | Initializes a new instance of the `StreamSource` class. |
| [StreamSource](#constructor_8)(InputStream, boolean) | Deprecated. Will be removed for it is not possible to write image into InputStream, so it is simply wasted. Instead please use [`StreamSource(RandomAccessFile,boolean)`](./) |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getDisposeStream](#getdisposestream)() | Returns a value indicating whether stream should be disposed whenever container Returns disposed. |
| [getStream](#getstream)() | Returns the stream. |
| [getStreamContainer](#getstreamcontainer)() | Returns the stream container. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setStream](#setstream)(Stream) | Sets the stream. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StreamSource(Stream) {#constructor}

Initializes a new instance of the `StreamSource` class.

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream to open. |

### StreamSource(InputStream) {#constructor_1}

Deprecated. Will be removed for it is not possible to write image into InputStream, so it is simply wasted. Instead please use [`StreamSource(RandomAccessFile)`](./) or [`StreamSource(byte[])`](./) or [`StreamSource(ByteBuffer)`](./)}

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | The stream to open. |

### StreamSource(byte[]) {#constructor_2}

Initializes a new instance of the `StreamSource` class.

| Parameter | Type | Description |
| --- | --- | --- |
| data | byte[] | byte array which is stored the image |

### StreamSource(ByteBuffer) {#constructor_3}

Initializes a new instance of the `StreamSource` class.

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | ByteBuffer | ByteBuffer buffer for storing the image |

### StreamSource() {#constructor_4}

Initializes a new instance of the `StreamSource` class with Null stream.
This constructor allows to create new images without input stream, images stored only in memory.

### StreamSource(RandomAccessFile) {#constructor_5}

Initializes a new instance of the `StreamSource` class.

| Parameter | Type | Description |
| --- | --- | --- |
| file | RandomAccessFile | The file to open. |

### StreamSource(RandomAccessFile, boolean) {#constructor_6}

Initializes a new instance of the `StreamSource` class.

| Parameter | Type | Description |
| --- | --- | --- |
| file | RandomAccessFile | The file to open. |
| disposeStream | boolean | if set to `true` the stream will be disposed. |

### StreamSource(Stream, boolean) {#constructor_7}

Initializes a new instance of the `StreamSource` class.

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream | The stream |
| disposeStream | boolean | if set to `true` the stream will be disposed. |

### StreamSource(InputStream, boolean) {#constructor_8}

Deprecated. Will be removed for it is not possible to write image into InputStream, so it is simply wasted. Instead please use [`StreamSource(RandomAccessFile,boolean)`](./)

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | The stream to open. |
| disposeStream | boolean | if set to `true` the stream will be disposed. |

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

### getDisposeStream() {#getdisposestream}

Returns a value indicating whether stream should be disposed whenever container Returns disposed.

```java
public boolean getDisposeStream()
```

**Returns:** `true` if stream should be disposed; otherwise, `false`.

### getStream() {#getstream}

Returns the stream.

```java
public com.aspose.ms.System.IO.Stream getStream()
```

**Returns:** The stream.

### getStreamContainer() {#getstreamcontainer}

Returns the stream container.

```java
public StreamContainer getStreamContainer()
```

**Returns:** the stream container.

Use with caution. You will need to dispose the stream container after retrieval.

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

### setStream(Stream) {#setstream}

Sets the stream.

```java
public void setStream(com.aspose.ms.System.IO.Stream value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Stream | The source stream. |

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

* class [Source](../../com.aspose.cad.fileformats.collada.fileparser.elements/source/)
* namespace [com.aspose.cad.sources](../../com.aspose.cad.sources/)
* assembly [Aspose.CAD](../../)

