---
title: "IfcBSplineSurface4X3 Class"
linktitle: "IfcBSplineSurface4X3"
articleTitle: "IfcBSplineSurface4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcBSplineSurface4X3 class. IfcBSplineSurface"
type: docs
weight: 470
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcbsplinesurface4x3/"
keywords: "IfcBSplineSurface4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcBSplineSurface4X3 class

IfcBSplineSurface

```java
public abstract class IfcBSplineSurface4X3 extends IfcBoundedSurface4X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcBSplineSurface4X3](#constructor)() | Initializes a new instance of the IfcBSplineSurface4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getControlPointsList](#getcontrolpointslist)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLayerAssignment](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrepresentationitem4x3/#getlayerassignment)() |  |
| [getSelfIntersect](#getselfintersect)() |  |
| [getStyledByItem](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrepresentationitem4x3/#getstyledbyitem)() |  |
| [getSurfaceForm](#getsurfaceform)() |  |
| [getUClosed](#getuclosed)() |  |
| [getUDegree](#getudegree)() |  |
| [getVClosed](#getvclosed)() |  |
| [getVDegree](#getvdegree)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setControlPointsList](#setcontrolpointslist)(IfcCollection2D&lt;IfcCartesianPoint4X3&gt;) |  |
| [setSelfIntersect](#setselfintersect)(IfcLogical4X3) |  |
| [setSurfaceForm](#setsurfaceform)(IfcBSplineSurfaceForm4X3) |  |
| [setUClosed](#setuclosed)(IfcLogical4X3) |  |
| [setUDegree](#setudegree)(IfcInteger4X3) |  |
| [setVClosed](#setvclosed)(IfcLogical4X3) |  |
| [setVDegree](#setvdegree)(IfcInteger4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcBSplineSurface4X3() {#constructor}

Initializes a new instance of the IfcBSplineSurface4X3 class.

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

### getControlPointsList() {#getcontrolpointslist}

```java
public final IfcCollection2D<IfcCartesianPoint4X3> getControlPointsList()
```

**Returns:** [IfcCollection2D](../../../com.aspose.cad.fileformats.ifc/ifccollection2d/)<[IfcCartesianPoint4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifccartesianpoint4x3/)>

### getSelfIntersect() {#getselfintersect}

```java
public final IfcLogical4X3 getSelfIntersect()
```

**Returns:** [IfcLogical4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclogical4x3/)

### getSurfaceForm() {#getsurfaceform}

```java
public final IfcBSplineSurfaceForm4X3 getSurfaceForm()
```

**Returns:** [IfcBSplineSurfaceForm4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcbsplinesurfaceform4x3/)

### getUClosed() {#getuclosed}

```java
public final IfcLogical4X3 getUClosed()
```

**Returns:** [IfcLogical4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclogical4x3/)

### getUDegree() {#getudegree}

```java
public final IfcInteger4X3 getUDegree()
```

**Returns:** [IfcInteger4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcinteger4x3/)

### getVClosed() {#getvclosed}

```java
public final IfcLogical4X3 getVClosed()
```

**Returns:** [IfcLogical4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifclogical4x3/)

### getVDegree() {#getvdegree}

```java
public final IfcInteger4X3 getVDegree()
```

**Returns:** [IfcInteger4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcinteger4x3/)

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

### setControlPointsList(IfcCollection2D&lt;IfcCartesianPoint4X3&gt;) {#setcontrolpointslist}

```java
public final void setControlPointsList(IfcCollection2D<IfcCartesianPoint4X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection2D<IfcCartesianPoint4X3> |  |

### setSelfIntersect(IfcLogical4X3) {#setselfintersect}

```java
public final void setSelfIntersect(IfcLogical4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLogical4X3 |  |

### setSurfaceForm(IfcBSplineSurfaceForm4X3) {#setsurfaceform}

```java
public final void setSurfaceForm(IfcBSplineSurfaceForm4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcBSplineSurfaceForm4X3 |  |

### setUClosed(IfcLogical4X3) {#setuclosed}

```java
public final void setUClosed(IfcLogical4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLogical4X3 |  |

### setUDegree(IfcInteger4X3) {#setudegree}

```java
public final void setUDegree(IfcInteger4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcInteger4X3 |  |

### setVClosed(IfcLogical4X3) {#setvclosed}

```java
public final void setVClosed(IfcLogical4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLogical4X3 |  |

### setVDegree(IfcInteger4X3) {#setvdegree}

```java
public final void setVDegree(IfcInteger4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcInteger4X3 |  |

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

