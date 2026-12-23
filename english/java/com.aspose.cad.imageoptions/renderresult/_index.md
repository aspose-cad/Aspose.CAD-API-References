---
title: "RenderResult Class"
linktitle: "RenderResult"
articleTitle: "RenderResult"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.RenderResult class. Describes one error reported while loading or rendering an entity. The diagnostic consists of a human-readabl..."
type: docs
weight: 490
url: "/java/com.aspose.cad.imageoptions/renderresult/"
keywords: "RenderResult, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## RenderResult class

Describes one error reported while loading or rendering an entity.
The diagnostic consists of a human-readable message and a machine-readable
[`RenderErrorCode`](../rendererrorcode/).

```java
public class RenderResult
```

## Constructors

| Name | Description |
| --- | --- |
| [RenderResult](#constructor)(String, RenderErrorCode) | Initializes a new instance of the `RenderResult` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getMessage](#getmessage)() | Returns the diagnostic message. |
| [getRenderCode](#getrendercode)() | Returns the error category. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setMessage](#setmessage)(String) | Sets the diagnostic message. |
| [setRenderCode](#setrendercode)(RenderErrorCode) | Sets the error category. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### RenderResult(String, RenderErrorCode) {#constructor}

Initializes a new instance of the [`RenderResult`](../renderresult/) class.

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | The message. |
| renderCode | RenderErrorCode | The render code. |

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

### getMessage() {#getmessage}

Returns the diagnostic message.

```java
public String getMessage()
```

**Returns:** the human-readable error message

### getRenderCode() {#getrendercode}

Returns the error category.

```java
public RenderErrorCode getRenderCode()
```

**Returns:** the rendering error code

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

### setMessage(String) {#setmessage}

Sets the diagnostic message.

```java
public void setMessage(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | human-readable error message |

### setRenderCode(RenderErrorCode) {#setrendercode}

Sets the error category.

```java
public void setRenderCode(RenderErrorCode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | RenderErrorCode | rendering error code |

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

* namespace [com.aspose.cad.imageoptions](../../com.aspose.cad.imageoptions/)
* assembly [Aspose.CAD](../../)

