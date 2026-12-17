---
title: "PointF Class"
linktitle: "PointF"
articleTitle: "PointF"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.PointF class. Represents an ordered pair of floating-point x- and y-coordinates that defines a point in a two-dimensional plane."
type: docs
weight: 750
url: "/java/com.aspose.cad/pointf/"
keywords: "PointF, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## PointF class

Represents an ordered pair of floating-point x- and y-coordinates that defines a point in a two-dimensional plane.

```java
public class PointF extends com.aspose.ms.lang.Struct<PointF>
```

## Constructors

| Name | Description |
| --- | --- |
| [PointF](#constructor)() | Initializes a new instance of the PointF class. |
| [PointF](#constructor_1)(float, float) | Initializes a new instance of the `com.aspose.cad.PointF` structure with the specified coordinates. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(PointF) |  |
| static [add](#add)(PointF, Size) | Translates a given `com.aspose.cad.PointF` by the specified `com.aspose.cad.Size`. |
| static [add](#add_1)(PointF, SizeF) | Translates a given `com.aspose.cad.PointF` by a specified `com.aspose.cad.SizeF`. |
| [equals](#equals)(Object) | Specifies whether this `com.aspose.cad.PointF` contains the same coordinates as the specified `java.lang.Object`. |
| [getClass](#getclass)() |  |
| static [getEmpty](#getempty)() | Returns a new instance of the `com.aspose.cad.PointF` structure that has `com.aspose.cad.PointF#getX()` and `com.aspose.cad.PointF#getY()` values set to zero. |
| [getX](#getx)() | Returns the x-coordinate of this `com.aspose.cad.PointF`. |
| [getY](#gety)() | Returns the y-coordinate of this `com.aspose.cad.PointF`. |
| [hashCode](#hashcode)() | Returns a hash code for this `com.aspose.cad.PointF` structure. |
| [isEmpty](#isempty)() | Returns a value indicating whether this `com.aspose.cad.PointF` is empty. |
| static [isEquals](#isequals)(PointF, PointF) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Addition](#op_addition)(PointF, Size) | Translates a `com.aspose.cad.PointF` by a given `com.aspose.cad.Size`. |
| static [op_Addition](#op_addition_1)(PointF, SizeF) | Translates the `com.aspose.cad.PointF` by the specified `com.aspose.cad.SizeF`. |
| static [op_Equality](#op_equality)(PointF, PointF) | Compares two `com.aspose.cad.PointF` structures. The result specifies whether the values of the `com.aspose.cad.PointF#getX()` and `com.aspose.cad.PointF#getY()` properties of the two `com.aspose.cad.PointF` structures are equal. |
| static [op_Inequality](#op_inequality)(PointF, PointF) | Determines whether the coordinates of the specified points are not equal. |
| static [op_Subtraction](#op_subtraction)(PointF, Size) | Translates a `com.aspose.cad.PointF` by the negative of a given `com.aspose.cad.Size`. |
| static [op_Subtraction](#op_subtraction_1)(PointF, SizeF) | Translates a `com.aspose.cad.PointF` by the negative of a specified `com.aspose.cad.SizeF`. |
| [setX](#setx)(float) | Sets the x-coordinate of this `com.aspose.cad.PointF`. |
| [setY](#sety)(float) | Sets the y-coordinate of this `com.aspose.cad.PointF`. |
| static [subtract](#subtract)(PointF, Size) | Translates a `com.aspose.cad.PointF` by the negative of a specified size. |
| static [subtract](#subtract_1)(PointF, SizeF) | Translates a `com.aspose.cad.PointF` by the negative of a specified size. |
| static [toPointApsArray](#topointapsarray)(PointF[]) | Performs an explicit conversion from `PointF` arr to `ApsPoint` arr. |
| [toString](#tostring)() | Converts this `com.aspose.cad.PointF` to a human readable string. |
| static [to_ApsPoint](#to_apspoint)(PointF) | Performs an explicit conversion from `PointF` to `ApsPoint`. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### PointF() {#constructor}

Initializes a new instance of the PointF class.

### PointF(float, float) {#constructor_1}

Initializes a new instance of the `com.aspose.cad.PointF` structure with the specified coordinates.

| Parameter | Type | Description |
| --- | --- | --- |
| x | float | The horizontal position of the point. |
| y | float | The vertical position of the point. |

### Clone() {#clone}

```java
public PointF Clone()
```

**Returns:** [PointF](../../../com.aspose.cad/pointf/)

### CloneTo(PointF) {#cloneto}

```java
public void CloneTo(PointF that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | PointF |  |

### add(PointF, Size) {#add}

Translates a given `com.aspose.cad.PointF` by the specified `com.aspose.cad.Size`.

```java
public static PointF add(PointF point, Size size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | PointF | The `com.aspose.cad.PointF` to translate. |
| size | Size | The `com.aspose.cad.Size` that specifies the numbers to add to the coordinates of `point`. |

**Returns:** The translated `com.aspose.cad.PointF`.

### add(PointF, SizeF) {#add_1}

Translates a given `com.aspose.cad.PointF` by a specified `com.aspose.cad.SizeF`.

```java
public static PointF add(PointF point, SizeF size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | PointF | The `com.aspose.cad.PointF` to translate. |
| size | SizeF | The `com.aspose.cad.SizeF` that specifies the numbers to add to the coordinates of `point`. |

**Returns:** The translated `com.aspose.cad.PointF`.

### equals(Object) {#equals}

Specifies whether this `com.aspose.cad.PointF` contains the same coordinates as the specified `java.lang.Object`.

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | The `java.lang.Object` to test. |

**Returns:** This method returns true if `obj` is a `com.aspose.cad.PointF` and has the same coordinates as this `com.aspose.cad.Point`.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getEmpty() {#getempty}

Returns a new instance of the `com.aspose.cad.PointF` structure that has `com.aspose.cad.PointF#getX()` and `com.aspose.cad.PointF#getY()` values set to zero.

```java
public static PointF getEmpty()
```

**Returns:** a new instance of the `com.aspose.cad.PointF` structure that has `com.aspose.cad.PointF#getX()` and `com.aspose.cad.PointF#getY()` values set to zero.

### getX() {#getx}

Returns the x-coordinate of this `com.aspose.cad.PointF`.

```java
public float getX()
```

**Returns:** the x-coordinate of this `com.aspose.cad.PointF`.

### getY() {#gety}

Returns the y-coordinate of this `com.aspose.cad.PointF`.

```java
public float getY()
```

**Returns:** the y-coordinate of this `com.aspose.cad.PointF`.

### hashCode() {#hashcode}

Returns a hash code for this `com.aspose.cad.PointF` structure.

```java
public int hashCode()
```

**Returns:** An integer value that specifies a hash value for this `com.aspose.cad.PointF` structure.

### isEmpty() {#isempty}

Returns a value indicating whether this `com.aspose.cad.PointF` is empty.

```java
public boolean isEmpty()
```

**Returns:** `true` if both `com.aspose.cad.PointF#getX()` and `com.aspose.cad.PointF#getY()` are 0; otherwise, false.

### isEquals(PointF, PointF) {#isequals}

```java
public static boolean isEquals(PointF obj1, PointF obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | PointF |  |
| obj2 | PointF |  |

**Returns:** boolean

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Addition(PointF, Size) {#op_addition}

Translates a `com.aspose.cad.PointF` by a given `com.aspose.cad.Size`.

```java
public static PointF op_Addition(PointF point, Size size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | PointF | The `com.aspose.cad.PointF` to translate. |
| size | Size | A `com.aspose.cad.Size` that specifies the pair of numbers to add to the coordinates of `point`. |

**Returns:** Returns the translated `com.aspose.cad.PointF`.

### op_Addition(PointF, SizeF) {#op_addition_1}

Translates the `com.aspose.cad.PointF` by the specified `com.aspose.cad.SizeF`.

```java
public static PointF op_Addition(PointF point, SizeF size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | PointF | The `com.aspose.cad.PointF` to translate. |
| size | SizeF | The `com.aspose.cad.SizeF` that specifies the numbers to add to the x- and y-coordinates of the `point`. |

**Returns:** The translated `com.aspose.cad.PointF`.

### op_Equality(PointF, PointF) {#op_equality}

Compares two `com.aspose.cad.PointF` structures. The result specifies whether the values of the `com.aspose.cad.PointF#getX()` and `com.aspose.cad.PointF#getY()` properties of the two `com.aspose.cad.PointF` structures are equal.

```java
public static boolean op_Equality(PointF point1, PointF point2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | PointF | A first `com.aspose.cad.PointF` to compare. |
| point2 | PointF | A second `com.aspose.cad.PointF` to compare. |

**Returns:** `true` if the `com.aspose.cad.PointF#getX()` and `com.aspose.cad.PointF#getY()` values of the first and second `com.aspose.cad.PointF` structures are equal; otherwise, false.

### op_Inequality(PointF, PointF) {#op_inequality}

Determines whether the coordinates of the specified points are not equal.

```java
public static boolean op_Inequality(PointF point1, PointF point2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | PointF | A first `com.aspose.cad.PointF` to compare. |
| point2 | PointF | A second `com.aspose.cad.PointF` to compare. |

**Returns:** `true` to indicate the `com.aspose.cad.PointF#getX()` and `com.aspose.cad.PointF#getY()` values of `point1` and `point2` are not equal; otherwise, false.

### op_Subtraction(PointF, Size) {#op_subtraction}

Translates a `com.aspose.cad.PointF` by the negative of a given `com.aspose.cad.Size`.

```java
public static PointF op_Subtraction(PointF point, Size size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | PointF | A `com.aspose.cad.PointF` to translate. |
| size | Size | A `com.aspose.cad.Size` that specifies the numbers to subtract from the x- and y-coordinates of the `point`. |

**Returns:** The translated `com.aspose.cad.PointF`.

### op_Subtraction(PointF, SizeF) {#op_subtraction_1}

Translates a `com.aspose.cad.PointF` by the negative of a specified `com.aspose.cad.SizeF`.

```java
public static PointF op_Subtraction(PointF point, SizeF size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | PointF | The `com.aspose.cad.PointF` to translate. |
| size | SizeF | The `com.aspose.cad.SizeF` that specifies the numbers to subtract from the coordinates of `point`. |

**Returns:** The translated `com.aspose.cad.PointF`.

### setX(float) {#setx}

Sets the x-coordinate of this `com.aspose.cad.PointF`.

```java
public void setX(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the x-coordinate of this `com.aspose.cad.PointF`. |

### setY(float) {#sety}

Sets the y-coordinate of this `com.aspose.cad.PointF`.

```java
public void setY(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the y-coordinate of this `com.aspose.cad.PointF`. |

### subtract(PointF, Size) {#subtract}

Translates a `com.aspose.cad.PointF` by the negative of a specified size.

```java
public static PointF subtract(PointF point, Size size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | PointF | The `com.aspose.cad.PointF` to translate. |
| size | Size | The `com.aspose.cad.Size` that specifies the numbers to subtract from the coordinates of `point`. |

**Returns:** The translated `com.aspose.cad.PointF`.

### subtract(PointF, SizeF) {#subtract_1}

Translates a `com.aspose.cad.PointF` by the negative of a specified size.

```java
public static PointF subtract(PointF point, SizeF size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | PointF | The `com.aspose.cad.PointF` to translate. |
| size | SizeF | The `com.aspose.cad.SizeF` that specifies the numbers to subtract from the coordinates of `point`. |

**Returns:** The translated `com.aspose.cad.PointF`.

### toPointApsArray(PointF[]) {#topointapsarray}

Performs an explicit conversion from `PointF` arr to `ApsPoint` arr.

```java
public static ApsPoint[] toPointApsArray(PointF[] fPnts)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fPnts | PointF[] | The points |

**Returns:** The result of the conversion.

### toString() {#tostring}

Converts this `com.aspose.cad.PointF` to a human readable string.

```java
public String toString()
```

**Returns:** A string that represents this `com.aspose.cad.PointF`.

### to_ApsPoint(PointF) {#to_apspoint}

Performs an explicit conversion from `PointF` to `ApsPoint`.

```java
public static ApsPoint to_ApsPoint(PointF apsPnt)
```

| Parameter | Type | Description |
| --- | --- | --- |
| apsPnt | PointF | The point |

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

