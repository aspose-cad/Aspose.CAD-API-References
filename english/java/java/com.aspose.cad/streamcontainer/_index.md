---
title: "StreamContainer Class"
linktitle: "StreamContainer"
articleTitle: "StreamContainer"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.StreamContainer class. Represents stream container which contains the stream and provides stream processing routines."
type: docs
weight: 890
url: "/java/com.aspose.cad/streamcontainer/"
keywords: "StreamContainer, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StreamContainer class

Represents stream container which contains the stream and provides stream processing routines.

```java
public class StreamContainer extends DisposableObject implements com.aspose.imaging.interfaces.ISynchronizable
```

## Constructors

| Name | Description |
| --- | --- |
| [StreamContainer](#constructor)(InputStream) | Initializes a new instance of the `StreamContainer` class. |
| [StreamContainer](#constructor_1)(InputStream, boolean) | Initializes a new instance of the `StreamContainer` class. |
| [StreamContainer](#constructor_2)(Stream, boolean) | Initializes a new instance of the StreamContainer class. |

## Methods

| Name | Description |
| --- | --- |
| [canRead](#canread)() | Gets a value indicating whether stream supports reading. |
| [canSeek](#canseek)() | Gets a value indicating whether stream supports seeking. |
| [canWrite](#canwrite)() | Gets a value indicating whether stream supports writing. |
| [close](../../com.aspose.cad/disposableobject/#close)() | Implements the Closable interface and can be used in the try-with-resources statement since JDK 1.7. This method simply call dispose method. |
| [dispose](../../com.aspose.cad/disposableobject/#dispose)() | Disposes the current instance. |
| [equals](#equals)(Object) |  |
| [flush](#flush)() | Clears all buffers for this stream and causes any buffered data to be written to the underlying device. |
| [getClass](#getclass)() |  |
| [getDisposed](../../com.aspose.cad/disposableobject/#getdisposed)() | Returns a value indicating whether this instance is disposed. |
| [getLength](#getlength)() | Returns the stream length in bytes. This value is less than the `underlying stream length` by the starting stream position passed in the StreamContainer constructor. |
| [getPosition](#getposition)() | Returns the current position within the stream. This value represents offset from the starting stream position passed in the StreamContainer constructor. |
| [getStream](#getstream)() | Returns the data stream. |
| [getSyncRoot](#getsyncroot)() | Returns an object that can be used to synchronize access to the synchronized resource. |
| [hashCode](#hashcode)() |  |
| [isStreamDisposedOnClose](#isstreamdisposedonclose)() | Returns a value indicating whether this stream is disposed on close. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [read](#read)(byte[]) | Reads bytes to fill the specified bytes buffer. |
| [read](#read_1)(byte[], int, int) | Reads a sequence of bytes from the current stream and advances the position within the stream by the number of bytes read. |
| [readByte](#readbyte)() | Reads a byte from the stream and advances the position within the stream by one byte, or returns -1 if at the end of the stream. |
| [save](#save)(OutputStream) | Saves (copies) the stream's data to the specified stream. Uses default buffer size `ReadWriteBytesCount` and stream `Length` value. |
| [save](#save_1)(OutputStream, int) | Saves (copies) all the stream's data to the specified stream. Uses stream `Length` value. |
| [save](#save_2)(OutputStream, int, long) | Saves (copies) the stream's data to the specified stream. |
| [save](#save_3)(String) | Saves (copies) the stream's data to the specified stream. Uses default buffer size `ReadWriteBytesCount` and stream `Length` value. |
| [save](#save_4)(String, int) | Saves (copies) the stream's data to the specified stream. Uses stream `Length` value. |
| [save](#save_5)(String, int, long) | Saves (copies) the stream's data to the specified stream. |
| [seek](#seek)(long, int) | Sets the position within the current stream. |
| [seekBegin](#seekbegin)() | Sets the stream position to the beginning of the stream. This value represents offset from the starting stream position passed in the StreamContainer constructor. |
| [setLength](#setlength)(long) | Sets the stream length in bytes. This value is less than the `underlying stream length` by the starting stream position passed in the StreamContainer constructor. |
| [setPosition](#setposition)(long) | Sets the current position within the stream. This value represents offset from the starting stream position passed in the StreamContainer constructor. |
| [toBytes](#tobytes)() | Converts the stream data to the `byte` array. |
| [toBytes](#tobytes_1)(long, long) | Converts the stream data to the `byte` array. |
| [toString](#tostring)() |  |
| static [to_Stream](#to_stream)(StreamContainer) | Performs an explicit conversion from `com.aspose.cad.StreamContainer` to `internal stream`. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [write](#write)(byte[]) | Writes all of the specified bytes to the stream. |
| [write](#write_1)(byte[], int, int) | Writes a sequence of bytes to the current stream and advances the current position within this stream by the number of bytes written. |
| [writeByte](#writebyte)(byte) | Writes a byte to the current position in the stream and advances the position within the stream by one byte. |
| [writeTo](#writeto)(StreamContainer) | Copies the contained data to another `StreamContainer`. |
| [writeTo](#writeto_1)(StreamContainer, long) | Copies the contained data to another `StreamContainer`. |

## Fields

| Name | Description |
| --- | --- |
| static READ_WRITE_BYTES_COUNT | Specifies read and write bytes count when reading sequentially. |

### StreamContainer(InputStream) {#constructor}

Initializes a new instance of the `StreamContainer` class.

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | The stream. |

### StreamContainer(InputStream, boolean) {#constructor_1}

Initializes a new instance of the `StreamContainer` class.

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | The data stream. |
| disposeStream | boolean | if set to `true` the stream will be disposed when container is disposed. |

### StreamContainer(Stream, boolean) {#constructor_2}

Initializes a new instance of the StreamContainer class.

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream |  |
| disposeStream | boolean |  |

### canRead() {#canread}

Gets a value indicating whether stream supports reading.

`true` if stream supports reading; otherwise, `false`.

```java
public boolean canRead()
```

**Returns:** boolean

### canSeek() {#canseek}

Gets a value indicating whether stream supports seeking.

`true` if stream supports seeking; otherwise, `false`.

```java
public boolean canSeek()
```

**Returns:** boolean

### canWrite() {#canwrite}

Gets a value indicating whether stream supports writing.

`true` if stream supports writing; otherwise, `false`.

```java
public boolean canWrite()
```

**Returns:** boolean

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### flush() {#flush}

Clears all buffers for this stream and causes any buffered data to be written to the underlying device.

```java
public void flush()
```

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getLength() {#getlength}

Returns the stream length in bytes. This value is less than the `underlying stream length` by the starting stream position passed in the StreamContainer constructor.

The stream length.

```java
public long getLength()
```

**Returns:** the stream length in bytes. This value is less than the `underlying stream length` by the starting stream position passed in the StreamContainer constructor. The stream length.

### getPosition() {#getposition}

Returns the current position within the stream. This value represents offset from the starting stream position passed in the StreamContainer constructor.

The current stream position.

```java
public long getPosition()
```

**Returns:** the current position within the stream. This value represents offset from the starting stream position passed in the StreamContainer constructor. The current stream position.

### getStream() {#getstream}

Returns the data stream.

The data stream.

```java
public InputStream getStream()
```

**Returns:** the data stream.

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

### isStreamDisposedOnClose() {#isstreamdisposedonclose}

Returns a value indicating whether this stream is disposed on close.

`true` if stream is disposed on close; otherwise, `false`.

```java
public boolean isStreamDisposedOnClose()
```

**Returns:** a value indicating whether this stream is disposed on close. `true` if stream is disposed on close; otherwise, `false`.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### read(byte[]) {#read}

Reads bytes to fill the specified bytes buffer.

```java
public int read(byte[] bytes)
```

| Parameter | Type | Description |
| --- | --- | --- |
| bytes | byte[] | The bytes to fill. |

**Returns:** The number of bytes read. This value can be less than the number of bytes in the buffer if there is not enough bytes in the stream.

### read(byte[], int, int) {#read_1}

Reads a sequence of bytes from the current stream and advances the position within the stream by the number of bytes read.

```java
public int read(byte[] buffer, int offset, int count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | byte[] | An array of bytes. When this method returns, the buffer contains the specified byte array with the values between `offset` and (`offset` + `count` - 1) replaced by the bytes read from the current source. |
| offset | int | The zero-based byte offset in `buffer` at which to begin storing the data read from the current stream. |
| count | int | The maximum number of bytes to be read from the current stream. |

**Returns:** The total number of bytes read into the buffer. This can be less than the number of bytes requested if that many bytes are not currently available, or zero (0) if the end of the stream has been reached.

### readByte() {#readbyte}

Reads a byte from the stream and advances the position within the stream by one byte, or returns -1 if at the end of the stream.

```java
public int readByte()
```

**Returns:** The unsigned byte cast to an Int32, or -1 if at the end of the stream.

### save(OutputStream) {#save}

Saves (copies) the stream's data to the specified stream. Uses default buffer size `ReadWriteBytesCount` and stream `Length` value.

```java
public void save(OutputStream destinationStream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| destinationStream | OutputStream | The stream to save the data to. |

### save(OutputStream, int) {#save_1}

Saves (copies) all the stream's data to the specified stream. Uses stream `Length` value.

```java
public void save(OutputStream destinationStream, int bufferSize)
```

| Parameter | Type | Description |
| --- | --- | --- |
| destinationStream | OutputStream | The stream to save the data to. |
| bufferSize | int | The buffer. |

### save(OutputStream, int, long) {#save_2}

Saves (copies) the stream's data to the specified stream.

```java
public void save(OutputStream destinationStream, int bufferSize, long length)
```

| Parameter | Type | Description |
| --- | --- | --- |
| destinationStream | OutputStream | The stream to save the data to. |
| bufferSize | int | The buffer size. By default `ReadWriteBytesCount` value is used. |
| length | long | The stream data length to copy. By default, the length is set to `Length` value. |

### save(String) {#save_3}

Saves (copies) the stream's data to the specified stream. Uses default buffer size `ReadWriteBytesCount` and stream `Length` value.

```java
public void save(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The file path to save the stream data to. |

### save(String, int) {#save_4}

Saves (copies) the stream's data to the specified stream. Uses stream `Length` value.

```java
public void save(String filePath, int bufferSize)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The file path to save the stream data to. |
| bufferSize | int | The buffer size. By default `ReadWriteBytesCount` value is used. |

### save(String, int, long) {#save_5}

Saves (copies) the stream's data to the specified stream.

```java
public void save(String filePath, int bufferSize, long length)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The file path to save the stream data to. |
| bufferSize | int | The buffer size. By default `ReadWriteBytesCount` value is used. |
| length | long | The stream data length to copy. By default, the length is set to `Length` value. |

### seek(long, int) {#seek}

Sets the position within the current stream.

```java
public long seek(long offset, int origin)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | long | A byte offset relative to the `origin` parameter. This value represents offset from the starting stream position passed in the StreamContainer constructor. |
| origin | int | A value of type `seek-origin value` indicating the reference point used to obtain the new position. |

**Returns:** The new position within the current stream.

### seekBegin() {#seekbegin}

Sets the stream position to the beginning of the stream. This value represents offset from the starting stream position passed in the StreamContainer constructor.

```java
public void seekBegin()
```

### setLength(long) {#setlength}

Sets the stream length in bytes. This value is less than the `underlying stream length` by the starting stream position passed in the StreamContainer constructor.

The stream length.

```java
public void setLength(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | the stream length in bytes. This value is less than the `underlying stream length` by the starting stream position passed in the StreamContainer constructor. The stream length. |

### setPosition(long) {#setposition}

Sets the current position within the stream. This value represents offset from the starting stream position passed in the StreamContainer constructor.

The current stream position.

```java
public void setPosition(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | the current position within the stream. This value represents offset from the starting stream position passed in the StreamContainer constructor. The current stream position. |

### toBytes() {#tobytes}

Converts the stream data to the `byte` array.

```java
public byte[] toBytes()
```

**Returns:** The stream data converted to the `byte` array.

### toBytes(long, long) {#tobytes_1}

Converts the stream data to the `byte` array.

```java
public byte[] toBytes(long position, long bytesCount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | long | The position to start reading bytes from. |
| bytesCount | long | The bytes count to read. |

**Returns:** The stream data converted to the `byte` array.

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### to_Stream(StreamContainer) {#to_stream}

Performs an explicit conversion from `com.aspose.cad.StreamContainer` to `internal stream`.

```java
public static com.aspose.ms.System.IO.Stream to_Stream(StreamContainer streamContainer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| streamContainer | StreamContainer | The stream container. |

**Returns:** The result of the conversion.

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

### write(byte[]) {#write}

Writes all of the specified bytes to the stream.

```java
public void write(byte[] bytes)
```

| Parameter | Type | Description |
| --- | --- | --- |
| bytes | byte[] | The bytes to write. |

### write(byte[], int, int) {#write_1}

Writes a sequence of bytes to the current stream and advances the current position within this stream by the number of bytes written.

```java
public void write(byte[] buffer, int offset, int count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | byte[] | An array of bytes. This method copies `count` bytes from `buffer` to the current stream. |
| offset | int | The zero-based byte offset in `buffer` at which to begin copying bytes to the current stream. |
| count | int | The number of bytes to be written to the current stream. |

### writeByte(byte) {#writebyte}

Writes a byte to the current position in the stream and advances the position within the stream by one byte.

```java
public void writeByte(byte value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte | The byte to write to the stream. |

### writeTo(StreamContainer) {#writeto}

Copies the contained data to another `StreamContainer`.

```java
public void writeTo(StreamContainer streamContainer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| streamContainer | StreamContainer | The stream container to copy to. |

### writeTo(StreamContainer, long) {#writeto_1}

Copies the contained data to another `StreamContainer`.

```java
public void writeTo(StreamContainer streamContainer, long length)
```

| Parameter | Type | Description |
| --- | --- | --- |
| streamContainer | StreamContainer | The stream container to copy to. |
| length | long | The bytes count to write. |

| Exception | Condition |
| --- | --- |
| [FrameworkException](../../../com.aspose.cad.cadexceptions/frameworkexception/) | Copy operation cannot complete. Cannot read + count + bytes. |

### See Also

* class [DisposableObject](../disposableobject/)
* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

