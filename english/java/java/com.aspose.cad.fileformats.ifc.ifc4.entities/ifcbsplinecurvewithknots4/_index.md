---
title: "IfcBSplineCurveWithKnots4 Class"
linktitle: "IfcBSplineCurveWithKnots4"
articleTitle: "IfcBSplineCurveWithKnots4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcBSplineCurveWithKnots4 class."
type: docs
weight: 360
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcbsplinecurvewithknots4/"
keywords: "IfcBSplineCurveWithKnots4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcBSplineCurveWithKnots4 class



```java
public class IfcBSplineCurveWithKnots4 extends IfcBSplineCurve4 implements com.aspose.cad_internal.fileformats.ifc.IIfcBezierCurve
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcBSplineCurveWithKnots4](#constructor)() | Initializes a new instance of the IfcBSplineCurveWithKnots4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getClosedCurve](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcbsplinecurve4/#getclosedcurve)() |  |
| [getControlPointsList](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcbsplinecurve4/#getcontrolpointslist)() |  |
| [getCurveForm](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcbsplinecurve4/#getcurveform)() |  |
| [getDegree](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcbsplinecurve4/#getdegree)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getKnotMultiplicities](#getknotmultiplicities)() |  |
| [getKnotSpec](#getknotspec)() |  |
| [getKnots](#getknots)() |  |
| [getLayerAssignment](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationitem4/#getlayerassignment)() |  |
| [getSelfIntersect](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcbsplinecurve4/#getselfintersect)() |  |
| [getStyledByItem](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationitem4/#getstyledbyitem)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setClosedCurve](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcbsplinecurve4/#setclosedcurve)(IfcLogical4) |  |
| [setControlPointsList](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcbsplinecurve4/#setcontrolpointslist)(IfcCollection&lt;IfcCartesianPoint4&gt;) |  |
| [setCurveForm](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcbsplinecurve4/#setcurveform)(IfcBSplineCurveForm4) |  |
| [setDegree](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcbsplinecurve4/#setdegree)(IfcInteger4) |  |
| [setKnotMultiplicities](#setknotmultiplicities)(IfcCollection&lt;IfcInteger4&gt;) |  |
| [setKnotSpec](#setknotspec)(IfcKnotType4) |  |
| [setKnots](#setknots)(IfcCollection&lt;IfcParameterValue4&gt;) |  |
| [setSelfIntersect](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcbsplinecurve4/#setselfintersect)(IfcLogical4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcBSplineCurveWithKnots4() {#constructor}

Initializes a new instance of the IfcBSplineCurveWithKnots4 class.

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

### getKnotMultiplicities() {#getknotmultiplicities}

```java
public final IfcCollection<IfcInteger4> getKnotMultiplicities()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcInteger4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcinteger4/)>

### getKnotSpec() {#getknotspec}

```java
public final IfcKnotType4 getKnotSpec()
```

**Returns:** [IfcKnotType4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcknottype4/)

### getKnots() {#getknots}

```java
public final IfcCollection<IfcParameterValue4> getKnots()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcParameterValue4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcparametervalue4/)>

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

### setKnotMultiplicities(IfcCollection&lt;IfcInteger4&gt;) {#setknotmultiplicities}

```java
public final void setKnotMultiplicities(IfcCollection<IfcInteger4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcInteger4> |  |

### setKnotSpec(IfcKnotType4) {#setknotspec}

```java
public final void setKnotSpec(IfcKnotType4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcKnotType4 |  |

### setKnots(IfcCollection&lt;IfcParameterValue4&gt;) {#setknots}

```java
public final void setKnots(IfcCollection<IfcParameterValue4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcParameterValue4> |  |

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

* class [IfcBSplineCurve4](../ifcbsplinecurve4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

