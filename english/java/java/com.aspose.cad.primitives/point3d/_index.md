---
title: "Point3D Class"
linktitle: "Point3D"
articleTitle: "Point3D"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.primitives.Point3D class. Represents class to work with 3D point and special operations for it."
type: docs
weight: 30
url: "/java/com.aspose.cad.primitives/point3d/"
keywords: "Point3D, com.aspose.cad.primitives, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Point3D class

Represents class to work with 3D point and special operations for it.

```java
public class Point3D extends Point2D
```

## Constructors

| Name | Description |
| --- | --- |
| [Point3D](#constructor)() | Initializes a new instance of the Point3D class |
| [Point3D](#constructor_1)(double, double, double, double) | Initializes a new instance of the Point3D class |
| [Point3D](#constructor_2)(double, double) | Initializes a new instance of the Point3D class |
| [Point3D](#constructor_3)(double, double, double) | Initializes a new instance of the Point3D class |
| [Point3D](#constructor_4)(ApsPoint) | Initializes a new instance of the Point3D class. |

## Methods

| Name | Description |
| --- | --- |
| [copy](#copy)() | Creates copy of current point |
| static [crossProduct](#crossproduct)(Point3D, Point3D) | Gets cross-product of a points |
| static [distance](#distance)(Point3D, Point3D) | Gets distance between points |
| [distance](#distance_1)(Point3D) |  |
| static [distance](../../com.aspose.cad.primitives/point2d/#distance)(Point2D, Point2D) | Gets distance between points |
| [distance](../../com.aspose.cad.primitives/point2d/#distance)(Point2D) |  |
| static [dotProduct](#dotproduct)(Point3D, Point3D) | Gets dot product between two vectors. |
| [equality](#equality)(Object) | Does the real comparison of 3D points |
| [equals](#equals)(Point2D) | Compares this point with another point by all three coordinates. |
| [equals](#equals_1)(Object) | Allows to compare 3D points. |
| [equalsSoft](#equalssoft)(Object) | Allows to compare 3D points with specified threshold. |
| [equalsSoft](#equalssoft_1)(Object, double) | Allows to compare 3D points with specified threshold. |
| [getClass](#getclass)() |  |
| [getCoordinateArray](#getcoordinatearray)() |  |
| [getW](#getw)() | Returns W coordinate. |
| [getX](../../com.aspose.cad.primitives/point2d/#getx)() | Returns the x. |
| [getY](../../com.aspose.cad.primitives/point2d/#gety)() | Returns the y. |
| [getZ](#getz)() | Returns Z coordinate. |
| static [getZero](#getzero)() |  |
| [hashCode](#hashcode)() | Return hash code for object. |
| static [normalVector](#normalvector)(Point3D, Point3D, Point3D) | Get normal vector of a plane. |
| [normalize](#normalize)() | Normalizes the specified origin. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Addition](#op_addition)(Point3D, Point3D) | Implements the operator +. |
| static [op_Equality](#op_equality)(Point3D, Point3D) | Allows to compare 3D points. |
| static [op_Equality](../../com.aspose.cad.primitives/point2d/#op_equality)(Point2D, Point2D) |  |
| static [op_Inequality](#op_inequality)(Point3D, Point3D) | Allows to compare 3D points. |
| static [op_Inequality](../../com.aspose.cad.primitives/point2d/#op_inequality)(Point2D, Point2D) |  |
| static [op_Multiply](#op_multiply)(Point3D, double) | Implements the operator *. |
| static [op_Subtraction](#op_subtraction)(Point3D, Point3D) | Implements the operator -. |
| [setW](#setw)(double) | Sets W coordinate |
| [setX](../../com.aspose.cad.primitives/point2d/#setx)(double) | Sets the x. |
| [setY](../../com.aspose.cad.primitives/point2d/#sety)(double) | Sets the y. |
| [setZ](#setz)(double) | Sets Z coordinate |
| static [spherical](#spherical)(double, double, double) | Get point in spherical coordinates |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Point3D() {#constructor}

Initializes a new instance of the Point3D class

### Point3D(double, double, double, double) {#constructor_1}

Initializes a new instance of the Point3D class

| Parameter | Type | Description |
| --- | --- | --- |
| x | double | X value |
| y | double | Y value |
| z | double | Z value |
| w | double | W value |

### Point3D(double, double) {#constructor_2}

Initializes a new instance of the Point3D class

| Parameter | Type | Description |
| --- | --- | --- |
| x | double | X value |
| y | double | Y value |

### Point3D(double, double, double) {#constructor_3}

Initializes a new instance of the Point3D class

| Parameter | Type | Description |
| --- | --- | --- |
| x | double | X value |
| y | double | Y value |
| z | double | Z value |

### Point3D(ApsPoint) {#constructor_4}

Initializes a new instance of the Point3D class.

| Parameter | Type | Description |
| --- | --- | --- |
| apsPoint | ApsPoint | The cad2 d point. |

### copy() {#copy}

Creates copy of current point

```java
public final Point3D copy()
```

**Returns:** Copy of a point

### crossProduct(Point3D, Point3D) {#crossproduct}

Gets cross-product of a points

```java
public static Point3D crossProduct(Point3D point1, Point3D point2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | Point3D | First point |
| point2 | Point3D | Second point |

**Returns:** Cross product point

### distance(Point3D, Point3D) {#distance}

Gets distance between points

```java
public static double distance(Point3D point1, Point3D point2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | Point3D | First point |
| point2 | Point3D | Second point |

**Returns:** Euclidean distance

### distance(Point3D) {#distance_1}

```java
public final double distance(Point3D point2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point2 | Point3D |  |

**Returns:** double

### dotProduct(Point3D, Point3D) {#dotproduct}

Gets dot product between two vectors.

```java
public static double dotProduct(Point3D point1, Point3D point2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | Point3D | First vector. |
| point2 | Point3D | Second vector. |

**Returns:** Dor product

### equality(Object) {#equality}

Does the real comparison of 3D points

```java
public final boolean equality(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | Point to compare current object with. |

**Returns:** `true` if points are equal.

### equals(Point2D) {#equals}

Compares this point with another point by all three coordinates.

```java
public boolean equals(Point2D other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | Point2D | point to compare with this point |

**Returns:** `true` when both points have equal coordinates;
otherwise `false`

### equals(Object) {#equals_1}

Allows to compare 3D points.

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** `true` if points are equal.

### equalsSoft(Object) {#equalssoft}

Allows to compare 3D points with specified threshold.

```java
public final boolean equalsSoft(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | Point to compare current object with. |

**Returns:** `true` if points are equal.

### equalsSoft(Object, double) {#equalssoft_1}

Allows to compare 3D points with specified threshold.

```java
public final boolean equalsSoft(Object obj, double eps)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | Point to compare current object with. |
| eps | double | Epsilon threshold. |

**Returns:** `true` if points are equal.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCoordinateArray() {#getcoordinatearray}

```java
public final double[] getCoordinateArray()
```

**Returns:** double[]

### getW() {#getw}

Returns W coordinate.

```java
public final double getW()
```

**Returns:** w coordinate.

### getZ() {#getz}

Returns Z coordinate.

```java
public final double getZ()
```

**Returns:** z coordinate.

### getZero() {#getzero}

```java
public static final Point3D getZero()
```

**Returns:** [Point3D](../../../com.aspose.cad.primitives/point3d/)

### hashCode() {#hashcode}

Return hash code for object.

```java
public int hashCode()
```

**Returns:** Hash value.

### normalVector(Point3D, Point3D, Point3D) {#normalvector}

Get normal vector of a plane.

```java
public static Point3D normalVector(Point3D point1, Point3D point2, Point3D point3)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | Point3D | First vector of a plane. |
| point2 | Point3D | Second vector of a plane. |
| point3 | Point3D | Third vector of a plane. |

**Returns:** Normal vector of a plane

### normalize() {#normalize}

Normalizes the specified origin.

```java
public final Point3D normalize()
```

**Returns:** [Point3D](../../../com.aspose.cad.primitives/point3d/)

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Addition(Point3D, Point3D) {#op_addition}

Implements the operator +.

```java
public static Point3D op_Addition(Point3D a, Point3D b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | Point3D | a. |
| b | Point3D | The b. |

**Returns:** The result of the operator.

### op_Equality(Point3D, Point3D) {#op_equality}

Allows to compare 3D points.

```java
public static boolean op_Equality(Point3D a, Point3D b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | Point3D | First point to compare. |
| b | Point3D | Second point to compare. |

**Returns:** `true` if points are equal.

### op_Inequality(Point3D, Point3D) {#op_inequality}

Allows to compare 3D points.

```java
public static boolean op_Inequality(Point3D a, Point3D b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | Point3D | First point to compare. |
| b | Point3D | Second point to compare. |

**Returns:** `true` if points are different.

### op_Multiply(Point3D, double) {#op_multiply}

Implements the operator *.

```java
public static Point3D op_Multiply(Point3D point, double scale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | Point3D | The point. |
| scale | double | The scale. |

**Returns:** The result of the operator.

### op_Subtraction(Point3D, Point3D) {#op_subtraction}

Implements the operator -.

```java
public static Point3D op_Subtraction(Point3D a, Point3D b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | Point3D | a. |
| b | Point3D | The b. |

**Returns:** The result of the operator.

### setW(double) {#setw}

Sets W coordinate

```java
public final void setW(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setZ(double) {#setz}

Sets Z coordinate

```java
public final void setZ(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### spherical(double, double, double) {#spherical}

Get point in spherical coordinates

```java
public static Point3D spherical(double r, double theta, double phi)
```

| Parameter | Type | Description |
| --- | --- | --- |
| r | double | R value |
| theta | double | Theta value |
| phi | double | Phi value |

**Returns:** Spherical coordinates point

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

* class [Point2D](../point2d/)
* namespace [com.aspose.cad.primitives](../../com.aspose.cad.primitives/)
* assembly [Aspose.CAD](../../)

