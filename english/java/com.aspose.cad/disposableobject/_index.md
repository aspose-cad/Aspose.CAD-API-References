---
title: "DisposableObject Class"
linktitle: "DisposableObject"
articleTitle: "DisposableObject"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.DisposableObject class. Represents disposable object."
type: docs
weight: 230
url: "/java/com.aspose.cad/disposableobject/"
keywords: "DisposableObject, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DisposableObject class

Represents disposable object.

```java
public class DisposableObject implements com.aspose.ms.System.IDisposable, Closeable
```

## Constructors

| Name | Description |
| --- | --- |
| [DisposableObject](#constructor)() | Initializes a new instance of the DisposableObject class. |

## Methods

| Name | Description |
| --- | --- |
| [close](#close)() | Implements the Closable interface and can be used in the try-with-resources statement since JDK 1.7. This method simply call dispose method. |
| [dispose](#dispose)() | Disposes the current instance. |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getDisposed](#getdisposed)() | Returns a value indicating whether this instance is disposed. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DisposableObject() {#constructor}

Initializes a new instance of the DisposableObject class.

### close() {#close}

Implements the Closable interface and can be used in the try-with-resources statement since JDK 1.7.
This method simply call dispose method.

```java
public void close()
```

### dispose() {#dispose}

Disposes the current instance.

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

### getDisposed() {#getdisposed}

Returns a value indicating whether this instance is disposed.

```java
public final boolean getDisposed()
```

**Returns:** `true` if disposed; otherwise, `false`.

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

