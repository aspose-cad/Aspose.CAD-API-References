---
title: "FileReaderCallback Class"
linktitle: "FileReaderCallback"
articleTitle: "FileReaderCallback"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.FileReaderCallback class. Callback used for loading associated files of the current model."
type: docs
weight: 190
url: "/java/com.aspose.cad.fileformats.glb/filereadercallback/"
keywords: "FileReaderCallback, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## FileReaderCallback class

Callback used for loading associated files of the current model.

```java
public abstract class FileReaderCallback extends com.aspose.ms.System.MulticastDelegate
```

## Constructors

| Name | Description |
| --- | --- |
| [FileReaderCallback](#constructor)() | Initializes a new instance of the FileReaderCallback class. |

## Methods

| Name | Description |
| --- | --- |
| [beginInvoke](#begininvoke)(String, AsyncCallback, Object) |  |
| [endInvoke](#endinvoke)(IAsyncResult) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| abstract [invoke](#invoke)(String) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### FileReaderCallback() {#constructor}

Initializes a new instance of the FileReaderCallback class.

### beginInvoke(String, AsyncCallback, Object) {#begininvoke}

```java
public final com.aspose.ms.System.IAsyncResult beginInvoke(String assetName, com.aspose.ms.System.AsyncCallback callback, Object state)
```

| Parameter | Type | Description |
| --- | --- | --- |
| assetName | String |  |
| callback | AsyncCallback |  |
| state | Object |  |

**Returns:** IAsyncResult

### endInvoke(IAsyncResult) {#endinvoke}

```java
public final com.aspose.ms.System.ArraySegment<Byte> endInvoke(com.aspose.ms.System.IAsyncResult result)
```

| Parameter | Type | Description |
| --- | --- | --- |
| result | IAsyncResult |  |

**Returns:** ArraySegment<Byte>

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

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### invoke(String) {#invoke}

```java
public abstract com.aspose.ms.System.ArraySegment<Byte> invoke(String assetName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| assetName | String |  |

**Returns:** ArraySegment<Byte>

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

* namespace [com.aspose.cad.fileformats.glb](../../com.aspose.cad.fileformats.glb/)
* assembly [Aspose.CAD](../../)

