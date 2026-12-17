---
title: "StepRationalBSplineSurface Class"
linktitle: "StepRationalBSplineSurface"
articleTitle: "StepRationalBSplineSurface"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stp.items.StepRationalBSplineSurface class. RationalBSplineSurface class for STP file."
type: docs
weight: 770
url: "/java/com.aspose.cad.fileformats.stp.items/steprationalbsplinesurface/"
keywords: "StepRationalBSplineSurface, com.aspose.cad.fileformats.stp.items, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StepRationalBSplineSurface class

RationalBSplineSurface class for STP file.

```java
public class StepRationalBSplineSurface extends StepBSplineSurface
```

## Constructors

| Name | Description |
| --- | --- |
| [StepRationalBSplineSurface](#constructor)() | Initializes a new instance of the StepRationalBSplineSurface class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [equals](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#equals)(StepRepresentationItem) |  |
| [getArea](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getarea)() | Returns the area of the entity. |
| [getChilds](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getControlPointsList](../../com.aspose.cad.fileformats.stp.items/stepbsplinesurface/#getcontrolpointslist)() |  |
| [getId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getItemType](#getitemtype)() |  |
| [getLength](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getlength)() | Returns the length of the entity. |
| [getName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getname)() |  |
| [getSelfIntersect](../../com.aspose.cad.fileformats.stp.items/stepbsplinesurface/#getselfintersect)() |  |
| [getSurfaceForm](../../com.aspose.cad.fileformats.stp.items/stepbsplinesurface/#getsurfaceform)() |  |
| [getUClosed](../../com.aspose.cad.fileformats.stp.items/stepbsplinesurface/#getuclosed)() |  |
| [getUDegree](../../com.aspose.cad.fileformats.stp.items/stepbsplinesurface/#getudegree)() |  |
| [getUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getuid)() |  |
| [getVClosed](../../com.aspose.cad.fileformats.stp.items/stepbsplinesurface/#getvclosed)() |  |
| [getVDegree](../../com.aspose.cad.fileformats.stp.items/stepbsplinesurface/#getvdegree)() |  |
| [getWeightsData](#getweightsdata)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setControlPointsList](../../com.aspose.cad.fileformats.stp.items/stepbsplinesurface/#setcontrolpointslist)(List&lt;StepCartesianPoint[]&gt;) |  |
| [setName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setname)(String) |  |
| [setSelfIntersect](../../com.aspose.cad.fileformats.stp.items/stepbsplinesurface/#setselfintersect)(boolean) |  |
| [setSurfaceForm](../../com.aspose.cad.fileformats.stp.items/stepbsplinesurface/#setsurfaceform)(StepBSplineSurfaceForm) |  |
| [setUClosed](../../com.aspose.cad.fileformats.stp.items/stepbsplinesurface/#setuclosed)(boolean) |  |
| [setUDegree](../../com.aspose.cad.fileformats.stp.items/stepbsplinesurface/#setudegree)(int) |  |
| [setUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setuid)(int) |  |
| [setVClosed](../../com.aspose.cad.fileformats.stp.items/stepbsplinesurface/#setvclosed)(boolean) |  |
| [setVDegree](../../com.aspose.cad.fileformats.stp.items/stepbsplinesurface/#setvdegree)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StepRationalBSplineSurface() {#constructor}

Initializes a new instance of the StepRationalBSplineSurface class.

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

**Returns:** [StepItemType](../../../com.aspose.cad.fileformats.stp.items/stepitemtype/)

### getWeightsData() {#getweightsdata}

```java
public final List<double[]> getWeightsData()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<double[]>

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

* class [StepBSplineSurface](../stepbsplinesurface/)
* namespace [com.aspose.cad.fileformats.stp.items](../../com.aspose.cad.fileformats.stp.items/)
* assembly [Aspose.CAD](../../)

