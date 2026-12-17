---
title: "DgnCircle Class"
linktitle: "DgnCircle"
articleTitle: "DgnCircle"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.DgnCircle class. Represents circle"
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.dgn/dgncircle/"
keywords: "DgnCircle, com.aspose.cad.fileformats.dgn, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DgnCircle class

Represents circle

```java
public class DgnCircle extends DgnArcBasedElement
```

## Constructors

| Name | Description |
| --- | --- |
| [DgnCircle](#constructor)(DgnPoint, double, DgnQuaternion) | Initializes a new instance of the `DgnCircle` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getCenter](#getcenter)() | Returns center point of circle |
| [getChilds](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getId](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getMaxPoint](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnarcbasedelement/#getmaxpoint)() | Returns the max point of object. |
| [getMetadata](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getmetadata)() | Returns element metadata |
| [getMinPoint](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnarcbasedelement/#getminpoint)() | Returns the min point of object. |
| [getOrigin](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnarcbasedelement/#getorigin)() | Returns Origin of ellipse |
| [getPrimaryAxis](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnarcbasedelement/#getprimaryaxis)() | Returns Primary axis length |
| [getQuaternionRotations](../../com.aspose.cad.fileformats.dgn.dgnelements/dgndrawingelementbasequaternion/#getquaternionrotations)() | Returns |
| [getRadius](#getradius)() | Returns radius of circle |
| [getRotation](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnarcbasedelement/#getrotation)() | Returns Counterclockwise rotation in degrees |
| [getSecondaryAxis](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnarcbasedelement/#getsecondaryaxis)() | Returns Secondary axis length |
| [getStartAngle](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnarcbasedelement/#getstartangle)() | Returns Start angle (degrees counterclockwise of primary axis) |
| [getSweepAngle](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnarcbasedelement/#getsweepangle)() | Returns Sweep angle (degrees) |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DgnCircle(DgnPoint, double, DgnQuaternion) {#constructor}

Initializes a new instance of the `DgnCircle` class.

| Parameter | Type | Description |
| --- | --- | --- |
| center | DgnPoint | The center. |
| radius | double | The radius. |
| quaternion | DgnQuaternion | The quaternion. |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getCenter() {#getcenter}

Returns center point of circle

```java
public DgnPoint getCenter()
```

**Returns:** The center.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getRadius() {#getradius}

Returns radius of circle

```java
public double getRadius()
```

**Returns:** The radius.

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

* class [DgnArcBasedElement](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnarcbasedelement/)
* namespace [com.aspose.cad.fileformats.dgn](../../com.aspose.cad.fileformats.dgn/)
* assembly [Aspose.CAD](../../)

