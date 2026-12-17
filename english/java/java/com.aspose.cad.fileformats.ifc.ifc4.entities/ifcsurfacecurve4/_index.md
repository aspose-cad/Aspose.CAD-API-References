---
title: "IfcSurfaceCurve4 Class"
linktitle: "IfcSurfaceCurve4"
articleTitle: "IfcSurfaceCurve4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcSurfaceCurve4 class. IfcSurfaceCurve"
type: docs
weight: 6730
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcsurfacecurve4/"
keywords: "IfcSurfaceCurve4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcSurfaceCurve4 class

IfcSurfaceCurve

```java
public class IfcSurfaceCurve4 extends IfcCurve4
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcSurfaceCurve4](#constructor)() | Initializes a new instance of the IfcSurfaceCurve4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAssociatedGeometry](#getassociatedgeometry)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getCurve3D](#getcurve3d)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLayerAssignment](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationitem4/#getlayerassignment)() |  |
| [getMasterRepresentation](#getmasterrepresentation)() |  |
| [getStyledByItem](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationitem4/#getstyledbyitem)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setAssociatedGeometry](#setassociatedgeometry)(IfcCollection&lt;IfcPcurve4&gt;) |  |
| [setCurve3D](#setcurve3d)(IfcCurve4) |  |
| [setMasterRepresentation](#setmasterrepresentation)(IfcPreferredSurfaceCurveRepresentation4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcSurfaceCurve4() {#constructor}

Initializes a new instance of the IfcSurfaceCurve4 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAssociatedGeometry() {#getassociatedgeometry}

```java
public final IfcCollection<IfcPcurve4> getAssociatedGeometry()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPcurve4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcpcurve4/)>

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCurve3D() {#getcurve3d}

```java
public final IfcCurve4 getCurve3D()
```

**Returns:** [IfcCurve4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifccurve4/)

### getMasterRepresentation() {#getmasterrepresentation}

```java
public final IfcPreferredSurfaceCurveRepresentation4 getMasterRepresentation()
```

**Returns:** [IfcPreferredSurfaceCurveRepresentation4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcpreferredsurfacecurverepresentation4/)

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

### setAssociatedGeometry(IfcCollection&lt;IfcPcurve4&gt;) {#setassociatedgeometry}

```java
public final void setAssociatedGeometry(IfcCollection<IfcPcurve4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcPcurve4> |  |

### setCurve3D(IfcCurve4) {#setcurve3d}

```java
public final void setCurve3D(IfcCurve4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCurve4 |  |

### setMasterRepresentation(IfcPreferredSurfaceCurveRepresentation4) {#setmasterrepresentation}

```java
public final void setMasterRepresentation(IfcPreferredSurfaceCurveRepresentation4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcPreferredSurfaceCurveRepresentation4 |  |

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

* class [IfcCurve4](../ifccurve4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

