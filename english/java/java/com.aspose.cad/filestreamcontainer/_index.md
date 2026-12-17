---
title: "FileStreamContainer Class"
linktitle: "FileStreamContainer"
articleTitle: "FileStreamContainer"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.FileStreamContainer class. Helper for file stream processing."
type: docs
weight: 290
url: "/java/com.aspose.cad/filestreamcontainer/"
keywords: "FileStreamContainer, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## FileStreamContainer class

Helper for file stream processing.

```java
public final class FileStreamContainer extends StreamContainer
```

## Methods

| Name | Description |
| --- | --- |
| [canRead](../../com.aspose.cad/streamcontainer/#canread)() | Gets a value indicating whether stream supports reading. |
| [canSeek](../../com.aspose.cad/streamcontainer/#canseek)() | Gets a value indicating whether stream supports seeking. |
| [canWrite](../../com.aspose.cad/streamcontainer/#canwrite)() | Gets a value indicating whether stream supports writing. |
| [close](../../com.aspose.cad/disposableobject/#close)() | Implements the Closable interface and can be used in the try-with-resources statement since JDK 1.7. This method simply call dispose method. |
| static [createFileStream](#createfilestream)(String, boolean) | Creates a new file stream. |
| [dispose](../../com.aspose.cad/disposableobject/#dispose)() | Disposes the current instance. |
| [equals](#equals)(Object) |  |
| [flush](../../com.aspose.cad/streamcontainer/#flush)() | Clears all buffers for this stream and causes any buffered data to be written to the underlying device. |
| [getClass](#getclass)() |  |
| [getDisposed](../../com.aspose.cad/disposableobject/#getdisposed)() | Returns a value indicating whether this instance is disposed. |
| [getFilePath](#getfilepath)() | Returns the file path. |
| [getLength](../../com.aspose.cad/streamcontainer/#getlength)() | Returns the stream length in bytes. This value is less than the `underlying stream length` by the starting stream position passed in the StreamContainer constructor. |
| [getPosition](../../com.aspose.cad/streamcontainer/#getposition)() | Returns the current position within the stream. This value represents offset from the starting stream position passed in the StreamContainer constructor. |
| [getStream](../../com.aspose.cad/streamcontainer/#getstream)() | Returns the data stream. |
| [getSyncRoot](../../com.aspose.cad/streamcontainer/#getsyncroot)() | Returns an object that can be used to synchronize access to the synchronized resource. |
| [hashCode](#hashcode)() |  |
| [isCreated](#iscreated)() | Returns a value indicating whether stream was created explicitly. |
| [isStreamDisposedOnClose](../../com.aspose.cad/streamcontainer/#isstreamdisposedonclose)() | Returns a value indicating whether this stream is disposed on close. |
| [isTemporal](#istemporal)() | Returns a value indicating whether stream is temporal. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [openFileStream](#openfilestream)(String) | Opens an existing file stream. If file stream does not exist the appropriate exception is thrown. |
| [read](../../com.aspose.cad/streamcontainer/#read)(byte[]) | Reads bytes to fill the specified bytes buffer. |
| [read](../../com.aspose.cad/streamcontainer/#read)(byte[], int, int) | Reads a sequence of bytes from the current stream and advances the position within the stream by the number of bytes read. |
| [readByte](../../com.aspose.cad/streamcontainer/#readbyte)() | Reads a byte from the stream and advances the position within the stream by one byte, or returns -1 if at the end of the stream. |
| [save](../../com.aspose.cad/streamcontainer/#save)(OutputStream) | Saves (copies) the stream's data to the specified stream. Uses default buffer size `ReadWriteBytesCount` and stream `Length` value. |
| [save](../../com.aspose.cad/streamcontainer/#save)(OutputStream, int) | Saves (copies) all the stream's data to the specified stream. Uses stream `Length` value. |
| [save](../../com.aspose.cad/streamcontainer/#save)(OutputStream, int, long) | Saves (copies) the stream's data to the specified stream. |
| [save](../../com.aspose.cad/streamcontainer/#save)(String) | Saves (copies) the stream's data to the specified stream. Uses default buffer size `ReadWriteBytesCount` and stream `Length` value. |
| [save](../../com.aspose.cad/streamcontainer/#save)(String, int) | Saves (copies) the stream's data to the specified stream. Uses stream `Length` value. |
| [save](../../com.aspose.cad/streamcontainer/#save)(String, int, long) | Saves (copies) the stream's data to the specified stream. |
| [seek](../../com.aspose.cad/streamcontainer/#seek)(long, int) | Sets the position within the current stream. |
| [seekBegin](../../com.aspose.cad/streamcontainer/#seekbegin)() | Sets the stream position to the beginning of the stream. This value represents offset from the starting stream position passed in the StreamContainer constructor. |
| [setLength](../../com.aspose.cad/streamcontainer/#setlength)(long) | Sets the stream length in bytes. This value is less than the `underlying stream length` by the starting stream position passed in the StreamContainer constructor. |
| [setPosition](../../com.aspose.cad/streamcontainer/#setposition)(long) | Sets the current position within the stream. This value represents offset from the starting stream position passed in the StreamContainer constructor. |
| [setTemporal](#settemporal)(boolean) | Sets a value indicating whether stream is temporal. |
| [toBytes](../../com.aspose.cad/streamcontainer/#tobytes)() | Converts the stream data to the `byte` array. |
| [toBytes](../../com.aspose.cad/streamcontainer/#tobytes)(long, long) | Converts the stream data to the `byte` array. |
| [toString](#tostring)() |  |
| static [to_FileStream](#to_filestream)(FileStreamContainer) | Performs an explicit conversion from `com.aspose.cad.FileStreamContainer` to `internal file stream`. |
| static [to_Stream](#to_stream)(FileStreamContainer) | Performs an explicit conversion from `com.aspose.cad.FileStreamContainer` to `internal stream`. |
| static [to_Stream](../../com.aspose.cad/streamcontainer/#to_stream)(StreamContainer) | Performs an explicit conversion from `com.aspose.cad.StreamContainer` to `internal stream`. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [write](../../com.aspose.cad/streamcontainer/#write)(byte[]) | Writes all of the specified bytes to the stream. |
| [write](../../com.aspose.cad/streamcontainer/#write)(byte[], int, int) | Writes a sequence of bytes to the current stream and advances the current position within this stream by the number of bytes written. |
| [writeByte](../../com.aspose.cad/streamcontainer/#writebyte)(byte) | Writes a byte to the current position in the stream and advances the position within the stream by one byte. |
| [writeTo](../../com.aspose.cad/streamcontainer/#writeto)(StreamContainer) | Copies the contained data to another `StreamContainer`. |
| [writeTo](../../com.aspose.cad/streamcontainer/#writeto)(StreamContainer, long) | Copies the contained data to another `StreamContainer`. |

## Fields

| Name | Description |
| --- | --- |
| static [READ_WRITE_BYTES_COUNT](../../com.aspose.cad/streamcontainer/read_write_bytes_count/) | Specifies read and write bytes count when reading sequentially. |

### createFileStream(String, boolean) {#createfilestream}

Creates a new file stream.

```java
public static FileStreamContainer createFileStream(String fileLocation, boolean isTemporal)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileLocation | String | The file location. |
| isTemporal | boolean | If set to `true` the file stream container is temporal. |

**Returns:** The file stream container.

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

### getFilePath() {#getfilepath}

Returns the file path.

```java
public String getFilePath()
```

**Returns:** The file path.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isCreated() {#iscreated}

Returns a value indicating whether stream was created explicitly.

```java
public boolean isCreated()
```

**Returns:** `true` if stream was created explicitly; otherwise, `false`.

### isTemporal() {#istemporal}

Returns a value indicating whether stream is temporal.

```java
public boolean isTemporal()
```

**Returns:** `true` if stream is temporal; otherwise, `false`.

A temporal stream will remove iself when disposed. If the stream is memory based this property has no effect.
The stream can be marked as temporal or persistent in case it was created explicitly otherwise the appropriate exception is thrown.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### openFileStream(String) {#openfilestream}

Opens an existing file stream. If file stream does not exist the appropriate exception is thrown.

```java
public static FileStreamContainer openFileStream(String fileLocation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileLocation | String | The file location. |

**Returns:** The file stream container.

### setTemporal(boolean) {#settemporal}

Sets a value indicating whether stream is temporal.

```java
public void setTemporal(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | `true` if stream is temporal; otherwise, `false`. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### to_FileStream(FileStreamContainer) {#to_filestream}

Performs an explicit conversion from `com.aspose.cad.FileStreamContainer` to `internal file stream`.

```java
public static com.aspose.ms.System.IO.FileStream to_FileStream(FileStreamContainer fileStreamContainer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileStreamContainer | FileStreamContainer | The file stream container. |

**Returns:** The result of the conversion.

### to_Stream(FileStreamContainer) {#to_stream}

Performs an explicit conversion from `com.aspose.cad.FileStreamContainer` to `internal stream`.

```java
public static com.aspose.ms.System.IO.Stream to_Stream(FileStreamContainer fileStreamContainer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fileStreamContainer | FileStreamContainer | The file stream container. |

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

### See Also

* class [StreamContainer](../streamcontainer/)
* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

