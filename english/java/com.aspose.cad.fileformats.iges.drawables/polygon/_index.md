---
title: "Polygon Class"
linktitle: "Polygon"
articleTitle: "Polygon"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.iges.drawables.Polygon class."
type: docs
weight: 120
url: "/java/com.aspose.cad.fileformats.iges.drawables/polygon/"
keywords: "Polygon, com.aspose.cad.fileformats.iges.drawables, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Polygon class



```java
public class Polygon extends IgesDrawableBase implements IPolygon
```

## Constructors

| Name | Description |
| --- | --- |
| [Polygon](#constructor)(IDrawableProperties, Point3D[]) | Initializes a new instance of the Polygon class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAllPoints](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getallpoints)() | Array of all points defining geometry. |
| [getChilds](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getEntityUID](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getentityuid)() | Unique identifier (line number) of entity that created this entity |
| [getId](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getNewPropsDrawable](#getnewpropsdrawable)(IDrawableProperties) | Creates a new drawable using geometry of current drawable and provided non-geometric properties |
| [getProperties](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#getproperties)() | Non-geometric properties for geometry. |
| [getTransformedDrawable](#gettransformeddrawable)(Point3D[]) | Creates a new drawable using provided points and non-geometric properties of current drawable |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setEntityUID](../../com.aspose.cad.fileformats.iges.drawables/igesdrawablebase/#setentityuid)(String) | Unique identifier (line number) of entity that created this entity |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Polygon(IDrawableProperties, Point3D[]) {#constructor}

Initializes a new instance of the Polygon class.

| Parameter | Type | Description |
| --- | --- | --- |
| properties | IDrawableProperties |  |
| pointList | Point3D[] |  |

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

### getNewPropsDrawable(IDrawableProperties) {#getnewpropsdrawable}

Creates a new drawable using geometry of current drawable and provided non-geometric properties

```java
public IIgesDrawable getNewPropsDrawable(IDrawableProperties props)
```

| Parameter | Type | Description |
| --- | --- | --- |
| props | IDrawableProperties | New non-geometric properties |

**Returns:** New drawable with current geometry and new non-geometric properties

### getTransformedDrawable(Point3D[]) {#gettransformeddrawable}

Creates a new drawable using provided points and non-geometric properties of current drawable

```java
public IIgesDrawable getTransformedDrawable(Point3D[] newPoints)
```

| Parameter | Type | Description |
| --- | --- | --- |
| newPoints | Point3D[] | All points defining new geometry |

**Returns:** New drawable with new geometry and current non-geometric properties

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

* class [IgesDrawableBase](../igesdrawablebase/)
* interface [IPolygon](../ipolygon/)
* namespace [com.aspose.cad.fileformats.iges.drawables](../../com.aspose.cad.fileformats.iges.drawables/)
* assembly [Aspose.CAD](../../)

