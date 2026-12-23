---
title: "DataStreamSupporter Class"
linktitle: "DataStreamSupporter"
articleTitle: "DataStreamSupporter"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.DataStreamSupporter class. The data stream container."
type: docs
weight: 220
url: "/java/com.aspose.cad/datastreamsupporter/"
keywords: "DataStreamSupporter, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DataStreamSupporter class

The data stream container.

```java
public abstract class DataStreamSupporter extends DisposableObject
```

## Methods

| Name | Description |
| --- | --- |
| abstract [cacheData](#cachedata)() | Caches the data and ensures no additional data loading will be performed from the underlying `DataStreamSupporter.DataStreamContainer`. |
| [close](../../com.aspose.cad/disposableobject/#close)() | Implements the Closable interface and can be used in the try-with-resources statement since JDK 1.7. This method simply call dispose method. |
| [dispose](../../com.aspose.cad/disposableobject/#dispose)() | Disposes the current instance. |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getDataStreamContainer](#getdatastreamcontainer)() | Returns the object's data stream. |
| [getDisposed](../../com.aspose.cad/disposableobject/#getdisposed)() | Returns a value indicating whether this instance is disposed. |
| [hashCode](#hashcode)() |  |
| abstract [isCached](#iscached)() | Returns a value indicating whether object's data is cached currently and no data reading is required. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [save](#save)() | Saves the object's data to the current `DataStreamSupporter`. |
| [save](#save_1)(OutputStream) | Saves the object's data to the specified stream. |
| [save](#save_2)(RandomAccessFile) | Saves the object's data to the specified stream. |
| [save](#save_3)(String) | Saves the object's data to the specified file location. |
| [save](#save_4)(String, boolean) | Saves the object's data to the specified file location. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### cacheData() {#cachedata}

Caches the data and ensures no additional data loading will be performed from the underlying `DataStreamSupporter.DataStreamContainer`.

```java
public abstract void cacheData()
```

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

### getDataStreamContainer() {#getdatastreamcontainer}

Returns the object's data stream.

```java
public StreamContainer getDataStreamContainer()
```

**Returns:** The object's data stream.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isCached() {#iscached}

Returns a value indicating whether object's data is cached currently and no data reading is required.

```java
public abstract boolean isCached()
```

**Returns:** a value indicating whether object's data is cached currently and no data reading is required.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### save() {#save}

Saves the object's data to the current `DataStreamSupporter`.

```java
public void save()
```

### save(OutputStream) {#save_1}

Saves the object's data to the specified stream.

```java
public void save(OutputStream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | OutputStream | The stream to save the object's data to. |

### save(RandomAccessFile) {#save_2}

Saves the object's data to the specified stream.

```java
public void save(RandomAccessFile file)
```

| Parameter | Type | Description |
| --- | --- | --- |
| file | RandomAccessFile | The stream to save the object's data to. |

### save(String) {#save_3}

Saves the object's data to the specified file location.

```java
public void save(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The file path to save the object's data to. |

### save(String, boolean) {#save_4}

Saves the object's data to the specified file location.

```java
public void save(String filePath, boolean overWrite)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The file path to save the object's data to. |
| overWrite | boolean | if set to `true` over write the file contents, otherwise append will occur. |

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

* class [DisposableObject](../disposableobject/)
* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

