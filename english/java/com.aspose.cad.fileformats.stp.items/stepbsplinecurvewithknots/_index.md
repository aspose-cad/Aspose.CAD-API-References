---
title: "StepBSplineCurveWithKnots Class"
linktitle: "StepBSplineCurveWithKnots"
articleTitle: "StepBSplineCurveWithKnots"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stp.items.StepBSplineCurveWithKnots class. BSplineCurveWithKnots class for STP file."
type: docs
weight: 90
url: "/java/com.aspose.cad.fileformats.stp.items/stepbsplinecurvewithknots/"
keywords: "StepBSplineCurveWithKnots, com.aspose.cad.fileformats.stp.items, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StepBSplineCurveWithKnots class

BSplineCurveWithKnots class for STP file.

```java
public class StepBSplineCurveWithKnots extends StepBSplineCurve
```

## Constructors

| Name | Description |
| --- | --- |
| [StepBSplineCurveWithKnots](#constructor)(String, List&lt;StepCartesianPoint&gt;) | Initializes a new instance of the StepBSplineCurveWithKnots class. |
| [StepBSplineCurveWithKnots](#constructor_1)(String, StepCartesianPoint...) | Initializes a new instance of the StepBSplineCurveWithKnots class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [equals](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#equals)(StepRepresentationItem) |  |
| [getArea](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getarea)() | Returns the area of the entity. |
| [getChilds](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getClosedCurve](../../com.aspose.cad.fileformats.stp.items/stepbsplinecurve/#getclosedcurve)() |  |
| [getControlPointsList](../../com.aspose.cad.fileformats.stp.items/stepbsplinecurve/#getcontrolpointslist)() |  |
| [getCurveForm](../../com.aspose.cad.fileformats.stp.items/stepbsplinecurve/#getcurveform)() |  |
| [getDegree](../../com.aspose.cad.fileformats.stp.items/stepbsplinecurve/#getdegree)() |  |
| [getId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getItemType](#getitemtype)() |  |
| [getKnotMultiplicities](#getknotmultiplicities)() |  |
| [getKnotSpec](#getknotspec)() |  |
| [getKnots](#getknots)() |  |
| [getLength](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getlength)() | Returns the length of the entity. |
| [getName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getname)() |  |
| [getSelfIntersect](../../com.aspose.cad.fileformats.stp.items/stepbsplinecurve/#getselfintersect)() |  |
| [getUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getuid)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setClosedCurve](../../com.aspose.cad.fileformats.stp.items/stepbsplinecurve/#setclosedcurve)(boolean) |  |
| [setCurveForm](../../com.aspose.cad.fileformats.stp.items/stepbsplinecurve/#setcurveform)(StepBSplineCurveForm) |  |
| [setDegree](../../com.aspose.cad.fileformats.stp.items/stepbsplinecurve/#setdegree)(int) |  |
| [setKnotSpec](#setknotspec)(StepKnotType) |  |
| [setName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setname)(String) |  |
| [setSelfIntersect](../../com.aspose.cad.fileformats.stp.items/stepbsplinecurve/#setselfintersect)(boolean) |  |
| [setUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setuid)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StepBSplineCurveWithKnots(String, List&lt;StepCartesianPoint&gt;) {#constructor}

Initializes a new instance of the StepBSplineCurveWithKnots class.

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |
| controlPoints | List<StepCartesianPoint> |  |

### StepBSplineCurveWithKnots(String, StepCartesianPoint...) {#constructor_1}

Initializes a new instance of the StepBSplineCurveWithKnots class.

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |
| controlPoints | StepCartesianPoint... |  |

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

### getItemType() {#getitemtype}

```java
public StepItemType getItemType()
```

**Returns:** [StepItemType](../../com.aspose.cad.fileformats.stp.items/stepitemtype/)

### getKnotMultiplicities() {#getknotmultiplicities}

```java
public final List<Integer> getKnotMultiplicities()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Integer](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html)>

### getKnotSpec() {#getknotspec}

```java
public final StepKnotType getKnotSpec()
```

**Returns:** [StepKnotType](../../com.aspose.cad.fileformats.stp.items/stepknottype/)

### getKnots() {#getknots}

```java
public final List<Double> getKnots()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html)>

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

### setKnotSpec(StepKnotType) {#setknotspec}

```java
public final void setKnotSpec(StepKnotType value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StepKnotType |  |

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

* class [StepBSplineCurve](../stepbsplinecurve/)
* namespace [com.aspose.cad.fileformats.stp.items](../../com.aspose.cad.fileformats.stp.items/)
* assembly [Aspose.CAD](../../)

