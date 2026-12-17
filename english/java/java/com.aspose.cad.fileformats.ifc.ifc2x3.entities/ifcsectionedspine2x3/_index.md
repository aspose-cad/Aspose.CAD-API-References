---
title: "IfcSectionedSpine2X3 Class"
linktitle: "IfcSectionedSpine2X3"
articleTitle: "IfcSectionedSpine2X3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc2x3.entities.IfcSectionedSpine2X3 class."
type: docs
weight: 5070
url: "/java/com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcsectionedspine2x3/"
keywords: "IfcSectionedSpine2X3, com.aspose.cad.fileformats.ifc.ifc2x3.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcSectionedSpine2X3 class



```java
public class IfcSectionedSpine2X3 extends IfcGeometricRepresentationItem2X3 implements com.aspose.cad_internal.fileformats.ifc.IIfcSectionedSpine
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcSectionedSpine2X3](#constructor)() | Initializes a new instance of the IfcSectionedSpine2X3 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getCrossSectionPositions](#getcrosssectionpositions)() |  |
| [getCrossSections](#getcrosssections)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLayerAssignments](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcrepresentationitem2x3/#getlayerassignments)() |  |
| [getSpineCurve](#getspinecurve)() |  |
| [getStyledByItem](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcrepresentationitem2x3/#getstyledbyitem)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setCrossSectionPositions](#setcrosssectionpositions)(IfcCollection&lt;IfcAxis2Placement3D2X3&gt;) |  |
| [setCrossSections](#setcrosssections)(IfcCollection&lt;IfcProfileDef2X3&gt;) |  |
| [setSpineCurve](#setspinecurve)(IfcCompositeCurve2X3) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcSectionedSpine2X3() {#constructor}

Initializes a new instance of the IfcSectionedSpine2X3 class.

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
public final IfcCollection<IfcAxis2Placement3D2X3> getCrossSectionPositions()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcAxis2Placement3D2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcaxis2placement3d2x3/)>

### getCrossSections() {#getcrosssections}

```java
public final IfcCollection<IfcProfileDef2X3> getCrossSections()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcProfileDef2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifcprofiledef2x3/)>

### getSpineCurve() {#getspinecurve}

```java
public final IfcCompositeCurve2X3 getSpineCurve()
```

**Returns:** [IfcCompositeCurve2X3](../../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/ifccompositecurve2x3/)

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

### setCrossSectionPositions(IfcCollection&lt;IfcAxis2Placement3D2X3&gt;) {#setcrosssectionpositions}

```java
public final void setCrossSectionPositions(IfcCollection<IfcAxis2Placement3D2X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcAxis2Placement3D2X3> |  |

### setCrossSections(IfcCollection&lt;IfcProfileDef2X3&gt;) {#setcrosssections}

```java
public final void setCrossSections(IfcCollection<IfcProfileDef2X3> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcProfileDef2X3> |  |

### setSpineCurve(IfcCompositeCurve2X3) {#setspinecurve}

```java
public final void setSpineCurve(IfcCompositeCurve2X3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCompositeCurve2X3 |  |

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

* class [IfcGeometricRepresentationItem2X3](../ifcgeometricrepresentationitem2x3/)
* namespace [com.aspose.cad.fileformats.ifc.ifc2x3.entities](../../com.aspose.cad.fileformats.ifc.ifc2x3.entities/)
* assembly [Aspose.CAD](../../)

