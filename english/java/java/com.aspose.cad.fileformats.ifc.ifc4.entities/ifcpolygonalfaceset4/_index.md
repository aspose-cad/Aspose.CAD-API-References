---
title: "IfcPolygonalFaceSet4 Class"
linktitle: "IfcPolygonalFaceSet4"
articleTitle: "IfcPolygonalFaceSet4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcPolygonalFaceSet4 class."
type: docs
weight: 4370
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcpolygonalfaceset4/"
keywords: "IfcPolygonalFaceSet4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcPolygonalFaceSet4 class



```java
public class IfcPolygonalFaceSet4 extends IfcTessellatedFaceSet4 implements com.aspose.cad_internal.fileformats.ifc.IIfcPolygonalFaceSet
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcPolygonalFaceSet4](#constructor)() | Initializes a new instance of the IfcPolygonalFaceSet4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getClosed](#getclosed)() |  |
| [getCoordinates](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctessellatedfaceset4/#getcoordinates)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getFaces](#getfaces)() |  |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLayerAssignment](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationitem4/#getlayerassignment)() |  |
| [getPnIndex](#getpnindex)() |  |
| [getStyledByItem](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationitem4/#getstyledbyitem)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setClosed](#setclosed)(IfcBoolean4) |  |
| [setCoordinates](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifctessellatedfaceset4/#setcoordinates)(IfcCartesianPointList3D4) |  |
| [setFaces](#setfaces)(IfcCollection&lt;IfcIndexedPolygonalFace4&gt;) |  |
| [setPnIndex](#setpnindex)(IfcCollection&lt;IfcPositiveInteger4&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcPolygonalFaceSet4() {#constructor}

Initializes a new instance of the IfcPolygonalFaceSet4 class.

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

### getClosed() {#getclosed}

```java
public final IfcBoolean4 getClosed()
```

**Returns:** [IfcBoolean4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcboolean4/)

### getFaces() {#getfaces}

```java
public final IfcCollection<IfcIndexedPolygonalFace4> getFaces()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcIndexedPolygonalFace4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcindexedpolygonalface4/)>

### getPnIndex() {#getpnindex}

```java
public final IfcCollection<IfcPositiveInteger4> getPnIndex()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcPositiveInteger4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcpositiveinteger4/)>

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

### setClosed(IfcBoolean4) {#setclosed}

```java
public final void setClosed(IfcBoolean4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcBoolean4 |  |

### setFaces(IfcCollection&lt;IfcIndexedPolygonalFace4&gt;) {#setfaces}

```java
public final void setFaces(IfcCollection<IfcIndexedPolygonalFace4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcIndexedPolygonalFace4> |  |

### setPnIndex(IfcCollection&lt;IfcPositiveInteger4&gt;) {#setpnindex}

```java
public final void setPnIndex(IfcCollection<IfcPositiveInteger4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcPositiveInteger4> |  |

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

* class [IfcTessellatedFaceSet4](../ifctessellatedfaceset4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

