---
title: "IfcBSplineSurface4 Class"
linktitle: "IfcBSplineSurface4"
articleTitle: "IfcBSplineSurface4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcBSplineSurface4 class. IfcBSplineSurface"
type: docs
weight: 370
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcbsplinesurface4/"
keywords: "IfcBSplineSurface4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcBSplineSurface4 class

IfcBSplineSurface

```java
public abstract class IfcBSplineSurface4 extends IfcBoundedSurface4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcBSplineSurface4](#constructor)() | Initializes a new instance of the IfcBSplineSurface4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getControlPointsList](#getcontrolpointslist)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLayerAssignment](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationitem4/#getlayerassignment)() |  |
| [getSelfIntersect](#getselfintersect)() |  |
| [getStyledByItem](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationitem4/#getstyledbyitem)() |  |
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
| [setControlPointsList](#setcontrolpointslist)(IfcCollection2D&lt;IfcCartesianPoint4&gt;) |  |
| [setSelfIntersect](#setselfintersect)(IfcLogical4) |  |
| [setSurfaceForm](#setsurfaceform)(IfcBSplineSurfaceForm4) |  |
| [setUClosed](#setuclosed)(IfcLogical4) |  |
| [setUDegree](#setudegree)(IfcInteger4) |  |
| [setVClosed](#setvclosed)(IfcLogical4) |  |
| [setVDegree](#setvdegree)(IfcInteger4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcBSplineSurface4() {#constructor}

Initializes a new instance of the IfcBSplineSurface4 class.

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
public final IfcCollection2D<IfcCartesianPoint4> getControlPointsList()
```

**Returns:** [IfcCollection2D](../../../com.aspose.cad.fileformats.ifc/ifccollection2d/)<[IfcCartesianPoint4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifccartesianpoint4/)>

### getSelfIntersect() {#getselfintersect}

```java
public final IfcLogical4 getSelfIntersect()
```

**Returns:** [IfcLogical4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclogical4/)

### getSurfaceForm() {#getsurfaceform}

```java
public final IfcBSplineSurfaceForm4 getSurfaceForm()
```

**Returns:** [IfcBSplineSurfaceForm4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcbsplinesurfaceform4/)

### getUClosed() {#getuclosed}

```java
public final IfcLogical4 getUClosed()
```

**Returns:** [IfcLogical4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclogical4/)

### getUDegree() {#getudegree}

```java
public final IfcInteger4 getUDegree()
```

**Returns:** [IfcInteger4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcinteger4/)

### getVClosed() {#getvclosed}

```java
public final IfcLogical4 getVClosed()
```

**Returns:** [IfcLogical4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclogical4/)

### getVDegree() {#getvdegree}

```java
public final IfcInteger4 getVDegree()
```

**Returns:** [IfcInteger4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcinteger4/)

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

### setControlPointsList(IfcCollection2D&lt;IfcCartesianPoint4&gt;) {#setcontrolpointslist}

```java
public final void setControlPointsList(IfcCollection2D<IfcCartesianPoint4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection2D<IfcCartesianPoint4> |  |

### setSelfIntersect(IfcLogical4) {#setselfintersect}

```java
public final void setSelfIntersect(IfcLogical4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLogical4 |  |

### setSurfaceForm(IfcBSplineSurfaceForm4) {#setsurfaceform}

```java
public final void setSurfaceForm(IfcBSplineSurfaceForm4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcBSplineSurfaceForm4 |  |

### setUClosed(IfcLogical4) {#setuclosed}

```java
public final void setUClosed(IfcLogical4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLogical4 |  |

### setUDegree(IfcInteger4) {#setudegree}

```java
public final void setUDegree(IfcInteger4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcInteger4 |  |

### setVClosed(IfcLogical4) {#setvclosed}

```java
public final void setVClosed(IfcLogical4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLogical4 |  |

### setVDegree(IfcInteger4) {#setvdegree}

```java
public final void setVDegree(IfcInteger4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcInteger4 |  |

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

* class [IfcBoundedSurface4](../ifcboundedsurface4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

