---
title: "StepEdgeCurve Class"
linktitle: "StepEdgeCurve"
articleTitle: "StepEdgeCurve"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stp.items.StepEdgeCurve class. EdgeCurve class for STP file."
type: docs
weight: 380
url: "/java/com.aspose.cad.fileformats.stp.items/stepedgecurve/"
keywords: "StepEdgeCurve, com.aspose.cad.fileformats.stp.items, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StepEdgeCurve class

EdgeCurve class for STP file.

```java
public class StepEdgeCurve extends StepEdge
```

## Constructors

| Name | Description |
| --- | --- |
| [StepEdgeCurve](#constructor)(String, StepVertexPoint, StepVertexPoint, StepCurve, boolean) | Initializes a new instance of the StepEdgeCurve class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [equals](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#equals)(StepRepresentationItem) |  |
| [getArea](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getarea)() | Returns the area of the entity. |
| [getChilds](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getEdgeEnd](../../com.aspose.cad.fileformats.stp.items/stepedge/#getedgeend)() |  |
| [getEdgeGeometry](#getedgegeometry)() |  |
| [getEdgeStart](../../com.aspose.cad.fileformats.stp.items/stepedge/#getedgestart)() |  |
| [getId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getItemType](#getitemtype)() |  |
| [getLength](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getlength)() | Returns the length of the entity. |
| [getName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getname)() |  |
| [getSameSense](#getsamesense)() |  |
| [getUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getuid)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setEdgeEnd](../../com.aspose.cad.fileformats.stp.items/stepedge/#setedgeend)(StepVertexPoint) |  |
| [setEdgeGeometry](#setedgegeometry)(StepCurve) |  |
| [setEdgeStart](../../com.aspose.cad.fileformats.stp.items/stepedge/#setedgestart)(StepVertexPoint) |  |
| [setName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setname)(String) |  |
| [setSameSense](#setsamesense)(boolean) |  |
| [setUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setuid)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StepEdgeCurve(String, StepVertexPoint, StepVertexPoint, StepCurve, boolean) {#constructor}

Initializes a new instance of the StepEdgeCurve class.

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |
| edgeStart | StepVertexPoint |  |
| edgeEnd | StepVertexPoint |  |
| edgeGeometry | StepCurve |  |
| isSameSense | boolean |  |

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

### getEdgeGeometry() {#getedgegeometry}

```java
public final StepCurve getEdgeGeometry()
```

**Returns:** [StepCurve](../../../com.aspose.cad.fileformats.stp.items/stepcurve/)

### getItemType() {#getitemtype}

```java
public StepItemType getItemType()
```

**Returns:** [StepItemType](../../../com.aspose.cad.fileformats.stp.items/stepitemtype/)

### getSameSense() {#getsamesense}

```java
public final boolean getSameSense()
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

### setEdgeGeometry(StepCurve) {#setedgegeometry}

```java
public final void setEdgeGeometry(StepCurve value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StepCurve |  |

### setSameSense(boolean) {#setsamesense}

```java
public final void setSameSense(boolean value)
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

* class [StepEdge](../stepedge/)
* namespace [com.aspose.cad.fileformats.stp.items](../../com.aspose.cad.fileformats.stp.items/)
* assembly [Aspose.CAD](../../)

