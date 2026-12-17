---
title: "CadRenderResult Class"
linktitle: "CadRenderResult"
articleTitle: "CadRenderResult"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.CadRenderResult class. Result passed to CadRasterizationOptions.CadRenderHandler after rendering. It reports non-fatal failures f..."
type: docs
weight: 70
url: "/java/com.aspose.cad.imageoptions/cadrenderresult/"
keywords: "CadRenderResult, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadRenderResult class

Result passed to [`CadRasterizationOptions.CadRenderHandler`](../cadrasterizationoptions.cadrenderhandler/) after rendering.
It reports non-fatal failures for individual entities; an empty failure list indicates
that rendering completed successfully.

```java
public class CadRenderResult
```

## Constructors

| Name | Description |
| --- | --- |
| [CadRenderResult](#constructor)() | Initializes a new instance of `CadRenderResult` |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getFailures](#getfailures)() | Returns rendering errors collected during the operation. |
| [hashCode](#hashcode)() |  |
| [isRenderComplete](#isrendercomplete)() | Indicates whether rendering completed without reported entity failures. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadRenderResult() {#constructor}

Initializes a new instance of [`CadRenderResult`](../cadrenderresult/)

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

### getFailures() {#getfailures}

Returns rendering errors collected during the operation.

```java
public final List<RenderResult> getFailures()
```

**Returns:** rendering errors; empty when rendering completed successfully

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isRenderComplete() {#isrendercomplete}

Indicates whether rendering completed without reported entity failures.

```java
public final boolean isRenderComplete()
```

**Returns:** `true` when [`CadRenderResult.getFailures()`](./getfailures/) is empty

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

* namespace [com.aspose.cad.imageoptions](../../com.aspose.cad.imageoptions/)
* assembly [Aspose.CAD](../../)

