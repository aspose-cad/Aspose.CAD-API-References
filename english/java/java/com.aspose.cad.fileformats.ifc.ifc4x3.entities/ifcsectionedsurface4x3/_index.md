---
title: "IfcSectionedSurface4X3 Class"
linktitle: "IfcSectionedSurface4X3"
articleTitle: "IfcSectionedSurface4X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4x3.entities.IfcSectionedSurface4X3 class. IfcSectionedSurface"
type: docs
weight: 6720
url: "/java/com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcsectionedsurface4x3/"
keywords: "IfcSectionedSurface4X3, com.aspose.cad.fileformats.ifc.ifc4x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcSectionedSurface4X3 class

IfcSectionedSurface

```java
public class IfcSectionedSurface4X3 extends IfcSurface4X3
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcSectionedSurface4X3](#constructor)() | Initializes a new instance of the IfcSectionedSurface4X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getCrossSectionPositions](#getcrosssectionpositions)() |  |
| [getCrossSections](#getcrosssections)() |  |
| [getDirectrix](#getdirectrix)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLayerAssignment](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrepresentationitem4x3/#getlayerassignment)() |  |
| [getStyledByItem](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcrepresentationitem4x3/#getstyledbyitem)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setCrossSectionPositions](#setcrosssectionpositions)(IfcCollection&lt;IfcAxis2PlacementLinear4X3&gt;) |  |
| [setCrossSections](#setcrosssections)(IfcCollection&lt;IfcProfileDef4X3&gt;) |  |
| [setDirectrix](#setdirectrix)(IfcCurve4X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcSectionedSurface4X3() {#constructor}

Initializes a new instance of the IfcSectionedSurface4X3 class.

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

### getCrossSectionPositions() {#getcrosssectionpositions}

```java
public final IfcCollection<IfcAxis2PlacementLinear4X3> getCrossSectionPositions()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcAxis2PlacementLinear4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcaxis2placementlinear4x3/)>

### getCrossSections() {#getcrosssections}

```java
public final IfcCollection<IfcProfileDef4X3> getCrossSections()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcProfileDef4X3](../../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/ifcprofiledef4x3/)>

### getDirectrix() {#getdirectrix}

```java
public final IfcCurve4X3 getDirectrix()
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

### setCrossSectionPositions(IfcCollection&lt;IfcAxis2PlacementLinear4X3&gt;) {#setcrosssectionpositions}

```java
public final void setCrossSectionPositions(IfcCollection<IfcAxis2PlacementLinear4X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcAxis2PlacementLinear4X3> |  |

### setCrossSections(IfcCollection&lt;IfcProfileDef4X3&gt;) {#setcrosssections}

```java
public final void setCrossSections(IfcCollection<IfcProfileDef4X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcProfileDef4X3> |  |

### setDirectrix(IfcCurve4X3) {#setdirectrix}

```java
public final void setDirectrix(IfcCurve4X3 value)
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

* class [IfcSurface4X3](../ifcsurface4x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4x3.entities](../../com.aspose.cad.fileformats.ifc.ifc4x3.entities/)
* assembly [Aspose.CAD](../../)

