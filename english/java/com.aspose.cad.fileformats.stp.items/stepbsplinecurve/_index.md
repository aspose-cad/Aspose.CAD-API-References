---
title: "StepBSplineCurve Class"
linktitle: "StepBSplineCurve"
articleTitle: "StepBSplineCurve"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stp.items.StepBSplineCurve class. BSplineCurve class for STP file."
type: docs
weight: 70
url: "/java/com.aspose.cad.fileformats.stp.items/stepbsplinecurve/"
keywords: "StepBSplineCurve, com.aspose.cad.fileformats.stp.items, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StepBSplineCurve class

BSplineCurve class for STP file.

```java
public abstract class StepBSplineCurve extends StepBoundedCurve
```

## Constructors

| Name | Description |
| --- | --- |
| [StepBSplineCurve](#constructor)(String, List&lt;StepCartesianPoint&gt;) | Initializes a new instance of the StepBSplineCurve class. |
| [StepBSplineCurve](#constructor_1)(String, StepCartesianPoint...) | Initializes a new instance of the StepBSplineCurve class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [equals](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#equals)(StepRepresentationItem) |  |
| [getArea](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getarea)() | Returns the area of the entity. |
| [getChilds](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getClosedCurve](#getclosedcurve)() |  |
| [getControlPointsList](#getcontrolpointslist)() |  |
| [getCurveForm](#getcurveform)() |  |
| [getDegree](#getdegree)() |  |
| [getId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getid)() | Gets the unique identifier of an object inside a drawing. |
| abstract [getItemType](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getitemtype)() |  |
| [getLength](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getlength)() | Returns the length of the entity. |
| [getName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getname)() |  |
| [getSelfIntersect](#getselfintersect)() |  |
| [getUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getuid)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setClosedCurve](#setclosedcurve)(boolean) |  |
| [setCurveForm](#setcurveform)(StepBSplineCurveForm) |  |
| [setDegree](#setdegree)(int) |  |
| [setName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setname)(String) |  |
| [setSelfIntersect](#setselfintersect)(boolean) |  |
| [setUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setuid)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StepBSplineCurve(String, List&lt;StepCartesianPoint&gt;) {#constructor}

Initializes a new instance of the StepBSplineCurve class.

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |
| controlPoints | List<StepCartesianPoint> |  |

### StepBSplineCurve(String, StepCartesianPoint...) {#constructor_1}

Initializes a new instance of the StepBSplineCurve class.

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

### getClosedCurve() {#getclosedcurve}

```java
public final boolean getClosedCurve()
```

**Returns:** boolean

### getControlPointsList() {#getcontrolpointslist}

```java
public final List<StepCartesianPoint> getControlPointsList()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[StepCartesianPoint](../../com.aspose.cad.fileformats.stp.items/stepcartesianpoint/)>

### getCurveForm() {#getcurveform}

```java
public final StepBSplineCurveForm getCurveForm()
```

**Returns:** [StepBSplineCurveForm](../../com.aspose.cad.fileformats.stp.items/stepbsplinecurveform/)

### getDegree() {#getdegree}

```java
public final int getDegree()
```

**Returns:** int

### getSelfIntersect() {#getselfintersect}

```java
public final boolean getSelfIntersect()
```

**Returns:** boolean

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

### setClosedCurve(boolean) {#setclosedcurve}

```java
public final void setClosedCurve(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setCurveForm(StepBSplineCurveForm) {#setcurveform}

```java
public final void setCurveForm(StepBSplineCurveForm value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StepBSplineCurveForm |  |

### setDegree(int) {#setdegree}

```java
public final void setDegree(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setSelfIntersect(boolean) {#setselfintersect}

```java
public final void setSelfIntersect(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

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

* class [StepBoundedCurve](../stepboundedcurve/)
* namespace [com.aspose.cad.fileformats.stp.items](../../com.aspose.cad.fileformats.stp.items/)
* assembly [Aspose.CAD](../../)

