---
title: "InterruptionTokenSource Class"
linktitle: "InterruptionTokenSource"
articleTitle: "InterruptionTokenSource"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.InterruptionTokenSource class. Source that provides token used to interrupt long operations and triggers interruption. Must be disposed!"
type: docs
weight: 580
url: "/java/com.aspose.cad/interruptiontokensource/"
keywords: "InterruptionTokenSource, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## InterruptionTokenSource class

[Source](../source/) that provides token used to interrupt long operations and triggers interruption. Must be disposed!

```java
public class InterruptionTokenSource implements com.aspose.ms.System.IDisposable
```

## Constructors

| Name | Description |
| --- | --- |
| [InterruptionTokenSource](#constructor)() | Creates source |

## Methods

| Name | Description |
| --- | --- |
| [dispose](#dispose)() | Disposes source |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getToken](#gettoken)() | Token used to interrupt long operations |
| [hashCode](#hashcode)() |  |
| [interrupt](#interrupt)() | Triggers the interruption of operation |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### InterruptionTokenSource() {#constructor}

Creates source

### dispose() {#dispose}

Disposes source

```java
public final void dispose()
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

### getToken() {#gettoken}

Token used to interrupt long operations

```java
public final InterruptionToken getToken()
```

**Returns:** token used to interrupt long operations.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### interrupt() {#interrupt}

Triggers the interruption of operation

```java
public final void interrupt()
```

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

* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

