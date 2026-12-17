---
title: "IfcCurveBoundedPlane4X3 Class"
linktitle: "IfcCurveBoundedPlane4X3"
articleTitle: "IfcCurveBoundedPlane4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcCurveBoundedPlane4X3 class. IfcCurveBoundedPlane"
type: docs
weight: 1850
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifccurveboundedplane4x3/"
keywords: "IfcCurveBoundedPlane4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcCurveBoundedPlane4X3 class

IfcCurveBoundedPlane

```java
public class IfcCurveBoundedPlane4X3 extends IfcBoundedSurface4X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcCurveBoundedPlane4X3](#constructor)() | Initializes a new instance of the IfcCurveBoundedPlane4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBasisSurface](#getbasissurface)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getInnerBoundaries](#getinnerboundaries)() |  |
| [getLayerAssignment](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrepresentationitem4x3/#getlayerassignment)() |  |
| [getOuterBoundary](#getouterboundary)() |  |
| [getStyledByItem](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrepresentationitem4x3/#getstyledbyitem)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setBasisSurface](#setbasissurface)(IfcPlane4X3) |  |
| [setInnerBoundaries](#setinnerboundaries)(IfcCollection&lt;IfcCurve4X3&gt;) |  |
| [setOuterBoundary](#setouterboundary)(IfcCurve4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcCurveBoundedPlane4X3() {#constructor}

Initializes a new instance of the IfcCurveBoundedPlane4X3 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBasisSurface() {#getbasissurface}

```java
public final IfcPlane4X3 getBasisSurface()
```

**Returns:** [IfcPlane4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcplane4x3/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getInnerBoundaries() {#getinnerboundaries}

```java
public final IfcCollection<IfcCurve4X3> getInnerBoundaries()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcCurve4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifccurve4x3/)>

### getOuterBoundary() {#getouterboundary}

```java
public final IfcCurve4X3 getOuterBoundary()
```

**Returns:** [IfcCurve4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifccurve4x3/)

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

### setBasisSurface(IfcPlane4X3) {#setbasissurface}

```java
public final void setBasisSurface(IfcPlane4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcPlane4X3 |  |

### setInnerBoundaries(IfcCollection&lt;IfcCurve4X3&gt;) {#setinnerboundaries}

```java
public final void setInnerBoundaries(IfcCollection<IfcCurve4X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcCurve4X3> |  |

### setOuterBoundary(IfcCurve4X3) {#setouterboundary}

```java
public final void setOuterBoundary(IfcCurve4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCurve4X3 |  |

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

* class [IfcBoundedSurface4X3](../ifcboundedsurface4x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4x3.entities](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/)
* assembly [Aspose.CAD](../../)

