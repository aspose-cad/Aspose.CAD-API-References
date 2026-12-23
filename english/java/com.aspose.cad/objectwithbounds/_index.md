---
title: "ObjectWithBounds Class"
linktitle: "ObjectWithBounds"
articleTitle: "ObjectWithBounds"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.ObjectWithBounds class. The object having bounds."
type: docs
weight: 700
url: "/java/com.aspose.cad/objectwithbounds/"
keywords: "ObjectWithBounds, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ObjectWithBounds class

The object having bounds.

```java
public abstract class ObjectWithBounds
```

## Constructors

| Name | Description |
| --- | --- |
| [ObjectWithBounds](#constructor)() | Initializes a new instance of the ObjectWithBounds class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| abstract [getBounds](#getbounds)() | Returns the object's bounds. |
| abstract [getBounds](#getbounds_1)(Matrix) | Returns the object's bounds. |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| abstract [transform](#transform)(Matrix) | Applies the specified transformation to the shape. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### ObjectWithBounds() {#constructor}

Initializes a new instance of the ObjectWithBounds class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBounds() {#getbounds}

Returns the object's bounds.

```java
public abstract RectangleF getBounds()
```

**Returns:** The object's bounds.

### getBounds(Matrix) {#getbounds_1}

Returns the object's bounds.

```java
public abstract RectangleF getBounds(Matrix matrix)
```

| Parameter | Type | Description |
| --- | --- | --- |
| matrix | Matrix | The matrix to apply before bounds will be calculated. |

**Returns:** The estimated object's bounds.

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

### transform(Matrix) {#transform}

Applies the specified transformation to the shape.

```java
public abstract void transform(Matrix transform)
```

| Parameter | Type | Description |
| --- | --- | --- |
| transform | Matrix | The transformation to apply. |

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

