---
title: "UriResolver Class"
linktitle: "UriResolver"
articleTitle: "UriResolver"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.UriResolver class. Resolves a relative glTF resource URI."
type: docs
weight: 550
url: "/java/com.aspose.cad.fileformats.glb/uriresolver/"
keywords: "UriResolver, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## UriResolver class

Resolves a relative glTF resource URI.

```java
public abstract class UriResolver extends com.aspose.ms.System.MulticastDelegate
```

## Constructors

| Name | Description |
| --- | --- |
| [UriResolver](#constructor)() | Initializes a new instance of the UriResolver class. |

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

### UriResolver() {#constructor}

Initializes a new instance of the UriResolver class.

### beginInvoke(String, AsyncCallback, Object) {#begininvoke}

```java
public final com.aspose.ms.System.IAsyncResult beginInvoke(String relativeUri, com.aspose.ms.System.AsyncCallback callback, Object state)
```

| Parameter | Type | Description |
| --- | --- | --- |
| relativeUri | String |  |
| callback | AsyncCallback |  |
| state | Object |  |

**Returns:** IAsyncResult

### endInvoke(IAsyncResult) {#endinvoke}

```java
public final String endInvoke(com.aspose.ms.System.IAsyncResult result)
```

| Parameter | Type | Description |
| --- | --- | --- |
| result | IAsyncResult |  |

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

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
public abstract String invoke(String relativeUri)
```

| Parameter | Type | Description |
| --- | --- | --- |
| relativeUri | String |  |

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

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

