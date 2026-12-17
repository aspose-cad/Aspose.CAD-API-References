---
title: "FileOpenSource Class"
linktitle: "FileOpenSource"
articleTitle: "FileOpenSource"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.sources.FileOpenSource class. Represents a file source for opening."
type: docs
weight: 30
url: "/java/com.aspose.cad.sources/fileopensource/"
keywords: "FileOpenSource, com.aspose.cad.sources, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## FileOpenSource class

Represents a file source for opening.

```java
public final class FileOpenSource extends FileSource
```

## Constructors

| Name | Description |
| --- | --- |
| [FileOpenSource](#constructor)(String) | Initializes a new instance of the `FileOpenSource` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getFilePath](#getfilepath)() | Returns the file path to open. |
| [getStreamContainer](#getstreamcontainer)() | Returns the stream container. |
| [hashCode](#hashcode)() |  |
| [isTemporal](#istemporal)() | Returns a value indicating whether file will be temporal. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### FileOpenSource(String) {#constructor}

Initializes a new instance of the `FileOpenSource` class.

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The file path to open. |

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

Returns the file path to open.

The file path to open.

```java
public String getFilePath()
```

**Returns:** the file path to open.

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

