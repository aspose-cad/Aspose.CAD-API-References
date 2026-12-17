---
title: "StepLine Class"
linktitle: "StepLine"
articleTitle: "StepLine"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stp.items.StepLine class. Line class for STP file."
type: docs
weight: 590
url: "/java/com.aspose.cad.fileformats.stp.items/stepline/"
keywords: "StepLine, com.aspose.cad.fileformats.stp.items, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StepLine class

Line class for STP file.

```java
public class StepLine extends StepCurve
```

## Constructors

| Name | Description |
| --- | --- |
| [StepLine](#constructor)(String, StepCartesianPoint, StepVector) | Initializes a new instance of the StepLine class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [equals](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#equals)(StepRepresentationItem) |  |
| static [fromPoints](#frompoints)(double, double, double, double, double, double) |  |
| [getArea](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getarea)() | Returns the area of the entity. |
| [getChilds](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getItemType](#getitemtype)() |  |
| [getLength](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getlength)() | Returns the length of the entity. |
| [getName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getname)() |  |
| [getPoint](#getpoint)() |  |
| [getUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getuid)() |  |
| [getVector](#getvector)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setname)(String) |  |
| [setPoint](#setpoint)(StepCartesianPoint) |  |
| [setUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setuid)(int) |  |
| [setVector](#setvector)(StepVector) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StepLine(String, StepCartesianPoint, StepVector) {#constructor}

Initializes a new instance of the StepLine class.

| Parameter | Type | Description |
| --- | --- | --- |
| label | String |  |
| point | StepCartesianPoint |  |
| vector | StepVector |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### fromPoints(double, double, double, double, double, double) {#frompoints}

```java
public static StepLine fromPoints(double x1, double y1, double z1, double x2, double y2, double z2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x1 | double |  |
| y1 | double |  |
| z1 | double |  |
| x2 | double |  |
| y2 | double |  |
| z2 | double |  |

**Returns:** [StepLine](../../../com.aspose.cad.fileformats.stp.items/stepline/)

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

### getPoint() {#getpoint}

```java
public final StepCartesianPoint getPoint()
```

**Returns:** [StepCartesianPoint](../../../com.aspose.cad.fileformats.stp.items/stepcartesianpoint/)

### getVector() {#getvector}

```java
public final StepVector getVector()
```

**Returns:** [StepVector](../../../com.aspose.cad.fileformats.stp.items/stepvector/)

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

### setPoint(StepCartesianPoint) {#setpoint}

```java
public final void setPoint(StepCartesianPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StepCartesianPoint |  |

### setVector(StepVector) {#setvector}

```java
public final void setVector(StepVector value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StepVector |  |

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

* class [StepCurve](../stepcurve/)
* namespace [com.aspose.cad.fileformats.stp.items](../../com.aspose.cad.fileformats.stp.items/)
* assembly [Aspose.CAD](../../)

