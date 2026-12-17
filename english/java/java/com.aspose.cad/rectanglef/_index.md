---
title: "RectangleF Class"
linktitle: "RectangleF"
articleTitle: "RectangleF"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.RectangleF class. Stores a set of four floating-point numbers that represent the location and size of a rectangle."
type: docs
weight: 800
url: "/java/com.aspose.cad/rectanglef/"
keywords: "RectangleF, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## RectangleF class

Stores a set of four floating-point numbers that represent the location and size of a rectangle.

```java
public class RectangleF extends com.aspose.ms.lang.Struct<RectangleF>
```

## Constructors

| Name | Description |
| --- | --- |
| [RectangleF](#constructor)() | Initializes a new instance of the RectangleF class. |
| [RectangleF](#constructor_1)(float, float, float, float) | Initializes a new instance of the `com.aspose.cad.RectangleF` structure with the specified location and size. |
| [RectangleF](#constructor_2)(PointF, SizeF) | Initializes a new instance of the `com.aspose.cad.RectangleF` structure with the specified location and size. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(RectangleF) |  |
| [contains](#contains)(float, float) | Determines if the specified point is contained within this `com.aspose.cad.RectangleF` structure. |
| [contains](#contains_1)(PointF) | Determines if the specified point is contained within this `com.aspose.cad.RectangleF` structure. |
| [contains](#contains_2)(RectangleF) | Determines if the rectangular region represented by `rect` is entirely contained within this `com.aspose.cad.RectangleF` structure. |
| [equals](#equals)(Object) | Tests whether `obj` is a `com.aspose.cad.RectangleF` with the same location and size of this `com.aspose.cad.RectangleF`. |
| static [fromLeftTopRightBottom](#fromlefttoprightbottom)(float, float, float, float) | Creates a `com.aspose.cad.RectangleF` structure with upper-left corner and lower-right corner at the specified locations. |
| static [fromPoints](#frompoints)(PointF, PointF) | Creates a new `Rectangle` from two points specified. Two verticles of the created `Rectangle` will be equal to the passed `point1` and `point2`. These would be typically the opposite vertices. |
| [getBottom](#getbottom)() | Returns the y-coordinate that is the sum of `com.aspose.cad.RectangleF#getY()` and `com.aspose.cad.RectangleF#getHeight()` of this `com.aspose.cad.RectangleF` structure. |
| [getClass](#getclass)() |  |
| static [getEmpty](#getempty)() | Returns a new instance of the `com.aspose.cad.RectangleF` structure that has `com.aspose.cad.RectangleF#getX()`, `com.aspose.cad.RectangleF#getY()`, `com.aspose.cad.RectangleF#getWidth()` and `com.aspose.cad.RectangleF#getHeight()` values set to zero. |
| [getHeight](#getheight)() | Returns the height of this `com.aspose.cad.RectangleF` structure. |
| [getLeft](#getleft)() | Returns the x-coordinate of the left edge of this `com.aspose.cad.RectangleF` structure. |
| [getLocation](#getlocation)() | Returns the coordinates of the upper-left corner of this `com.aspose.cad.RectangleF` structure. |
| [getRight](#getright)() | Returns the x-coordinate that is the sum of `com.aspose.cad.RectangleF#getX()` and `com.aspose.cad.RectangleF#getWidth()` of this `com.aspose.cad.RectangleF` structure. |
| [getSize](#getsize)() | Returns the size of this `com.aspose.cad.RectangleF`. |
| [getTop](#gettop)() | Returns the y-coordinate of the top edge of this `com.aspose.cad.RectangleF` structure. |
| [getWidth](#getwidth)() | Returns the width of this `com.aspose.cad.RectangleF` structure. |
| [getX](#getx)() | Returns the x-coordinate of the upper-left corner of this `com.aspose.cad.RectangleF` structure. |
| [getY](#gety)() | Returns the y-coordinate of the upper-left corner of this `com.aspose.cad.RectangleF` structure. |
| [hashCode](#hashcode)() | Gets the hash code for this `com.aspose.cad.RectangleF` structure. |
| static [inflate](#inflate)(RectangleF, float, float) | Creates and returns an inflated copy of the specified `com.aspose.cad.RectangleF` structure. The copy is inflated by the specified amount. The original rectangle remains unmodified. |
| [inflate](#inflate_1)(float, float) | Inflates this `com.aspose.cad.RectangleF` structure by the specified amount. |
| [inflate](#inflate_2)(SizeF) | Inflates this `com.aspose.cad.RectangleF` by the specified amount. |
| static [intersect](#intersect)(RectangleF, RectangleF) | Returns a `com.aspose.cad.RectangleF` structure that represents the intersection of two rectangles. If there is no intersection, and empty `com.aspose.cad.RectangleF` is returned. |
| [intersect](#intersect_1)(RectangleF) | Replaces this `com.aspose.cad.RectangleF` structure with the intersection of itself and the specified `com.aspose.cad.RectangleF` structure. |
| [intersectsWith](#intersectswith)(RectangleF) | Determines if this rectangle intersects with `rect`. |
| [isEmpty](#isempty)() | Returns a value indicating whether the `com.aspose.cad.RectangleF#getWidth()` or `com.aspose.cad.RectangleF#getHeight()` property of this `com.aspose.cad.RectangleF` has a value of zero. |
| static [isEquals](#isequals)(RectangleF, RectangleF) |  |
| [normalize](#normalize)() | Normalizes the rectangle by making it's width and height positive, left less than right and top less than bottom. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [offset](#offset)(PointF) | Adjusts the location of this rectangle by the specified amount. |
| [offset](#offset_1)(float, float) | Adjusts the location of this rectangle by the specified amount. |
| static [op_Division](#op_division)(RectangleF, float) | Implements the operator /. |
| static [op_Equality](#op_equality)(RectangleF, RectangleF) | Tests whether two `com.aspose.cad.RectangleF` structures have equal location and size. |
| static [op_Inequality](#op_inequality)(RectangleF, RectangleF) | Tests whether two `com.aspose.cad.RectangleF` structures differ in location or size. |
| static [op_Multiply](#op_multiply)(RectangleF, float) | Converts the specified `Rectangle` structure to a `RectangleF` structure. |
| [setBottom](#setbottom)(float) | Sets the y-coordinate that is the sum of `com.aspose.cad.RectangleF#getY()` and `com.aspose.cad.RectangleF#getHeight()` of this `com.aspose.cad.RectangleF` structure. |
| [setHeight](#setheight)(float) | Sets the height of this `com.aspose.cad.RectangleF` structure. |
| [setLeft](#setleft)(float) | Sets the x-coordinate of the left edge of this `com.aspose.cad.RectangleF` structure. |
| [setLocation](#setlocation)(PointF) | Sets the coordinates of the upper-left corner of this `com.aspose.cad.RectangleF` structure. |
| [setRight](#setright)(float) | Sets the x-coordinate that is the sum of `com.aspose.cad.RectangleF#getX()` and `com.aspose.cad.RectangleF#getWidth()` of this `com.aspose.cad.RectangleF` structure. |
| [setSize](#setsize)(SizeF) | Sets the size of this `com.aspose.cad.RectangleF`. |
| [setTop](#settop)(float) | Sets the y-coordinate of the top edge of this `com.aspose.cad.RectangleF` structure. |
| [setWidth](#setwidth)(float) | Sets the width of this `com.aspose.cad.RectangleF` structure. |
| [setX](#setx)(float) | Sets the x-coordinate of the upper-left corner of this `com.aspose.cad.RectangleF` structure. |
| [setY](#sety)(float) | Sets the y-coordinate of the upper-left corner of this `com.aspose.cad.RectangleF` structure. |
| [toString](#tostring)() | Converts the attributes of this `com.aspose.cad.RectangleF` to a human-readable string. |
| static [to_RectangleF](#to_rectanglef)(Rectangle) | Converts the specified `com.aspose.cad.Rectangle` structure to a `com.aspose.cad.RectangleF` structure. |
| static [union](#union)(RectangleF, RectangleF) | Creates the smallest possible third rectangle that can contain both of two rectangles that form a union. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### RectangleF() {#constructor}

Initializes a new instance of the RectangleF class.

### RectangleF(float, float, float, float) {#constructor_1}

Initializes a new instance of the `com.aspose.cad.RectangleF` structure with the specified location and size.

| Parameter | Type | Description |
| --- | --- | --- |
| x | float | The x-coordinate of the upper-left corner of the rectangle. |
| y | float | The y-coordinate of the upper-left corner of the rectangle. |
| width | float | The width of the rectangle. |
| height | float | The height of the rectangle. |

### RectangleF(PointF, SizeF) {#constructor_2}

Initializes a new instance of the `com.aspose.cad.RectangleF` structure with the specified location and size.

| Parameter | Type | Description |
| --- | --- | --- |
| location | PointF | A `com.aspose.cad.PointF` that represents the upper-left corner of the rectangular region. |
| size | SizeF | A `com.aspose.cad.SizeF` that represents the width and height of the rectangular region. |

### Clone() {#clone}

```java
public RectangleF Clone()
```

**Returns:** [RectangleF](../../../com.aspose.cad/rectanglef/)

### CloneTo(RectangleF) {#cloneto}

```java
public void CloneTo(RectangleF that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | RectangleF |  |

### contains(float, float) {#contains}

Determines if the specified point is contained within this `com.aspose.cad.RectangleF` structure.

```java
public boolean contains(float x, float y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | float | The x-coordinate of the point to test. |
| y | float | The y-coordinate of the point to test. |

**Returns:** This method returns true if the point defined by `x` and `y` is contained within this `com.aspose.cad.RectangleF` structure; otherwise false.

### contains(PointF) {#contains_1}

Determines if the specified point is contained within this `com.aspose.cad.RectangleF` structure.

```java
public boolean contains(PointF point)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | PointF | The `com.aspose.cad.PointF` to test. |

**Returns:** This method returns true if the point represented by the `point` parameter is contained within this `com.aspose.cad.RectangleF` structure; otherwise false.

### contains(RectangleF) {#contains_2}

Determines if the rectangular region represented by `rect` is entirely contained within this `com.aspose.cad.RectangleF` structure.

```java
public boolean contains(RectangleF rect)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rect | RectangleF | The `com.aspose.cad.RectangleF` to test. |

**Returns:** This method returns true if the rectangular region represented by `rect` is entirely contained within the rectangular region represented by this `com.aspose.cad.RectangleF`; otherwise false.

### equals(Object) {#equals}

Tests whether `obj` is a `com.aspose.cad.RectangleF` with the same location and size of this `com.aspose.cad.RectangleF`.

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | The `java.lang.Object` to test. |

**Returns:** This method returns true if `obj` is a `com.aspose.cad.RectangleF` and its X, Y, Width, and Height properties are equal to the corresponding properties of this `com.aspose.cad.RectangleF`; otherwise, false.

### fromLeftTopRightBottom(float, float, float, float) {#fromlefttoprightbottom}

Creates a `com.aspose.cad.RectangleF` structure with upper-left corner and lower-right corner at the specified locations.

```java
public static RectangleF fromLeftTopRightBottom(float left, float top, float right, float bottom)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | float | The x-coordinate of the upper-left corner of the rectangular region. |
| top | float | The y-coordinate of the upper-left corner of the rectangular region. |
| right | float | The x-coordinate of the lower-right corner of the rectangular region. |
| bottom | float | The y-coordinate of the lower-right corner of the rectangular region. |

**Returns:** The new `com.aspose.cad.RectangleF` that this method creates.

### fromPoints(PointF, PointF) {#frompoints}

Creates a new `Rectangle` from two points specified. Two verticles of the created `Rectangle` will be equal to the passed `point1` and `point2`. These would be typically the opposite vertices.

```java
public static RectangleF fromPoints(PointF point1, PointF point2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | PointF | The first `Point` for the new rectangle. |
| point2 | PointF | The second `Point` for the new rectangle. |

**Returns:** A newly created `Rectangle`.

### getBottom() {#getbottom}

Returns the y-coordinate that is the sum of `com.aspose.cad.RectangleF#getY()` and `com.aspose.cad.RectangleF#getHeight()` of this `com.aspose.cad.RectangleF` structure.

```java
public float getBottom()
```

**Returns:** The y-coordinate that is the sum of `com.aspose.cad.RectangleF#getY()` and `com.aspose.cad.RectangleF#getHeight()` of this `com.aspose.cad.RectangleF` structure.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getEmpty() {#getempty}

Returns a new instance of the `com.aspose.cad.RectangleF` structure that has `com.aspose.cad.RectangleF#getX()`, `com.aspose.cad.RectangleF#getY()`, `com.aspose.cad.RectangleF#getWidth()` and `com.aspose.cad.RectangleF#getHeight()` values set to zero.

```java
public static RectangleF getEmpty()
```

**Returns:** a new instance of the `com.aspose.cad.RectangleF` structure that has `com.aspose.cad.RectangleF#getX()`, `com.aspose.cad.RectangleF#getY()`, `com.aspose.cad.RectangleF#getWidth()` and `com.aspose.cad.RectangleF#getHeight()` values set to zero.

### getHeight() {#getheight}

Returns the height of this `com.aspose.cad.RectangleF` structure.

```java
public float getHeight()
```

**Returns:** The height of this `com.aspose.cad.RectangleF` structure.

### getLeft() {#getleft}

Returns the x-coordinate of the left edge of this `com.aspose.cad.RectangleF` structure.

```java
public float getLeft()
```

**Returns:** The x-coordinate of the left edge of this `com.aspose.cad.RectangleF` structure.

### getLocation() {#getlocation}

Returns the coordinates of the upper-left corner of this `com.aspose.cad.RectangleF` structure.

```java
public PointF getLocation()
```

**Returns:** A `com.aspose.cad.PointF` that represents the upper-left corner of this `com.aspose.cad.RectangleF` structure.

### getRight() {#getright}

Returns the x-coordinate that is the sum of `com.aspose.cad.RectangleF#getX()` and `com.aspose.cad.RectangleF#getWidth()` of this `com.aspose.cad.RectangleF` structure.

```java
public float getRight()
```

**Returns:** The x-coordinate that is the sum of `com.aspose.cad.RectangleF#getX()` and `com.aspose.cad.RectangleF#getWidth()` of this `com.aspose.cad.RectangleF` structure.

### getSize() {#getsize}

Returns the size of this `com.aspose.cad.RectangleF`.

```java
public SizeF getSize()
```

**Returns:** A `com.aspose.cad.SizeF` that represents the width and height of this `com.aspose.cad.RectangleF` structure.

### getTop() {#gettop}

Returns the y-coordinate of the top edge of this `com.aspose.cad.RectangleF` structure.

```java
public float getTop()
```

**Returns:** The y-coordinate of the top edge of this `com.aspose.cad.RectangleF` structure.

### getWidth() {#getwidth}

Returns the width of this `com.aspose.cad.RectangleF` structure.

```java
public float getWidth()
```

**Returns:** The width of this `com.aspose.cad.RectangleF` structure.

### getX() {#getx}

Returns the x-coordinate of the upper-left corner of this `com.aspose.cad.RectangleF` structure.

```java
public float getX()
```

**Returns:** The x-coordinate of the upper-left corner of this `com.aspose.cad.RectangleF` structure.

### getY() {#gety}

Returns the y-coordinate of the upper-left corner of this `com.aspose.cad.RectangleF` structure.

```java
public float getY()
```

**Returns:** The y-coordinate of the upper-left corner of this `com.aspose.cad.RectangleF` structure.

### hashCode() {#hashcode}

Gets the hash code for this `com.aspose.cad.RectangleF` structure.

```java
public int hashCode()
```

**Returns:** The hash code for this `com.aspose.cad.RectangleF`.

### inflate(RectangleF, float, float) {#inflate}

Creates and returns an inflated copy of the specified `com.aspose.cad.RectangleF` structure. The copy is inflated by the specified amount. The original rectangle remains unmodified.

```java
public static RectangleF inflate(RectangleF rect, float x, float y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rect | RectangleF | The `com.aspose.cad.RectangleF` to be copied. This rectangle is not modified. |
| x | float | The amount to inflate the copy of the rectangle horizontally. |
| y | float | The amount to inflate the copy of the rectangle vertically. |

**Returns:** The inflated `com.aspose.cad.RectangleF`.

### inflate(float, float) {#inflate_1}

Inflates this `com.aspose.cad.RectangleF` structure by the specified amount.

```java
public void inflate(float x, float y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | float | The amount to inflate this `com.aspose.cad.RectangleF` structure horizontally. |
| y | float | The amount to inflate this `com.aspose.cad.RectangleF` structure vertically. |

### inflate(SizeF) {#inflate_2}

Inflates this `com.aspose.cad.RectangleF` by the specified amount.

```java
public void inflate(SizeF size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size | SizeF | The amount to inflate this rectangle. |

### intersect(RectangleF, RectangleF) {#intersect}

Returns a `com.aspose.cad.RectangleF` structure that represents the intersection of two rectangles. If there is no intersection, and empty `com.aspose.cad.RectangleF` is returned.

```java
public static RectangleF intersect(RectangleF a, RectangleF b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | RectangleF | A first rectangle to intersect. |
| b | RectangleF | A second rectangle to intersect. |

**Returns:** A third `com.aspose.cad.RectangleF` structure the size of which represents the overlapped area of the two specified rectangles.

### intersect(RectangleF) {#intersect_1}

Replaces this `com.aspose.cad.RectangleF` structure with the intersection of itself and the specified `com.aspose.cad.RectangleF` structure.

```java
public void intersect(RectangleF rect)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rect | RectangleF | The rectangle to intersect. |

### intersectsWith(RectangleF) {#intersectswith}

Determines if this rectangle intersects with `rect`.

```java
public boolean intersectsWith(RectangleF rect)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rect | RectangleF | The rectangle to test. |

**Returns:** This method returns true if there is any intersection.

### isEmpty() {#isempty}

Returns a value indicating whether the `com.aspose.cad.RectangleF#getWidth()` or `com.aspose.cad.RectangleF#getHeight()` property of this `com.aspose.cad.RectangleF` has a value of zero.

```java
public boolean isEmpty()
```

**Returns:** This property returns true if the `com.aspose.cad.RectangleF#getWidth()` or `com.aspose.cad.RectangleF#getHeight()` property of this `com.aspose.cad.RectangleF` has a value of zero; otherwise, false.

### isEquals(RectangleF, RectangleF) {#isequals}

```java
public static boolean isEquals(RectangleF obj1, RectangleF obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | RectangleF |  |
| obj2 | RectangleF |  |

**Returns:** boolean

### normalize() {#normalize}

Normalizes the rectangle by making it's width and height positive, left less than right and top less than bottom.

```java
public void normalize()
```

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### offset(PointF) {#offset}

Adjusts the location of this rectangle by the specified amount.

```java
public void offset(PointF pos)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pos | PointF | The amount to offset the location. |

### offset(float, float) {#offset_1}

Adjusts the location of this rectangle by the specified amount.

```java
public void offset(float x, float y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | float | The amount to offset the location horizontally. |
| y | float | The amount to offset the location vertically. |

### op_Division(RectangleF, float) {#op_division}

Implements the operator /.

```java
public static RectangleF op_Division(RectangleF rectangle, float divider)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rectangle | RectangleF | The rectangle. |
| divider | float | The divider. |

**Returns:** The result of the operator.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | divider - Division by zero is not allowed. |

### op_Equality(RectangleF, RectangleF) {#op_equality}

Tests whether two `com.aspose.cad.RectangleF` structures have equal location and size.

```java
public static boolean op_Equality(RectangleF left, RectangleF right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | RectangleF | The `com.aspose.cad.RectangleF` structure that is to the left of the equality operator. |
| right | RectangleF | The `com.aspose.cad.RectangleF` structure that is to the right of the equality operator. |

**Returns:** This operator returns true if the two specified `com.aspose.cad.RectangleF` structures have equal `com.aspose.cad.RectangleF#getX()`, `com.aspose.cad.RectangleF#getY()`, `com.aspose.cad.RectangleF#getWidth()`, and `com.aspose.cad.RectangleF#getHeight()` properties.

### op_Inequality(RectangleF, RectangleF) {#op_inequality}

Tests whether two `com.aspose.cad.RectangleF` structures differ in location or size.

```java
public static boolean op_Inequality(RectangleF left, RectangleF right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | RectangleF | The `com.aspose.cad.RectangleF` structure that is to the left of the inequality operator. |
| right | RectangleF | The `com.aspose.cad.RectangleF` structure that is to the right of the inequality operator. |

**Returns:** This operator returns true if any of the `com.aspose.cad.RectangleF#getX()` , `com.aspose.cad.RectangleF#getY()`, `com.aspose.cad.RectangleF#getWidth()`, or `com.aspose.cad.RectangleF#getHeight()` properties of the two `com.aspose.cad.RectangleF` structures are unequal; otherwise false.

### op_Multiply(RectangleF, float) {#op_multiply}

Converts the specified `Rectangle` structure to a `RectangleF` structure.

```java
public static RectangleF op_Multiply(RectangleF rectangle, float multiplier)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rectangle | RectangleF | The rectangle. |
| multiplier | float | The multiplier. |

**Returns:** The result of the operator.

### setBottom(float) {#setbottom}

Sets the y-coordinate that is the sum of `com.aspose.cad.RectangleF#getY()` and `com.aspose.cad.RectangleF#getHeight()` of this `com.aspose.cad.RectangleF` structure.

```java
public void setBottom(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the y-coordinate that is the sum of `com.aspose.cad.RectangleF#getY()` and `com.aspose.cad.RectangleF#getHeight()` of this `com.aspose.cad.RectangleF` structure. |

### setHeight(float) {#setheight}

Sets the height of this `com.aspose.cad.RectangleF` structure.

```java
public void setHeight(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the height of this `com.aspose.cad.RectangleF` structure. |

### setLeft(float) {#setleft}

Sets the x-coordinate of the left edge of this `com.aspose.cad.RectangleF` structure.

```java
public void setLeft(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the x-coordinate of the left edge of this `com.aspose.cad.RectangleF` structure. |

### setLocation(PointF) {#setlocation}

Sets the coordinates of the upper-left corner of this `com.aspose.cad.RectangleF` structure.

```java
public void setLocation(PointF value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | PointF | the coordinates of the upper-left corner of this `com.aspose.cad.RectangleF` structure. |

### setRight(float) {#setright}

Sets the x-coordinate that is the sum of `com.aspose.cad.RectangleF#getX()` and `com.aspose.cad.RectangleF#getWidth()` of this `com.aspose.cad.RectangleF` structure.

```java
public void setRight(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the x-coordinate that is the sum of `com.aspose.cad.RectangleF#getX()` and `com.aspose.cad.RectangleF#getWidth()` of this `com.aspose.cad.RectangleF` structure. |

### setSize(SizeF) {#setsize}

Sets the size of this `com.aspose.cad.RectangleF`.

```java
public void setSize(SizeF value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | SizeF | the size of this `com.aspose.cad.RectangleF`. |

### setTop(float) {#settop}

Sets the y-coordinate of the top edge of this `com.aspose.cad.RectangleF` structure.

```java
public void setTop(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the y-coordinate of the top edge of this `com.aspose.cad.RectangleF` structure. |

### setWidth(float) {#setwidth}

Sets the width of this `com.aspose.cad.RectangleF` structure.

```java
public void setWidth(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the width of this `com.aspose.cad.RectangleF` structure. |

### setX(float) {#setx}

Sets the x-coordinate of the upper-left corner of this `com.aspose.cad.RectangleF` structure.

```java
public void setX(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the x-coordinate of the upper-left corner of this `com.aspose.cad.RectangleF` structure. |

### setY(float) {#sety}

Sets the y-coordinate of the upper-left corner of this `com.aspose.cad.RectangleF` structure.

```java
public void setY(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the y-coordinate of the upper-left corner of this `com.aspose.cad.RectangleF` structure. |

### toString() {#tostring}

Converts the attributes of this `com.aspose.cad.RectangleF` to a human-readable string.

```java
public String toString()
```

**Returns:** A string that contains the position, width, and height of this `com.aspose.cad.RectangleF` structure.

### to_RectangleF(Rectangle) {#to_rectanglef}

Converts the specified `com.aspose.cad.Rectangle` structure to a `com.aspose.cad.RectangleF` structure.

```java
public static RectangleF to_RectangleF(Rectangle rect)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rect | Rectangle | The `com.aspose.cad.Rectangle` structure to convert. |

**Returns:** The `com.aspose.cad.RectangleF` structure that is converted from the specified `com.aspose.cad.Rectangle` structure.

### union(RectangleF, RectangleF) {#union}

Creates the smallest possible third rectangle that can contain both of two rectangles that form a union.

```java
public static RectangleF union(RectangleF a, RectangleF b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | RectangleF | A first rectangle to union. |
| b | RectangleF | A second rectangle to union. |

**Returns:** A third `com.aspose.cad.RectangleF` structure that contains both of the two rectangles that form the union.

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

