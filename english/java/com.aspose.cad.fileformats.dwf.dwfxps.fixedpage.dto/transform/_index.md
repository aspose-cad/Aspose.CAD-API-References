---
title: "Transform Class"
linktitle: "Transform"
articleTitle: "Transform"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto.Transform class. The transform. OpenXPS Document markup supports affine transforms as expressed through t..."
type: docs
weight: 340
url: "/java/com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/transform/"
keywords: "Transform, com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Transform class

The transform.
OpenXPS Document markup supports affine transforms as expressed through
the RenderTransform and Transform properties.An affine transform is represented
as a list of six real numbers: m11, m12, m21, m22, OffsetX, OffsetY.
The RenderTransform and Transform properties both specify an affine matrix transformation
to the local coordinate space, using the [MatrixTransform](../matrixtransform/) element as their value.
An abbreviated matrix transformation syntax MAY be used to specify a RenderTransform or Transform attribute value.

```java
public class Transform
```

## Constructors

| Name | Description |
| --- | --- |
| [Transform](#constructor)() | Initializes a new instance of the Transform class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getMatrixTransform](#getmatrixtransform)() | Returns the matrix transform. Creates an arbitrary affine matrix transformation that manipulates objects or coordinate systems in a two dimensional plane. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setMatrixTransform](#setmatrixtransform)(MatrixTransform) | Sets the matrix transform. Creates an arbitrary affine matrix transformation that manipulates objects or coordinate systems in a two dimensional plane. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Transform() {#constructor}

Initializes a new instance of the Transform class.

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

### getMatrixTransform() {#getmatrixtransform}

Returns the matrix transform.
Creates an arbitrary affine matrix transformation that manipulates objects or coordinate systems in a two dimensional plane.

```java
public final MatrixTransform getMatrixTransform()
```

**Returns:** the matrix transform. Creates an arbitrary affine matrix transformation that manipulates objects or coordinate systems in a two dimensional plane.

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

### setMatrixTransform(MatrixTransform) {#setmatrixtransform}

Sets the matrix transform.
Creates an arbitrary affine matrix transformation that manipulates objects or coordinate systems in a two dimensional plane.

```java
public final void setMatrixTransform(MatrixTransform value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | MatrixTransform | the matrix transform. Creates an arbitrary affine matrix transformation that manipulates objects or coordinate systems in a two dimensional plane. |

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

* namespace [com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto](../../com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/)
* assembly [Aspose.CAD](../../)

