---
title: "Cad3DPoint Class"
linktitle: "Cad3DPoint"
articleTitle: "Cad3DPoint"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadobjects.Cad3DPoint class. The Cad point."
type: docs
weight: 50
url: "/java/com.aspose.cad.fileformats.cad.cadobjects/cad3dpoint/"
keywords: "Cad3DPoint, com.aspose.cad.fileformats.cad.cadobjects, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Cad3DPoint class

The Cad point.

```java
public class Cad3DPoint extends Cad2DPoint
```

## Constructors

| Name | Description |
| --- | --- |
| [Cad3DPoint](#constructor)() | Initializes a new instance of the `Cad3DPoint` class. |
| [Cad3DPoint](#constructor_1)(double, double, double) | Initializes a new instance of the `Cad3DPoint` class. |
| [Cad3DPoint](#constructor_2)(double, double) | Initializes a new instance of the `Cad3DPoint` class. |

## Methods

| Name | Description |
| --- | --- |
| [distance](../../com.aspose.cad.fileformats.cad.cadobjects/cad2dpoint/#distance)(Cad2DPoint) | Distances the specified destination. |
| [equals](#equals)(Object) |  |
| [getApsPoint](../../com.aspose.cad.fileformats.cad.cadobjects/cad2dpoint/#getapspoint)() | Returns the aps point. |
| [getClass](#getclass)() |  |
| [getX](../../com.aspose.cad.fileformats.cad.cadobjects/cad2dpoint/#getx)() | Returns the x. |
| [getY](../../com.aspose.cad.fileformats.cad.cadobjects/cad2dpoint/#gety)() | Returns the y. |
| [getZ](#getz)() | Returns the z. |
| [hashCode](#hashcode)() | Return hash code for object. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Addition](#op_addition)(Cad3DPoint, Cad3DPoint) | Sum of two points |
| static [op_Multiply](#op_multiply)(Cad3DPoint, double) | Multiplication of a point and a scalar |
| static [op_Subtraction](#op_subtraction)(Cad3DPoint, Cad3DPoint) | Diff of two points |
| [setX](../../com.aspose.cad.fileformats.cad.cadobjects/cad2dpoint/#setx)(double) | Sets the x. |
| [setY](../../com.aspose.cad.fileformats.cad.cadobjects/cad2dpoint/#sety)(double) | Sets the y. |
| [setZ](#setz)(double) | Sets the z. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Cad3DPoint() {#constructor}

Initializes a new instance of the [`Cad3DPoint`](../cad3dpoint/) class.

### Cad3DPoint(double, double, double) {#constructor_1}

Initializes a new instance of the [`Cad3DPoint`](../cad3dpoint/) class.

| Parameter | Type | Description |
| --- | --- | --- |
| x | double | The x ordinate. |
| y | double | The y ordinate. |
| z | double | The z ordinate. |

### Cad3DPoint(double, double) {#constructor_2}

Initializes a new instance of the [`Cad3DPoint`](../cad3dpoint/) class.

| Parameter | Type | Description |
| --- | --- | --- |
| x | double | The pointX. |
| y | double | The point Y. |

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

### getZ() {#getz}

Returns the z.

```java
public final double getZ()
```

**Returns:** the z.

### hashCode() {#hashcode}

Return hash code for object.

```java
public int hashCode()
```

**Returns:** Hash value.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Addition(Cad3DPoint, Cad3DPoint) {#op_addition}

Sum of two points

```java
public static Cad3DPoint op_Addition(Cad3DPoint pt1, Cad3DPoint pt2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pt1 | Cad3DPoint | The first point |
| pt2 | Cad3DPoint | The second point |

**Returns:** Returns the sum

### op_Multiply(Cad3DPoint, double) {#op_multiply}

Multiplication of a point and a scalar

```java
public static Cad3DPoint op_Multiply(Cad3DPoint pt, double sc)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pt | Cad3DPoint | The point |
| sc | double | The scalar |

**Returns:** Returns the sum

### op_Subtraction(Cad3DPoint, Cad3DPoint) {#op_subtraction}

Diff of two points

```java
public static Cad3DPoint op_Subtraction(Cad3DPoint pt1, Cad3DPoint pt2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pt1 | Cad3DPoint | The first point |
| pt2 | Cad3DPoint | The second point |

**Returns:** Returns the diff

### setZ(double) {#setz}

Sets the z.

```java
public final void setZ(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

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

* class [Cad2DPoint](../cad2dpoint/)
* namespace [com.aspose.cad.fileformats.cad.cadobjects](../../com.aspose.cad.fileformats.cad.cadobjects/)
* assembly [Aspose.CAD](../../)

