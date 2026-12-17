---
title: "CadRasterizationOptions.CadRenderHandler Class"
linktitle: "CadRasterizationOptions.CadRenderHandler"
articleTitle: "CadRasterizationOptions.CadRenderHandler"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.CadRasterizationOptions.CadRenderHandler class. Delegate to create handler to catch CadRenderResult"
type: docs
weight: 60
url: "/java/com.aspose.cad.imageoptions/cadrasterizationoptions.cadrenderhandler/"
keywords: "CadRasterizationOptions.CadRenderHandler, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadRasterizationOptions.CadRenderHandler class

Delegate to create handler to catch [CadRenderResult](../cadrenderresult/)

```java
public abstract static class CadRasterizationOptions.CadRenderHandler extends com.aspose.ms.System.MulticastDelegate
```

## Constructors

| Name | Description |
| --- | --- |
| [CadRenderHandler](#constructor)() | Initializes a new instance of the CadRasterizationOptions.CadRenderHandler class. |

## Methods

| Name | Description |
| --- | --- |
| [beginInvoke](#begininvoke)(CadRenderResult, AsyncCallback, Object) |  |
| [endInvoke](#endinvoke)(IAsyncResult) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| abstract [invoke](#invoke)(CadRenderResult) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadRenderHandler() {#constructor}

Initializes a new instance of the CadRasterizationOptions.CadRenderHandler class.

### beginInvoke(CadRenderResult, AsyncCallback, Object) {#begininvoke}

```java
public final com.aspose.ms.System.IAsyncResult beginInvoke(CadRenderResult result, com.aspose.ms.System.AsyncCallback callback, Object state)
```

| Parameter | Type | Description |
| --- | --- | --- |
| result | CadRenderResult |  |
| callback | AsyncCallback |  |
| state | Object |  |

**Returns:** IAsyncResult

### endInvoke(IAsyncResult) {#endinvoke}

```java
public final void endInvoke(com.aspose.ms.System.IAsyncResult result)
```

| Parameter | Type | Description |
| --- | --- | --- |
| result | IAsyncResult |  |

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

### invoke(CadRenderResult) {#invoke}

```java
public abstract void invoke(CadRenderResult result)
```

| Parameter | Type | Description |
| --- | --- | --- |
| result | CadRenderResult |  |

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

* class [CadRasterizationOptions](../cadrasterizationoptions/)
* namespace [com.aspose.cad.imageoptions](../../com.aspose.cad.imageoptions/)
* assembly [Aspose.CAD](../../)

