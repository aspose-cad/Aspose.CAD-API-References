---
title: "FileCreateSource Class"
linktitle: "FileCreateSource"
articleTitle: "FileCreateSource"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.sources.FileCreateSource class. Represents a file source for creation."
type: docs
weight: 20
url: "/java/com.aspose.cad.sources/filecreatesource/"
keywords: "FileCreateSource, com.aspose.cad.sources, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## FileCreateSource class

Represents a file source for creation.

```java
public final class FileCreateSource extends FileSource
```

## Constructors

| Name | Description |
| --- | --- |
| [FileCreateSource](#constructor)(String) | Initializes a new instance of the `FileCreateSource` class. |
| [FileCreateSource](#constructor_1)(String, boolean) | Initializes a new instance of the `FileCreateSource` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getFilePath](#getfilepath)() | Returns the file path to create. |
| [getStreamContainer](#getstreamcontainer)() | Returns the stream container. |
| [hashCode](#hashcode)() |  |
| [isTemporal](#istemporal)() | Returns a value indicating whether file will be temporal. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### FileCreateSource(String) {#constructor}

Initializes a new instance of the `FileCreateSource` class.

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The file path to create. |

### FileCreateSource(String, boolean) {#constructor_1}

Initializes a new instance of the `FileCreateSource` class.

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The file path to create. |
| isTemporal | boolean | If set to `true` the created file will be temporal. |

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

Returns the file path to create.

The file path to create.

```java
public String getFilePath()
```

**Returns:** the file path to create.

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

### isTemporal() {#istemporal}

Returns a value indicating whether file will be temporal.

`true` if file will be temporal; otherwise, `false`.

```java
public boolean isTemporal()
```

**Returns:** a value indicating whether file will be temporal. `true` if file will be temporal; otherwise, `false`.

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

* class [FileSource](../filesource/)
* namespace [com.aspose.cad.sources](../../com.aspose.cad.sources/)
* assembly [Aspose.CAD](../../)

