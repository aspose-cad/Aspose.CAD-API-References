---
title: "ImageDecodeCallback Class"
linktitle: "ImageDecodeCallback"
articleTitle: "ImageDecodeCallback"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.ImageDecodeCallback class. Intercepts texture loading so a client engine can decode the image."
type: docs
weight: 280
url: "/java/com.aspose.cad.fileformats.glb/imagedecodecallback/"
keywords: "ImageDecodeCallback, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ImageDecodeCallback class

Intercepts texture loading so a client engine can decode the image.

```java
public abstract class ImageDecodeCallback extends com.aspose.ms.System.MulticastDelegate
```

## Constructors

| Name | Description |
| --- | --- |
| [ImageDecodeCallback](#constructor)() | Initializes a new instance of the ImageDecodeCallback class. |

## Methods

| Name | Description |
| --- | --- |
| [beginInvoke](#begininvoke)(ImageGlb, AsyncCallback, Object) |  |
| [endInvoke](#endinvoke)(IAsyncResult) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| abstract [invoke](#invoke)(ImageGlb) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### ImageDecodeCallback() {#constructor}

Initializes a new instance of the ImageDecodeCallback class.

### beginInvoke(ImageGlb, AsyncCallback, Object) {#begininvoke}

```java
public final com.aspose.ms.System.IAsyncResult beginInvoke(ImageGlb image, com.aspose.ms.System.AsyncCallback callback, Object state)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image | ImageGlb |  |
| callback | AsyncCallback |  |
| state | Object |  |

**Returns:** IAsyncResult

### endInvoke(IAsyncResult) {#endinvoke}

```java
public final boolean endInvoke(com.aspose.ms.System.IAsyncResult result)
```

| Parameter | Type | Description |
| --- | --- | --- |
| result | IAsyncResult |  |

**Returns:** boolean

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

### invoke(ImageGlb) {#invoke}

```java
public abstract boolean invoke(ImageGlb image)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image | ImageGlb |  |

**Returns:** boolean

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

