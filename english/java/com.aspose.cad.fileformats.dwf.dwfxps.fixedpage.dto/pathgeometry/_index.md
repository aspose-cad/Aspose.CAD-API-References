---
title: "PathGeometry Class"
linktitle: "PathGeometry"
articleTitle: "PathGeometry"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto.PathGeometry class. The path geometry. A PathGeometry element contains a set of path figures specified ei..."
type: docs
weight: 220
url: "/java/com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/pathgeometry/"
keywords: "PathGeometry, com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## PathGeometry class

The path geometry.
A PathGeometry element contains a set of path figures specified either
with the Figures attribute or with a child [PathFigure](../pathfigure/) element.
Producers MUST NOT specify the path figures of a geometry with both the Figures attribute and a child [PathFigure](../pathfigure/) element.

```java
public class PathGeometry
```

## Constructors

| Name | Description |
| --- | --- |
| [PathGeometry](#constructor)() | Initializes a new instance of the `PathGeometry` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getFigures](#getfigures)() | Returns the figures. Describes the geometry of the path. |
| [getFillRule](#getfillrule)() | Returns the fill rule. Specifies how the intersecting areas of geometric shapes are combined to form a region. Valid values are EvenOdd and NonZero. |
| [getPathFigure](#getpathfigure)() | Returns the path figure. Specifies a set of one or more segment elements defining a closed region. |
| [getPathGeometryTransform](#getpathgeometrytransform)() | Returns the path geometry transform. Specifies the local matrix transformation that is applied to all child and descendant elements of the path geometry before it is used for filling, clipping, or stroking. |
| [getTransform](#gettransform)() | Returns the transform. Specifies the local matrix transformation that is applied to all child and descendant elements of the path geometry before it is used for filling, clipping, or stroking. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setFigures](#setfigures)(String) | Sets the figures. Describes the geometry of the path. |
| [setFillRule](#setfillrule)(String) | Sets the fill rule. Specifies how the intersecting areas of geometric shapes are combined to form a region. Valid values are EvenOdd and NonZero. |
| [setPathFigure](#setpathfigure)(PathFigure[]) | Sets the path figure. Specifies a set of one or more segment elements defining a closed region. |
| [setPathGeometryTransform](#setpathgeometrytransform)(Transform) | Sets the path geometry transform. Specifies the local matrix transformation that is applied to all child and descendant elements of the path geometry before it is used for filling, clipping, or stroking. |
| [setTransform](#settransform)(String) | Sets the transform. Specifies the local matrix transformation that is applied to all child and descendant elements of the path geometry before it is used for filling, clipping, or stroking. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### PathGeometry() {#constructor}

Initializes a new instance of the [`PathGeometry`](../pathgeometry/) class.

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

### getFigures() {#getfigures}

Returns the figures.
Describes the geometry of the path.

```java
public final String getFigures()
```

**Returns:** the figures. Describes the geometry of the path.

### getFillRule() {#getfillrule}

Returns the fill rule.
Specifies how the intersecting areas of geometric shapes are combined to form a region.
Valid values are EvenOdd and NonZero.

```java
public final String getFillRule()
```

**Returns:** the fill rule. Specifies how the intersecting areas of geometric shapes are combined to form a region. Valid values are EvenOdd and NonZero.

### getPathFigure() {#getpathfigure}

Returns the path figure.
Specifies a set of one or more segment elements defining a closed region.

```java
public final PathFigure[] getPathFigure()
```

**Returns:** the path figure. Specifies a set of one or more segment elements defining a closed region.

### getPathGeometryTransform() {#getpathgeometrytransform}

Returns the path geometry transform.
Specifies the local matrix transformation that is applied to all
child and descendant elements of the path geometry before it is used for filling,
clipping, or stroking.

```java
public final Transform getPathGeometryTransform()
```

**Returns:** the path geometry transform. Specifies the local matrix transformation that is applied to all child and descendant elements of the path geometry before it is used for filling, clipping, or stroking.

### getTransform() {#gettransform}

Returns the transform.
Specifies the local matrix transformation that is applied to
all child and descendant elements of the path geometry
before it is used for filling, clipping, or stroking.

```java
public final String getTransform()
```

**Returns:** the transform. Specifies the local matrix transformation that is applied to all child and descendant elements of the path geometry before it is used for filling, clipping, or stroking.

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

### setFigures(String) {#setfigures}

Sets the figures.
Describes the geometry of the path.

```java
public final void setFigures(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the figures. Describes the geometry of the path. |

### setFillRule(String) {#setfillrule}

Sets the fill rule.
Specifies how the intersecting areas of geometric shapes are combined to form a region.
Valid values are EvenOdd and NonZero.

```java
public final void setFillRule(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the fill rule. Specifies how the intersecting areas of geometric shapes are combined to form a region. Valid values are EvenOdd and NonZero. |

### setPathFigure(PathFigure[]) {#setpathfigure}

Sets the path figure.
Specifies a set of one or more segment elements defining a closed region.

```java
public final void setPathFigure(PathFigure[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | PathFigure[] | the path figure. Specifies a set of one or more segment elements defining a closed region. |

### setPathGeometryTransform(Transform) {#setpathgeometrytransform}

Sets the path geometry transform.
Specifies the local matrix transformation that is applied to all
child and descendant elements of the path geometry before it is used for filling,
clipping, or stroking.

```java
public final void setPathGeometryTransform(Transform value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Transform | the path geometry transform. Specifies the local matrix transformation that is applied to all child and descendant elements of the path geometry before it is used for filling, clipping, or stroking. |

### setTransform(String) {#settransform}

Sets the transform.
Specifies the local matrix transformation that is applied to
all child and descendant elements of the path geometry
before it is used for filling, clipping, or stroking.

```java
public final void setTransform(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the transform. Specifies the local matrix transformation that is applied to all child and descendant elements of the path geometry before it is used for filling, clipping, or stroking. |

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

