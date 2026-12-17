---
title: "IfcBSplineCurve4 Class"
linktitle: "IfcBSplineCurve4"
articleTitle: "IfcBSplineCurve4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.ifc.ifc4.entities.IfcBSplineCurve4 class."
type: docs
weight: 350
url: "/java/com.aspose.cad.fileformats.ifc.ifc4.entities/ifcbsplinecurve4/"
keywords: "IfcBSplineCurve4, com.aspose.cad.fileformats.ifc.ifc4.entities, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## IfcBSplineCurve4 class



```java
public class IfcBSplineCurve4 extends IfcBoundedCurve4 implements com.aspose.cad_internal.fileformats.ifc.IIfcBSplineCurve
```

## Constructors

| Name | Description |
| --- | --- |
| [IfcBSplineCurve4](#constructor)() | Initializes a new instance of the IfcBSplineCurve4 class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getClosedCurve](#getclosedcurve)() |  |
| [getControlPointsList](#getcontrolpointslist)() |  |
| [getCurveForm](#getcurveform)() |  |
| [getDegree](#getdegree)() |  |
| [getEntityLabel](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getentitylabel)() | Returns the entity label. Each entity has its label, which is unique and represents it in the file |
| [getId](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getLayerAssignment](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationitem4/#getlayerassignment)() |  |
| [getSelfIntersect](#getselfintersect)() |  |
| [getStyledByItem](../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifcrepresentationitem4/#getstyledbyitem)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_equality)(IfcEntityBase, IfcEntityBase) | Implements the operator ==. Used to compare two entities for equal |
| static [op_Inequality](../../com.aspose.cad.fileformats.ifc/ifcentitybase/#op_inequality)(IfcEntityBase, IfcEntityBase) | Implements the operator !=. Used to compare two entities to does not equal |
| [setClosedCurve](#setclosedcurve)(IfcLogical4) |  |
| [setControlPointsList](#setcontrolpointslist)(IfcCollection&lt;IfcCartesianPoint4&gt;) |  |
| [setCurveForm](#setcurveform)(IfcBSplineCurveForm4) |  |
| [setDegree](#setdegree)(IfcInteger4) |  |
| [setSelfIntersect](#setselfintersect)(IfcLogical4) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### IfcBSplineCurve4() {#constructor}

Initializes a new instance of the IfcBSplineCurve4 class.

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

### getClosedCurve() {#getclosedcurve}

```java
public final IfcLogical4 getClosedCurve()
```

**Returns:** [IfcLogical4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifclogical4/)

### getControlPointsList() {#getcontrolpointslist}

```java
public final IfcCollection<IfcCartesianPoint4> getControlPointsList()
```

**Returns:** [IfcCollection](../../../com.aspose.cad.fileformats.ifc/ifccollection/)<[IfcCartesianPoint4](../../../com.aspose.cad.fileformats.ifc.ifc4.entities/ifccartesianpoint4/)>

### getCurveForm() {#getcurveform}

```java
public final IfcBSplineCurveForm4 getCurveForm()
```

**Returns:** [IfcBSplineCurveForm4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcbsplinecurveform4/)

### getDegree() {#getdegree}

```java
public final IfcInteger4 getDegree()
```

**Returns:** [IfcInteger4](../../../com.aspose.cad.fileformats.ifc.ifc4.types/ifcinteger4/)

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

### setClosedCurve(IfcLogical4) {#setclosedcurve}

```java
public final void setClosedCurve(IfcLogical4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcLogical4 |  |

### setControlPointsList(IfcCollection&lt;IfcCartesianPoint4&gt;) {#setcontrolpointslist}

```java
public final void setControlPointsList(IfcCollection<IfcCartesianPoint4> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcCollection<IfcCartesianPoint4> |  |

### setCurveForm(IfcBSplineCurveForm4) {#setcurveform}

```java
public final void setCurveForm(IfcBSplineCurveForm4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcBSplineCurveForm4 |  |

### setDegree(IfcInteger4) {#setdegree}

```java
public final void setDegree(IfcInteger4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IfcInteger4 |  |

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

* class [IfcBoundedCurve4](../ifcboundedcurve4/)
* namespace [com.aspose.cad.fileformats.ifc.ifc4.entities](../../com.aspose.cad.fileformats.ifc.ifc4.entities/)
* assembly [Aspose.CAD](../../)

