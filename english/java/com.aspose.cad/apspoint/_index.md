---
title: "ApsPoint Class"
linktitle: "ApsPoint"
articleTitle: "ApsPoint"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.ApsPoint class. ApsPoint class"
type: docs
weight: 30
url: "/java/com.aspose.cad/apspoint/"
keywords: "ApsPoint, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ApsPoint class

ApsPoint class

```java
public class ApsPoint
```

## Constructors

| Name | Description |
| --- | --- |
| [ApsPoint](#constructor)() | Initializes a new instance of the `ApsPoint` class. |
| [ApsPoint](#constructor_1)(double, double) | Initializes a new instance of the `ApsPoint` class. |
| [ApsPoint](#constructor_2)(double, double, double) | Initializes a new instance of the `ApsPoint` class. |
| [ApsPoint](#constructor_3)(ApsPoint) | Initializes a new instance of the ApsPoint class. |

## Methods

| Name | Description |
| --- | --- |
| [CloneTo](#cloneto)(ApsPoint) |  |
| static [crossProduct](#crossproduct)(ApsPoint, ApsPoint) | Calculates the cross product. |
| static [crossProductNN](#crossproductnn)(ApsPoint, ApsPoint) | Calculates the non-normalized cross product. |
| static [dotProduct](#dotproduct)(ApsPoint, ApsPoint) | Calculates the dot product of two points. |
| [equals](#equals)(Object) | Determines whether the specified is equal to this instance. |
| static [fromPointFsArray](#frompointfsarray)(PointF[]) | To the points list. |
| [getClass](#getclass)() |  |
| static [getEmpty](#getempty)() | The empty |
| [getX](#getx)() | Returns the x. |
| [getY](#gety)() | Returns the y. |
| [getZ](#getz)() | Returns the z. |
| [hashCode](#hashcode)() | Returns a hash code for this instance. |
| [isEmpty](#isempty)() | Returns a value indicating whether this instance is empty. |
| static [length](#length)(ApsPoint) | Calculates the length of point as vector. |
| static [normalize](#normalize)(ApsPoint) | Normalizes the vector. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Addition](#op_addition)(ApsPoint, ApsPoint) | Gets the sum of two points. |
| static [op_Division](#op_division)(ApsPoint, double) | Divides all coordinates by number. |
| static [op_Multiply](#op_multiply)(ApsPoint, double) | Multiplies all coordinates by number. |
| static [op_Subtraction](#op_subtraction)(ApsPoint, ApsPoint) | Gets the difference between points. |
| [projectOntoPlane](#projectontoplane)(ApsPoint, ApsPoint) | Calculates the ortogonal projection of current point onto the plane. |
| [roughAngleBetween](#roughanglebetween)(ApsPoint) | Calculates angle in radians between current vector and vector a. |
| [setX](#setx)(double) | Sets the x. |
| [setY](#sety)(double) | Sets the y. |
| [setZ](#setz)(double) | Sets the z. |
| [toPointF](#topointf)() | To the point f. |
| [toString](#tostring)() |  |
| static [to_ApsPoint](#to_apspoint)(PointF) | Performs an explicit conversion from `PointF` to `ApsPoint`. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### ApsPoint() {#constructor}

Initializes a new instance of the `ApsPoint` class.

### ApsPoint(double, double) {#constructor_1}

Initializes a new instance of the `ApsPoint` class.

| Parameter | Type | Description |
| --- | --- | --- |
| x | double | The x. |
| y | double | The y. |

### ApsPoint(double, double, double) {#constructor_2}

Initializes a new instance of the `ApsPoint` class.

| Parameter | Type | Description |
| --- | --- | --- |
| x | double | The x. |
| y | double | The y. |
| z | double | The z. |

### ApsPoint(ApsPoint) {#constructor_3}

Initializes a new instance of the ApsPoint class.

| Parameter | Type | Description |
| --- | --- | --- |
| point | ApsPoint |  |

### CloneTo(ApsPoint) {#cloneto}

```java
public void CloneTo(ApsPoint that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | ApsPoint |  |

### crossProduct(ApsPoint, ApsPoint) {#crossproduct}

Calculates the cross product.

```java
public static ApsPoint crossProduct(ApsPoint point1, ApsPoint point2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | ApsPoint | First point. |
| point2 | ApsPoint | Second point. |

**Returns:** Cross product point.

### crossProductNN(ApsPoint, ApsPoint) {#crossproductnn}

Calculates the non-normalized cross product.

```java
public static ApsPoint crossProductNN(ApsPoint point1, ApsPoint point2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | ApsPoint | First point. |
| point2 | ApsPoint | Second point. |

**Returns:** Cross product point.

### dotProduct(ApsPoint, ApsPoint) {#dotproduct}

Calculates the dot product of two points.

```java
public static double dotProduct(ApsPoint point1, ApsPoint point2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | ApsPoint | First point. |
| point2 | ApsPoint | Second point. |

**Returns:** Dot product.

### equals(Object) {#equals}

Determines whether the specified is equal to this instance.

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | The to compare with this instance. |

**Returns:** `true` if the specified is equal to this instance; otherwise, `false`.

### fromPointFsArray(PointF[]) {#frompointfsarray}

To the points list.

```java
public static ApsPoint[] fromPointFsArray(PointF[] points)
```

| Parameter | Type | Description |
| --- | --- | --- |
| points | PointF[] | The points. |

**Returns:** the converted APS point array

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getEmpty() {#getempty}

The empty

```java
public static final ApsPoint getEmpty()
```

**Returns:** the empty.

### getX() {#getx}

Returns the x.

```java
public final double getX()
```

**Returns:** The x.

### getY() {#gety}

Returns the y.

```java
public final double getY()
```

**Returns:** The y.

### getZ() {#getz}

Returns the z.

```java
public final double getZ()
```

**Returns:** The z.

### hashCode() {#hashcode}

Returns a hash code for this instance.

```java
public int hashCode()
```

**Returns:** A hash code for this instance, suitable for use in hashing algorithms and data structures like a hash table.

### isEmpty() {#isempty}

Returns a value indicating whether this instance is empty.

```java
public final boolean isEmpty()
```

**Returns:** `true` if this instance is empty; otherwise, `false`.

### length(ApsPoint) {#length}

Calculates the length of point as vector.

```java
public static double length(ApsPoint point)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | ApsPoint | Point. |

**Returns:** Length of vector.

### normalize(ApsPoint) {#normalize}

Normalizes the vector.

```java
public static ApsPoint normalize(ApsPoint point)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | ApsPoint | Point. |

**Returns:** Normalized vector.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Addition(ApsPoint, ApsPoint) {#op_addition}

Gets the sum of two points.

```java
public static ApsPoint op_Addition(ApsPoint point1, ApsPoint point2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | ApsPoint | First point. |
| point2 | ApsPoint | Second point. |

**Returns:** ApsPoint as sum of two points.

### op_Division(ApsPoint, double) {#op_division}

Divides all coordinates by number.

```java
public static ApsPoint op_Division(ApsPoint point1, double d)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | ApsPoint | Point to process. |
| d | double | Number. |

**Returns:** ApsPoint with divided coordinates.

### op_Multiply(ApsPoint, double) {#op_multiply}

Multiplies all coordinates by number.

```java
public static ApsPoint op_Multiply(ApsPoint point1, double d)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | ApsPoint | Point to process. |
| d | double | Number. |

**Returns:** ApsPoint with multiplied coordinates.

### op_Subtraction(ApsPoint, ApsPoint) {#op_subtraction}

Gets the difference between points.

```java
public static ApsPoint op_Subtraction(ApsPoint point1, ApsPoint point2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | ApsPoint | First points. |
| point2 | ApsPoint | Second point. |

**Returns:** ApsPoint as difference.

### projectOntoPlane(ApsPoint, ApsPoint) {#projectontoplane}

Calculates the ortogonal projection of current point onto the plane.

```java
public final ApsPoint projectOntoPlane(ApsPoint normal, ApsPoint pointOnPlane)
```

| Parameter | Type | Description |
| --- | --- | --- |
| normal | ApsPoint | Normal of the plane. |
| pointOnPlane | ApsPoint | Point on the plane. |

**Returns:** Projected point.

### roughAngleBetween(ApsPoint) {#roughanglebetween}

Calculates angle in radians between current vector and vector a.

```java
public final double roughAngleBetween(ApsPoint a)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | ApsPoint | Vector a. |

**Returns:** Angle in radians.

### setX(double) {#setx}

Sets the x.

```java
public final void setX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The x. |

### setY(double) {#sety}

Sets the y.

```java
public final void setY(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The y. |

### setZ(double) {#setz}

Sets the z.

```java
public final void setZ(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The z. |

### toPointF() {#topointf}

To the point f.

```java
public final PointF toPointF()
```

**Returns:** this point converted to [`PointF`](../pointf/)

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### to_ApsPoint(PointF) {#to_apspoint}

Performs an explicit conversion from `PointF` to `ApsPoint`.

```java
public static ApsPoint to_ApsPoint(PointF pointF)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pointF | PointF | The point f. |

**Returns:** The result of the conversion.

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

* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

