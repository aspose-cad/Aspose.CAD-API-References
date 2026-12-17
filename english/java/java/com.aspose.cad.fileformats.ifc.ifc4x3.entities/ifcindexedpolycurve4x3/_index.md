---
title: "IfcIndexedPolyCurve4X3 Class"
linktitle: "IfcIndexedPolyCurve4X3"
articleTitle: "IfcIndexedPolyCurve4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcIndexedPolyCurve4X3 class."
type: docs
weight: 3640
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcindexedpolycurve4x3/"
keywords: "IfcIndexedPolyCurve4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcIndexedPolyCurve4X3 class



```java
public class IfcIndexedPolyCurve4X3 extends IfcBoundedCurve4X3 implements com.aspose.cad_internal.fileformats.ifc.IIfcIndexedPolyCurve
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcIndexedPolyCurve4X3](#constructor)() | Initializes a new instance of the IfcIndexedPolyCurve4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLayerAssignment](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrepresentationitem4x3/#getlayerassignment)() |  |
| [getPoints](#getpoints)() |  |
| [getSegments](#getsegments)() |  |
| [getSelfIntersect](#getselfintersect)() |  |
| [getStyledByItem](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrepresentationitem4x3/#getstyledbyitem)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setPoints](#setpoints)(IfcCartesianPointList4X3) |  |
| [setSegments](#setsegments)(IfcCollection&lt;IfcSegmentIndexSelect4X3&gt;) |  |
| [setSelfIntersect](#setselfintersect)(IfcBoolean4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcIndexedPolyCurve4X3() {#constructor}

Initializes a new instance of the IfcIndexedPolyCurve4X3 class.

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

### getPoints() {#getpoints}

```java
public final IfcCartesianPointList4X3 getPoints()
```

**Returns:** [IfcCartesianPointList4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifccartesianpointlist4x3/)

### getSegments() {#getsegments}

```java
public final IfcCollection<IfcSegmentIndexSelect4X3> getSegments()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcSegmentIndexSelect4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcsegmentindexselect4x3/)>

### getSelfIntersect() {#getselfintersect}

```java
public final IfcBoolean4X3 getSelfIntersect()
```

**Returns:** [IfcBoolean4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.types/ifcboolean4x3/)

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

### setPoints(IfcCartesianPointList4X3) {#setpoints}

```java
public final void setPoints(IfcCartesianPointList4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCartesianPointList4X3 |  |

### setSegments(IfcCollection&lt;IfcSegmentIndexSelect4X3&gt;) {#setsegments}

```java
public final void setSegments(IfcCollection<IfcSegmentIndexSelect4X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcSegmentIndexSelect4X3> |  |

### setSelfIntersect(IfcBoolean4X3) {#setselfintersect}

```java
public final void setSelfIntersect(IfcBoolean4X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcBoolean4X3 |  |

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

* class [IfcBoundedCurve4X3](../ifcboundedcurve4x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4x3.entities](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/)
* assembly [Aspose.CAD](../../)

