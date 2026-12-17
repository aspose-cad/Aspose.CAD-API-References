---
title: "StepBSplineSurface Class"
linktitle: "StepBSplineSurface"
articleTitle: "StepBSplineSurface"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stp.items.StepBSplineSurface class. BsplineSurface class for STP file."
type: docs
weight: 100
url: "/java/com.aspose.cad.fileformats.stp.items/stepbsplinesurface/"
keywords: "StepBSplineSurface, com.aspose.cad.fileformats.stp.items, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StepBSplineSurface class

BsplineSurface class for STP file.

```java
public class StepBSplineSurface extends StepSurface
```

## Constructors

| Name | Description |
| --- | --- |
| [StepBSplineSurface](#constructor)() | Initializes a new instance of the StepBSplineSurface class. |
| [StepBSplineSurface](#constructor_1)(String, IGenericEnumerable&lt;StepCartesianPoint&gt;) | Initializes a new instance of the StepBSplineSurface class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [equals](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#equals)(StepRepresentationItem) |  |
| [getArea](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getarea)() | Returns the area of the entity. |
| [getChilds](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getControlPointsList](#getcontrolpointslist)() |  |
| [getId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getItemType](#getitemtype)() |  |
| [getLength](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getlength)() | Returns the length of the entity. |
| [getName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getname)() |  |
| [getSelfIntersect](#getselfintersect)() |  |
| [getSurfaceForm](#getsurfaceform)() |  |
| [getUClosed](#getuclosed)() |  |
| [getUDegree](#getudegree)() |  |
| [getUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getuid)() |  |
| [getVClosed](#getvclosed)() |  |
| [getVDegree](#getvdegree)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setControlPointsList](#setcontrolpointslist)(List&lt;StepCartesianPoint[]&gt;) |  |
| [setName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setname)(String) |  |
| [setSelfIntersect](#setselfintersect)(boolean) |  |
| [setSurfaceForm](#setsurfaceform)(StepBSplineSurfaceForm) |  |
| [setUClosed](#setuclosed)(boolean) |  |
| [setUDegree](#setudegree)(int) |  |
| [setUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setuid)(int) |  |
| [setVClosed](#setvclosed)(boolean) |  |
| [setVDegree](#setvdegree)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StepBSplineSurface() {#constructor}

Initializes a new instance of the StepBSplineSurface class.

### StepBSplineSurface(String, IGenericEnumerable&lt;StepCartesianPoint&gt;) {#constructor_1}

Initializes a new instance of the StepBSplineSurface class.

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |
| controlPoints | IGenericEnumerable<StepCartesianPoint> |  |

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

### getControlPointsList() {#getcontrolpointslist}

```java
public final List<StepCartesianPoint[]> getControlPointsList()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[StepCartesianPoint](../../../com.aspose.cad.fileformats.stp.items/stepcartesianpoint/)[]>

### getItemType() {#getitemtype}

```java
public StepItemType getItemType()
```

**Returns:** [StepItemType](../../../com.aspose.cad.fileformats.stp.items/stepitemtype/)

### getSelfIntersect() {#getselfintersect}

```java
public final boolean getSelfIntersect()
```

**Returns:** boolean

### getSurfaceForm() {#getsurfaceform}

```java
public final StepBSplineSurfaceForm getSurfaceForm()
```

**Returns:** [StepBSplineSurfaceForm](../../../com.aspose.cad.fileformats.stp.items/stepbsplinesurfaceform/)

### getUClosed() {#getuclosed}

```java
public final boolean getUClosed()
```

**Returns:** boolean

### getUDegree() {#getudegree}

```java
public final int getUDegree()
```

**Returns:** int

### getVClosed() {#getvclosed}

```java
public final boolean getVClosed()
```

**Returns:** boolean

### getVDegree() {#getvdegree}

```java
public final int getVDegree()
```

**Returns:** int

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

### setControlPointsList(List&lt;StepCartesianPoint[]&gt;) {#setcontrolpointslist}

```java
public final void setControlPointsList(List<StepCartesianPoint[]> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<StepCartesianPoint[]> |  |

### setSelfIntersect(boolean) {#setselfintersect}

```java
public final void setSelfIntersect(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setSurfaceForm(StepBSplineSurfaceForm) {#setsurfaceform}

```java
public final void setSurfaceForm(StepBSplineSurfaceForm value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StepBSplineSurfaceForm |  |

### setUClosed(boolean) {#setuclosed}

```java
public final void setUClosed(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setUDegree(int) {#setudegree}

```java
public final void setUDegree(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setVClosed(boolean) {#setvclosed}

```java
public final void setVClosed(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

### setVDegree(int) {#setvdegree}

```java
public final void setVDegree(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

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

* class [StepSurface](../stepsurface/)
* namespace [com.aspose.cad.fileformats.stp.items](../../com.aspose.cad.fileformats.stp.items/)
* assembly [Aspose.CAD](../../)

