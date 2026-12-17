---
title: "DgnArcBasedElement Class"
linktitle: "DgnArcBasedElement"
articleTitle: "DgnArcBasedElement"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.dgnelements.DgnArcBasedElement class. Represents base class for arc-based elements"
type: docs
weight: 30
url: "/java/com.aspose.cad.fileformats.dgn.dgnelements/dgnarcbasedelement/"
keywords: "DgnArcBasedElement, com.aspose.cad.fileformats.dgn.dgnelements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DgnArcBasedElement class

Represents base class for arc-based elements

```java
public abstract class DgnArcBasedElement extends DgnDrawingElementBaseQuaternion
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getId](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getMaxPoint](#getmaxpoint)() | Returns the max point of object. |
| [getMetadata](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getmetadata)() | Returns element metadata |
| [getMinPoint](#getminpoint)() | Returns the min point of object. |
| [getOrigin](#getorigin)() | Returns Origin of ellipse |
| [getPrimaryAxis](#getprimaryaxis)() | Returns Primary axis length |
| [getQuaternionRotations](../../com.aspose.cad.fileformats.dgn.dgnelements/dgndrawingelementbasequaternion/#getquaternionrotations)() | Returns |
| [getRotation](#getrotation)() | Returns Counterclockwise rotation in degrees |
| [getSecondaryAxis](#getsecondaryaxis)() | Returns Secondary axis length |
| [getStartAngle](#getstartangle)() | Returns Start angle (degrees counterclockwise of primary axis) |
| [getSweepAngle](#getsweepangle)() | Returns Sweep angle (degrees) |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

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

### getMaxPoint() {#getmaxpoint}

Returns the max point of object.

```java
public Cad3DPoint getMaxPoint()
```

**Returns:** Max point of object.

### getMinPoint() {#getminpoint}

Returns the min point of object.

```java
public Cad3DPoint getMinPoint()
```

**Returns:** Min point of object.

### getOrigin() {#getorigin}

Returns Origin of ellipse

```java
public DgnPoint getOrigin()
```

**Returns:** origin of ellipse.

### getPrimaryAxis() {#getprimaryaxis}

Returns Primary axis length

```java
public double getPrimaryAxis()
```

**Returns:** primary axis length.

### getRotation() {#getrotation}

Returns Counterclockwise rotation in degrees

```java
public double getRotation()
```

**Returns:** counterclockwise rotation in degrees.

### getSecondaryAxis() {#getsecondaryaxis}

Returns Secondary axis length

```java
public double getSecondaryAxis()
```

**Returns:** secondary axis length.

### getStartAngle() {#getstartangle}

Returns Start angle (degrees counterclockwise of primary axis)

```java
public double getStartAngle()
```

**Returns:** start angle (degrees counterclockwise of primary axis).

### getSweepAngle() {#getsweepangle}

Returns Sweep angle (degrees)

```java
public double getSweepAngle()
```

**Returns:** sweep angle (degrees).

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

* class [DgnDrawingElementBaseQuaternion](../dgndrawingelementbasequaternion/)
* namespace [com.aspose.cad.fileformats.dgn.dgnelements](../../com.aspose.cad.fileformats.dgn.dgnelements/)
* assembly [Aspose.CAD](../../)

