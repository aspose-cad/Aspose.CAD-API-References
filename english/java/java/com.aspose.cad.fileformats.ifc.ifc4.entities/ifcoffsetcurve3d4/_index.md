---
title: "IfcOffsetCurve3D4 Class"
linktitle: "IfcOffsetCurve3D4"
articleTitle: "IfcOffsetCurve3D4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcOffsetCurve3D4 class."
type: docs
weight: 3960
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcoffsetcurve3d4/"
keywords: "IfcOffsetCurve3D4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcOffsetCurve3D4 class



```java
public class IfcOffsetCurve3D4 extends IfcCurve4 implements com.aspose.cad_internal.fileformats.ifc.IIfcOffsetCurve3D
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcOffsetCurve3D4](#constructor)() | Initializes a new instance of the IfcOffsetCurve3D4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBasisCurve](#getbasiscurve)() |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getDistance](#getdistance)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLayerAssignment](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationitem4/#getlayerassignment)() |  |
| [getRefDirection](#getrefdirection)() |  |
| [getSelfIntersect](#getselfintersect)() |  |
| [getStyledByItem](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationitem4/#getstyledbyitem)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setBasisCurve](#setbasiscurve)(IfcCurve4) |  |
| [setDistance](#setdistance)(IfcLengthMeasure4) |  |
| [setRefDirection](#setrefdirection)(IfcDirection4) |  |
| [setSelfIntersect](#setselfintersect)(IfcLogical4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcOffsetCurve3D4() {#constructor}

Initializes a new instance of the IfcOffsetCurve3D4 class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBasisCurve() {#getbasiscurve}

```java
public final IfcCurve4 getBasisCurve()
```

**Returns:** [IfcCurve4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifccurve4/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDistance() {#getdistance}

```java
public final IfcLengthMeasure4 getDistance()
```

**Returns:** [IfcLengthMeasure4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclengthmeasure4/)

### getRefDirection() {#getrefdirection}

```java
public final IfcDirection4 getRefDirection()
```

**Returns:** [IfcDirection4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcdirection4/)

### getSelfIntersect() {#getselfintersect}

```java
public final IfcLogical4 getSelfIntersect()
```

**Returns:** [IfcLogical4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclogical4/)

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

### setBasisCurve(IfcCurve4) {#setbasiscurve}

```java
public final void setBasisCurve(IfcCurve4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCurve4 |  |

### setDistance(IfcLengthMeasure4) {#setdistance}

```java
public final void setDistance(IfcLengthMeasure4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLengthMeasure4 |  |

### setRefDirection(IfcDirection4) {#setrefdirection}

```java
public final void setRefDirection(IfcDirection4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcDirection4 |  |

### setSelfIntersect(IfcLogical4) {#setselfintersect}

```java
public final void setSelfIntersect(IfcLogical4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLogical4 |  |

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

