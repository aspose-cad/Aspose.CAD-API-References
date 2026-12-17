---
title: "Point Class"
linktitle: "Point"
articleTitle: "Point"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.Point class. Represents an ordered pair of integer x- and y-coordinates that defines a point in a two-dimensional plane."
type: docs
weight: 740
url: "/java/com.aspose.cad/point/"
keywords: "Point, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Point class

Represents an ordered pair of integer x- and y-coordinates that defines a point in a two-dimensional plane.

```java
public class Point extends com.aspose.ms.lang.Struct<Point>
```

## Constructors

| Name | Description |
| --- | --- |
| [Point](#constructor)() | Initializes a new instance of the Point class. |
| [Point](#constructor_1)(int, int) | Initializes a new instance of the `com.aspose.cad.Point` structure with the specified coordinates. |
| [Point](#constructor_2)(Size) | Initializes a new instance of the `com.aspose.cad.Point` structure from the `com.aspose.cad.Size` structure. |
| [Point](#constructor_3)(int) | Initializes a new instance of the `com.aspose.cad.Point` structure using coordinates specified by an integer value. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Point) |  |
| static [add](#add)(Point, Size) | Adds the specified `com.aspose.cad.Size` to the specified `com.aspose.cad.Point`. |
| static [ceiling](#ceiling)(PointF) | Converts the specified `com.aspose.cad.PointF` to a `com.aspose.cad.Point` by rounding the values of the `com.aspose.cad.PointF` to the next higher integer values. |
| [equals](#equals)(Object) | Specifies whether this `com.aspose.cad.Point` contains the same coordinates as the specified `java.lang.Object`. |
| [getClass](#getclass)() |  |
| static [getEmpty](#getempty)() | Returns a new instance of the `com.aspose.cad.Point` structure that has `com.aspose.cad.Point#getX()` and `com.aspose.cad.Point#getY()` values set to zero. |
| [getX](#getx)() | Returns the x-coordinate of this `com.aspose.cad.Point`. |
| [getY](#gety)() | Returns the y-coordinate of this `com.aspose.cad.Point`. |
| [hashCode](#hashcode)() | Returns a hash code for this `com.aspose.cad.Point`. |
| [isEmpty](#isempty)() | Returns a value indicating whether this `com.aspose.cad.Point` is empty. |
| static [isEquals](#isequals)(Point, Point) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [offset](#offset)(Point) | Translates this `com.aspose.cad.Point` by the specified `com.aspose.cad.Point`. |
| [offset](#offset_1)(int, int) | Translates this `com.aspose.cad.Point` by the specified amount. |
| static [op_Addition](#op_addition)(Point, Size) | Translates a `com.aspose.cad.Point` by a given `com.aspose.cad.Size`. |
| static [op_Equality](#op_equality)(Point, Point) | Compares two `com.aspose.cad.Point` objects. The result specifies whether the values of the `com.aspose.cad.Point#getX()` and `com.aspose.cad.Point#getY()` properties of the two `com.aspose.cad.Point` objects are equal. |
| static [op_Inequality](#op_inequality)(Point, Point) | Compares two `com.aspose.cad.Point` objects. The result specifies whether the values of the `com.aspose.cad.Point#getX()` or `com.aspose.cad.Point#getY()` properties of the two `com.aspose.cad.Point` objects are unequal. |
| static [op_Subtraction](#op_subtraction)(Point, Size) | Translates a `com.aspose.cad.Point` by the negative of a given `com.aspose.cad.Size`. |
| static [round](#round)(PointF) | Converts the specified `com.aspose.cad.PointF` to a `com.aspose.cad.Point` object by rounding the `com.aspose.cad.Point` values to the nearest integer. |
| [setX](#setx)(int) | Sets the x-coordinate of this `com.aspose.cad.Point`. |
| [setY](#sety)(int) | Sets the y-coordinate of this `com.aspose.cad.Point`. |
| static [subtract](#subtract)(Point, Size) | Returns the result of subtracting specified `com.aspose.cad.Size` from the specified `com.aspose.cad.Point`. |
| [toString](#tostring)() | Converts this `com.aspose.cad.Point` to a human-readable string. |
| static [to_ApsPoint](#to_apspoint)(Point) | Performs an explicit conversion from `Point` to `ApsPoint`. |
| static [to_PointF](#to_pointf)(Point) | Converts the specified `Point` structure to the `PointF` structure. |
| static [to_Size](#to_size)(Point) | Converts the specified `com.aspose.cad.Point` structure to a `com.aspose.cad.Size` structure. |
| static [truncate](#truncate)(PointF) | Converts the specified `com.aspose.cad.PointF` to a `com.aspose.cad.Point` by truncating the values of the `com.aspose.cad.Point`. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Point() {#constructor}

Initializes a new instance of the Point class.

### Point(int, int) {#constructor_1}

Initializes a new instance of the `com.aspose.cad.Point` structure with the specified coordinates.

| Parameter | Type | Description |
| --- | --- | --- |
| x | int | The horizontal position of the point. |
| y | int | The vertical position of the point. |

### Point(Size) {#constructor_2}

Initializes a new instance of the `com.aspose.cad.Point` structure from the `com.aspose.cad.Size` structure.

| Parameter | Type | Description |
| --- | --- | --- |
| size | Size | Contains the new point coordinates. |

### Point(int) {#constructor_3}

Initializes a new instance of the `com.aspose.cad.Point` structure using coordinates specified by an integer value.

| Parameter | Type | Description |
| --- | --- | --- |
| dw | int | A 32-bit integer that specifies the coordinates for the new point. |

### Clone() {#clone}

```java
public Point Clone()
```

**Returns:** [Point](../../../com.aspose.cad/point/)

### CloneTo(Point) {#cloneto}

```java
public void CloneTo(Point that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Point |  |

### add(Point, Size) {#add}

Adds the specified `com.aspose.cad.Size` to the specified `com.aspose.cad.Point`.

```java
public static Point add(Point point, Size size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | Point | The `com.aspose.cad.Point` to add to. |
| size | Size | The `com.aspose.cad.Size` to add to the `point`. |

**Returns:** The `com.aspose.cad.Point` that is the result of the addition operation.

### ceiling(PointF) {#ceiling}

Converts the specified `com.aspose.cad.PointF` to a `com.aspose.cad.Point` by rounding the values of the `com.aspose.cad.PointF` to the next higher integer values.

```java
public static Point ceiling(PointF point)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | PointF | The `com.aspose.cad.PointF` to convert. |

**Returns:** The `com.aspose.cad.Point` this method converts to.

### equals(Object) {#equals}

Specifies whether this `com.aspose.cad.Point` contains the same coordinates as the specified `java.lang.Object`.

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | The `java.lang.Object` to test. |

**Returns:** `true` if `obj` is a `com.aspose.cad.Point` and has the same coordinates as this `com.aspose.cad.Point`.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getEmpty() {#getempty}

Returns a new instance of the `com.aspose.cad.Point` structure that has `com.aspose.cad.Point#getX()` and `com.aspose.cad.Point#getY()` values set to zero.

```java
public static Point getEmpty()
```

**Returns:** a new instance of the `com.aspose.cad.Point` structure that has `com.aspose.cad.Point#getX()` and `com.aspose.cad.Point#getY()` values set to zero.

### getX() {#getx}

Returns the x-coordinate of this `com.aspose.cad.Point`.

```java
public int getX()
```

**Returns:** the x-coordinate of this `com.aspose.cad.Point`.

### getY() {#gety}

Returns the y-coordinate of this `com.aspose.cad.Point`.

```java
public int getY()
```

**Returns:** the y-coordinate of this `com.aspose.cad.Point`.

### hashCode() {#hashcode}

Returns a hash code for this `com.aspose.cad.Point`.

```java
public int hashCode()
```

**Returns:** A hash code for this instance, suitable for use in hashing algorithms and data structures like a hash table.

### isEmpty() {#isempty}

Returns a value indicating whether this `com.aspose.cad.Point` is empty.

```java
public boolean isEmpty()
```

**Returns:** `true` if both `com.aspose.cad.Point#getX()` and `com.aspose.cad.Point#getY()` are 0; otherwise, false.

### isEquals(Point, Point) {#isequals}

```java
public static boolean isEquals(Point obj1, Point obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | Point |  |
| obj2 | Point |  |

**Returns:** boolean

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### offset(Point) {#offset}

Translates this `com.aspose.cad.Point` by the specified `com.aspose.cad.Point`.

```java
public void offset(Point point)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | Point | The `com.aspose.cad.Point` used to offset this `com.aspose.cad.Point`. |

### offset(int, int) {#offset_1}

Translates this `com.aspose.cad.Point` by the specified amount.

```java
public void offset(int dx, int dy)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dx | int | The amount to offset the x-coordinate. |
| dy | int | The amount to offset the y-coordinate. |

### op_Addition(Point, Size) {#op_addition}

Translates a `com.aspose.cad.Point` by a given `com.aspose.cad.Size`.

```java
public static Point op_Addition(Point point, Size size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | Point | The `com.aspose.cad.Point` to translate. |
| size | Size | A `com.aspose.cad.Size` that specifies the pair of numbers to add to the coordinates of `point`. |

**Returns:** The translated `com.aspose.cad.Point`.

### op_Equality(Point, Point) {#op_equality}

Compares two `com.aspose.cad.Point` objects. The result specifies whether the values of the `com.aspose.cad.Point#getX()` and `com.aspose.cad.Point#getY()` properties of the two `com.aspose.cad.Point` objects are equal.

```java
public static boolean op_Equality(Point point1, Point point2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | Point | A first `com.aspose.cad.Point` to compare. |
| point2 | Point | A second `com.aspose.cad.Point` to compare. |

**Returns:** `true` if the `com.aspose.cad.Point#getX()` and `com.aspose.cad.Point#getY()` values of `point1` and `point2` are equal; otherwise, false.

### op_Inequality(Point, Point) {#op_inequality}

Compares two `com.aspose.cad.Point` objects. The result specifies whether the values of the `com.aspose.cad.Point#getX()` or `com.aspose.cad.Point#getY()` properties of the two `com.aspose.cad.Point` objects are unequal.

```java
public static boolean op_Inequality(Point point1, Point point2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | Point | A first `com.aspose.cad.Point` to compare. |
| point2 | Point | A second `com.aspose.cad.Point` to compare. |

**Returns:** `true` if the values of either the `com.aspose.cad.Point#getX()` properties or the `com.aspose.cad.Point#getY()` properties of `point1` and `point2` differ; otherwise, false.

### op_Subtraction(Point, Size) {#op_subtraction}

Translates a `com.aspose.cad.Point` by the negative of a given `com.aspose.cad.Size`.

```java
public static Point op_Subtraction(Point point, Size size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | Point | The `com.aspose.cad.Point` to translate. |
| size | Size | A `com.aspose.cad.Size` that specifies the pair of numbers to subtract from the coordinates of `point`. |

**Returns:** A `com.aspose.cad.Point` structure that is translated by the negative of a given `com.aspose.cad.Size` structure.

### round(PointF) {#round}

Converts the specified `com.aspose.cad.PointF` to a `com.aspose.cad.Point` object by rounding the `com.aspose.cad.Point` values to the nearest integer.

```java
public static Point round(PointF point)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | PointF | The `com.aspose.cad.PointF` to convert. |

**Returns:** The `com.aspose.cad.Point` this method converts to.

### setX(int) {#setx}

Sets the x-coordinate of this `com.aspose.cad.Point`.

```java
public void setX(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the x-coordinate of this `com.aspose.cad.Point`. |

### setY(int) {#sety}

Sets the y-coordinate of this `com.aspose.cad.Point`.

```java
public void setY(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the y-coordinate of this `com.aspose.cad.Point`. |

### subtract(Point, Size) {#subtract}

Returns the result of subtracting specified `com.aspose.cad.Size` from the specified `com.aspose.cad.Point`.

```java
public static Point subtract(Point point, Size size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | Point | The `com.aspose.cad.Point` to be subtracted from. |
| size | Size | The `com.aspose.cad.Size` to subtract from the `point`. |

**Returns:** The `com.aspose.cad.Point` that is the result of the subtraction operation.

### toString() {#tostring}

Converts this `com.aspose.cad.Point` to a human-readable string.

```java
public String toString()
```

**Returns:** A `java.lang.String` that represents this instance.

### to_ApsPoint(Point) {#to_apspoint}

Performs an explicit conversion from `Point` to `ApsPoint`.

```java
public static ApsPoint to_ApsPoint(Point point)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | Point | The point |

**Returns:** The result of the conversion.

### to_PointF(Point) {#to_pointf}

Converts the specified `Point` structure to the `PointF` structure.

```java
public static PointF to_PointF(Point point)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | Point | The `Point` to be converted. |

**Returns:** The `PointF` that results from the conversion.

### to_Size(Point) {#to_size}

Converts the specified `com.aspose.cad.Point` structure to a `com.aspose.cad.Size` structure.

```java
public static Size to_Size(Point point)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | Point | The `com.aspose.cad.Point` to be converted. |

**Returns:** The `com.aspose.cad.Size` that results from the conversion.

### truncate(PointF) {#truncate}

Converts the specified `com.aspose.cad.PointF` to a `com.aspose.cad.Point` by truncating the values of the `com.aspose.cad.Point`.

```java
public static Point truncate(PointF point)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | PointF | The `com.aspose.cad.PointF` to convert. |

**Returns:** The `com.aspose.cad.Point` this method converts to.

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

