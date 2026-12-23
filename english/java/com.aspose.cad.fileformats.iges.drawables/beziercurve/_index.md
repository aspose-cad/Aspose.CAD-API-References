---
title: "BezierCurve Class"
linktitle: "BezierCurve"
articleTitle: "BezierCurve"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.iges.drawables.BezierCurve class. Provides intermediate Drawable representation in form of cubic Bezier curve"
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.iges.drawables/beziercurve/"
keywords: "BezierCurve, com.aspose.cad.fileformats.iges.drawables, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## BezierCurve class

Provides intermediate Drawable representation in form of cubic Bezier curve

```java
public class BezierCurve extends IgesDrawableBase implements IBezierCurve
```

## Constructors

| Name | Description |
| --- | --- |
| [BezierCurve](#constructor)() | Initializes a new instance of the BezierCurve class. |
| [BezierCurve](#constructor_1)(IDrawableProperties, Point3D[]) | Creates new Bezier curve geometric representation from geometry points and non-geometry properties |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(Object) |  |
| [getAllPoints](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getallpoints)() | Array of all points defining geometry. |
| [getChilds](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getClass](#getclass_1)() |  |
| [getEntityUID](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getentityuid)() | Unique identifier (line number) of entity that created this entity |
| [getId](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getNewPropsDrawable](#getnewpropsdrawable)(IDrawableProperties) | Creates a new Bezier curve using geometry of current BEzier curve and provided non-geometric properties |
| [getProperties](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getproperties)() | Non-geometric properties for geometry. |
| [getTransformedDrawable](#gettransformeddrawable)(Point3D[]) | Creates a new Bezier curve using provided points and non-geometric properties of current Bezier curve |
| [hashCode](#hashcode)() |  |
| [hashCode](#hashcode_1)() |  |
| [notify](#notify)() |  |
| [notify](#notify_1)() |  |
| [notifyAll](#notifyall)() |  |
| [notifyAll](#notifyall_1)() |  |
| [setEntityUID](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#setentityuid)(String) | Unique identifier (line number) of entity that created this entity |
| [toString](#tostring)() |  |
| [toString](#tostring_1)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [wait](#wait_3)() |  |
| [wait](#wait_4)(long) |  |
| [wait](#wait_5)(long, int) |  |

### BezierCurve() {#constructor}

Initializes a new instance of the BezierCurve class.

### BezierCurve(IDrawableProperties, Point3D[]) {#constructor_1}

Creates new Bezier curve geometric representation from geometry points and non-geometry properties

| Parameter | Type | Description |
| --- | --- | --- |
| properties | IDrawableProperties | Non-geometric properties |
| pointList | Point3D[] | List of points defining curve end and control points (start, control 1, control 2, end) |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### equals(Object) {#equals_1}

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

### getClass() {#getclass_1}

```java
public final Class getClass()
```

**Returns:** Class

### getNewPropsDrawable(IDrawableProperties) {#getnewpropsdrawable}

Creates a new Bezier curve using geometry of current BEzier curve and provided non-geometric properties

```java
public IIgesDrawable getNewPropsDrawable(IDrawableProperties props)
```

| Parameter | Type | Description |
| --- | --- | --- |
| props | IDrawableProperties | New non-geometric properties |

**Returns:** New Bezier curve with current geometry and new non-geometric properties

### getTransformedDrawable(Point3D[]) {#gettransformeddrawable}

Creates a new Bezier curve using provided points and non-geometric properties of current Bezier curve

```java
public IIgesDrawable getTransformedDrawable(Point3D[] newPoints)
```

| Parameter | Type | Description |
| --- | --- | --- |
| newPoints | Point3D[] | All points defining new geometry |

**Returns:** New Bezier curve with new geometry and current non-geometric properties

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### hashCode() {#hashcode_1}

```java
public int hashCode()
```

**Returns:** int

### notify() {#notify}

```java
public final void notify()
```

### notify() {#notify_1}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### notifyAll() {#notifyall_1}

```java
public final void notifyAll()
```

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toString() {#tostring_1}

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

### wait() {#wait_3}

```java
public final void wait()
```

### wait(long) {#wait_4}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_5}

```java
public final void wait(long arg0, int arg1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

### See Also

* class [IgesDrawableBase](../igesdrawablebase/)
* interface [IBezierCurve](../ibeziercurve/)
* namespace [com.aspose.cad.fileformats.iges.drawables](../../com.aspose.cad.fileformats.iges.drawables/)
* assembly [Aspose.CAD](../../)

