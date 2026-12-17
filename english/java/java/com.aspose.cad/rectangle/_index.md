---
title: "Rectangle Class"
linktitle: "Rectangle"
articleTitle: "Rectangle"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.Rectangle class. Stores a set of four integers that represent the location and size of a rectangle."
type: docs
weight: 790
url: "/java/com.aspose.cad/rectangle/"
keywords: "Rectangle, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Rectangle class

Stores a set of four integers that represent the location and size of a rectangle.

```java
public class Rectangle extends com.aspose.ms.lang.Struct<Rectangle>
```

## Constructors

| Name | Description |
| --- | --- |
| [Rectangle](#constructor)() | Initializes a new instance of the Rectangle class. |
| [Rectangle](#constructor_1)(int, int, int, int) | Initializes a new instance of the `com.aspose.cad.Rectangle` structure with the specified location and size. |
| [Rectangle](#constructor_2)(Point, Size) | Initializes a new instance of the `com.aspose.cad.Rectangle` structure with the specified location and size. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Rectangle) |  |
| static [ceiling](#ceiling)(RectangleF) | Converts the specified `com.aspose.cad.RectangleF` structure to a `com.aspose.cad.Rectangle` structure by rounding the `com.aspose.cad.RectangleF` values to the next higher integer values. |
| [contains](#contains)(int, int) | Determines if the specified point is contained within this `com.aspose.cad.Rectangle` structure. |
| [contains](#contains_1)(Point) | Determines if the specified point is contained within this `com.aspose.cad.Rectangle` structure. |
| [contains](#contains_2)(Rectangle) | Determines if the rectangular region represented by `rect` is entirely contained within this `com.aspose.cad.Rectangle` structure. |
| [equals](#equals)(Object) | Tests whether `obj` is a `com.aspose.cad.Rectangle` structure with the same location and size of this `com.aspose.cad.Rectangle` structure. |
| static [fromLeftTopRightBottom](#fromlefttoprightbottom)(int, int, int, int) | Creates a `com.aspose.cad.Rectangle` structure with the specified edge locations. |
| static [fromPoints](#frompoints)(Point, Point) | Creates a new `Rectangle` from two points specified. Two verticales of the created `Rectangle` will be equal to the passed `point1` and `point2`. These would be typically the opposite vertices. |
| [getBottom](#getbottom)() | Returns the y-coordinate that is the sum of the `com.aspose.cad.Rectangle#getY()` and `com.aspose.cad.Rectangle#getHeight()` property values of this `com.aspose.cad.Rectangle` structure. |
| [getClass](#getclass)() |  |
| static [getEmpty](#getempty)() | Returns a new instance of the `com.aspose.cad.Rectangle` structure that has `com.aspose.cad.Rectangle#getX()`, `com.aspose.cad.Rectangle#getY()`, `com.aspose.cad.Rectangle#getWidth()` and `com.aspose.cad.Rectangle#getHeight()` values set to zero. |
| [getHeight](#getheight)() | Returns the height of this `com.aspose.cad.Rectangle` structure. |
| [getLeft](#getleft)() | Returns the x-coordinate of the left edge of this `com.aspose.cad.Rectangle` structure. |
| [getLocation](#getlocation)() | Returns the coordinates of the upper-left corner of this `com.aspose.cad.Rectangle` structure. |
| [getRight](#getright)() | Returns the x-coordinate that is the sum of `com.aspose.cad.Rectangle#getX()` and `com.aspose.cad.Rectangle#getWidth()` property values of this `com.aspose.cad.Rectangle` structure. |
| [getSize](#getsize)() | Returns the size of this `com.aspose.cad.Rectangle`. |
| [getTop](#gettop)() | Returns the y-coordinate of the top edge of this `com.aspose.cad.Rectangle` structure. |
| [getWidth](#getwidth)() | Returns the width of this `com.aspose.cad.Rectangle` structure. |
| [getX](#getx)() | Returns the x-coordinate of the upper-left corner of this `com.aspose.cad.Rectangle` structure. |
| [getY](#gety)() | Returns the y-coordinate of the upper-left corner of this `com.aspose.cad.Rectangle` structure. |
| [hashCode](#hashcode)() | Returns the hash code for this `com.aspose.cad.Rectangle` structure. |
| static [inflate](#inflate)(Rectangle, int, int) | Creates and returns an inflated copy of the specified `com.aspose.cad.Rectangle` structure. The copy is inflated by the specified amount. The original `com.aspose.cad.Rectangle` structure remains unmodified. |
| [inflate](#inflate_1)(int, int) | Inflates this `com.aspose.cad.Rectangle` by the specified amount. |
| [inflate](#inflate_2)(Size) | Inflates this `com.aspose.cad.Rectangle` by the specified amount. |
| static [intersect](#intersect)(Rectangle, Rectangle) | Returns a third `com.aspose.cad.Rectangle` structure that represents the intersection of two other `com.aspose.cad.Rectangle` structures. If there is no intersection, an empty `com.aspose.cad.Rectangle` is returned. |
| [intersect](#intersect_1)(Rectangle) | Replaces this `com.aspose.cad.Rectangle` with the intersection of itself and the specified `com.aspose.cad.Rectangle`. |
| [intersectsWith](#intersectswith)(Rectangle) | Determines if this rectangle intersects with `rect`. |
| [isEmpty](#isempty)() | Returns a value indicating whether all numeric properties of this `com.aspose.cad.Rectangle` have values of zero. |
| static [isEquals](#isequals)(Rectangle, Rectangle) |  |
| [normalize](#normalize)() | Normalizes the rectangle by making it's width and height positive, left less than right and top less than bottom. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [offset](#offset)(Point) | Adjusts the location of this rectangle by the specified amount. |
| [offset](#offset_1)(int, int) | Adjusts the location of this rectangle by the specified amount. |
| static [op_Equality](#op_equality)(Rectangle, Rectangle) | Tests whether two `com.aspose.cad.Rectangle` structures have equal location and size. |
| static [op_Inequality](#op_inequality)(Rectangle, Rectangle) | Tests whether two `com.aspose.cad.Rectangle` structures differ in location or size. |
| static [round](#round)(RectangleF) | Converts the specified `com.aspose.cad.RectangleF` to a `com.aspose.cad.Rectangle` by rounding the `com.aspose.cad.RectangleF` values to the nearest integer values. |
| [setBottom](#setbottom)(int) | Sets the y-coordinate that is the sum of the `com.aspose.cad.Rectangle#getY()` and `com.aspose.cad.Rectangle#getHeight()` property values of this `com.aspose.cad.Rectangle` structure. |
| [setHeight](#setheight)(int) | Sets the height of this `com.aspose.cad.Rectangle` structure. |
| [setLeft](#setleft)(int) | Sets the x-coordinate of the left edge of this `com.aspose.cad.Rectangle` structure. |
| [setLocation](#setlocation)(Point) | Sets the coordinates of the upper-left corner of this `com.aspose.cad.Rectangle` structure. |
| [setRight](#setright)(int) | Sets the x-coordinate that is the sum of `com.aspose.cad.Rectangle#getX()` and `com.aspose.cad.Rectangle#getWidth()` property values of this `com.aspose.cad.Rectangle` structure. |
| [setSize](#setsize)(Size) | Sets the size of this `com.aspose.cad.Rectangle`. |
| [setTop](#settop)(int) | Sets the y-coordinate of the top edge of this `com.aspose.cad.Rectangle` structure. |
| [setWidth](#setwidth)(int) | Sets the width of this `com.aspose.cad.Rectangle` structure. |
| [setX](#setx)(int) | Sets the x-coordinate of the upper-left corner of this `com.aspose.cad.Rectangle` structure. |
| [setY](#sety)(int) | Sets the y-coordinate of the upper-left corner of this `com.aspose.cad.Rectangle` structure. |
| [toString](#tostring)() | Converts the attributes of this `com.aspose.cad.Rectangle` to a human-readable string. |
| static [truncate](#truncate)(RectangleF) | Converts the specified `com.aspose.cad.RectangleF` to a `com.aspose.cad.Rectangle` by truncating the `com.aspose.cad.RectangleF` values. |
| static [union](#union)(Rectangle, Rectangle) | Gets a `com.aspose.cad.Rectangle` structure that contains the union of two `com.aspose.cad.Rectangle` structures. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Rectangle() {#constructor}

Initializes a new instance of the Rectangle class.

### Rectangle(int, int, int, int) {#constructor_1}

Initializes a new instance of the `com.aspose.cad.Rectangle` structure with the specified location and size.

| Parameter | Type | Description |
| --- | --- | --- |
| x | int | The x-coordinate of the upper-left corner of the rectangle. |
| y | int | The y-coordinate of the upper-left corner of the rectangle. |
| width | int | The width of the rectangle. |
| height | int | The height of the rectangle. |

### Rectangle(Point, Size) {#constructor_2}

Initializes a new instance of the `com.aspose.cad.Rectangle` structure with the specified location and size.

| Parameter | Type | Description |
| --- | --- | --- |
| location | Point | A `com.aspose.cad.Point` that represents the upper-left corner of the rectangular region. |
| size | Size | A `com.aspose.cad.Size` that represents the width and height of the rectangular region. |

### Clone() {#clone}

```java
public Rectangle Clone()
```

**Returns:** [Rectangle](../../../com.aspose.cad/rectangle/)

### CloneTo(Rectangle) {#cloneto}

```java
public void CloneTo(Rectangle that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Rectangle |  |

### ceiling(RectangleF) {#ceiling}

Converts the specified `com.aspose.cad.RectangleF` structure to a `com.aspose.cad.Rectangle` structure by rounding the `com.aspose.cad.RectangleF` values to the next higher integer values.

```java
public static Rectangle ceiling(RectangleF value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | RectangleF | The `com.aspose.cad.RectangleF` structure to be converted. |

**Returns:** Returns a `com.aspose.cad.Rectangle`.

### contains(int, int) {#contains}

Determines if the specified point is contained within this `com.aspose.cad.Rectangle` structure.

```java
public boolean contains(int x, int y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | int | The x-coordinate of the point to test. |
| y | int | The y-coordinate of the point to test. |

**Returns:** This method returns true if the point defined by `x` and `y` is contained within this `com.aspose.cad.Rectangle` structure; otherwise false.

### contains(Point) {#contains_1}

Determines if the specified point is contained within this `com.aspose.cad.Rectangle` structure.

```java
public boolean contains(Point point)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | Point | The `com.aspose.cad.Point` to test. |

**Returns:** This method returns true if the point represented by `point` is contained within this `com.aspose.cad.Rectangle` structure; otherwise false.

### contains(Rectangle) {#contains_2}

Determines if the rectangular region represented by `rect` is entirely contained within this `com.aspose.cad.Rectangle` structure.

```java
public boolean contains(Rectangle rect)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rect | Rectangle | The `com.aspose.cad.Rectangle` to test. |

**Returns:** This method returns true if the rectangular region represented by `rect` is entirely contained within this `com.aspose.cad.Rectangle` structure; otherwise false.

### equals(Object) {#equals}

Tests whether `obj` is a `com.aspose.cad.Rectangle` structure with the same location and size of this `com.aspose.cad.Rectangle` structure.

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | The `java.lang.Object` to test. |

**Returns:** This method returns true if `obj` is a `com.aspose.cad.Rectangle` structure and its `com.aspose.cad.Rectangle#getX()`, `com.aspose.cad.Rectangle#getY()`, `com.aspose.cad.Rectangle#getWidth()`, and `com.aspose.cad.Rectangle#getHeight()` properties are equal to the corresponding properties of this `com.aspose.cad.Rectangle` structure; otherwise, false.

### fromLeftTopRightBottom(int, int, int, int) {#fromlefttoprightbottom}

Creates a `com.aspose.cad.Rectangle` structure with the specified edge locations.

```java
public static Rectangle fromLeftTopRightBottom(int left, int top, int right, int bottom)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | int | The x-coordinate of the upper-left corner of this `com.aspose.cad.Rectangle` structure. |
| top | int | The y-coordinate of the upper-left corner of this `com.aspose.cad.Rectangle` structure. |
| right | int | The x-coordinate of the lower-right corner of this `com.aspose.cad.Rectangle` structure. |
| bottom | int | The y-coordinate of the lower-right corner of this `com.aspose.cad.Rectangle` structure. |

**Returns:** The new `com.aspose.cad.Rectangle` that this method creates.

### fromPoints(Point, Point) {#frompoints}

Creates a new `Rectangle` from two points specified. Two verticales of the created `Rectangle` will be equal to the passed `point1` and `point2`. These would be typically the opposite vertices.

```java
public static Rectangle fromPoints(Point point1, Point point2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point1 | Point | The first `Point` for the new rectangle. |
| point2 | Point | The second `Point` for the new rectangle. |

**Returns:** A newly created `Rectangle`.

### getBottom() {#getbottom}

Returns the y-coordinate that is the sum of the `com.aspose.cad.Rectangle#getY()` and `com.aspose.cad.Rectangle#getHeight()` property values of this `com.aspose.cad.Rectangle` structure.

```java
public int getBottom()
```

**Returns:** The y-coordinate that is the sum of `com.aspose.cad.Rectangle#getY()` and `com.aspose.cad.Rectangle#getHeight()` of this `com.aspose.cad.Rectangle`.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getEmpty() {#getempty}

Returns a new instance of the `com.aspose.cad.Rectangle` structure that has `com.aspose.cad.Rectangle#getX()`, `com.aspose.cad.Rectangle#getY()`, `com.aspose.cad.Rectangle#getWidth()` and `com.aspose.cad.Rectangle#getHeight()` values set to zero.

```java
public static Rectangle getEmpty()
```

**Returns:** a new instance of the `com.aspose.cad.Rectangle` structure that has `com.aspose.cad.Rectangle#getX()`, `com.aspose.cad.Rectangle#getY()`, `com.aspose.cad.Rectangle#getWidth()` and `com.aspose.cad.Rectangle#getHeight()` values set to zero.

### getHeight() {#getheight}

Returns the height of this `com.aspose.cad.Rectangle` structure.

```java
public int getHeight()
```

**Returns:** The height of this `com.aspose.cad.Rectangle` structure.

### getLeft() {#getleft}

Returns the x-coordinate of the left edge of this `com.aspose.cad.Rectangle` structure.

```java
public int getLeft()
```

**Returns:** The x-coordinate of the left edge of this `com.aspose.cad.Rectangle` structure.

### getLocation() {#getlocation}

Returns the coordinates of the upper-left corner of this `com.aspose.cad.Rectangle` structure.

```java
public Point getLocation()
```

**Returns:** A `com.aspose.cad.Point` that represents the upper-left corner of this `com.aspose.cad.Rectangle` structure.

### getRight() {#getright}

Returns the x-coordinate that is the sum of `com.aspose.cad.Rectangle#getX()` and `com.aspose.cad.Rectangle#getWidth()` property values of this `com.aspose.cad.Rectangle` structure.

```java
public int getRight()
```

**Returns:** The x-coordinate that is the sum of `com.aspose.cad.Rectangle#getX()` and `com.aspose.cad.Rectangle#getWidth()` of this `com.aspose.cad.Rectangle`.

### getSize() {#getsize}

Returns the size of this `com.aspose.cad.Rectangle`.

```java
public Size getSize()
```

**Returns:** A `com.aspose.cad.Size` that represents the width and height of this `com.aspose.cad.Rectangle` structure.

### getTop() {#gettop}

Returns the y-coordinate of the top edge of this `com.aspose.cad.Rectangle` structure.

```java
public int getTop()
```

**Returns:** The y-coordinate of the top edge of this `com.aspose.cad.Rectangle` structure.

### getWidth() {#getwidth}

Returns the width of this `com.aspose.cad.Rectangle` structure.

```java
public int getWidth()
```

**Returns:** The width of this `com.aspose.cad.Rectangle` structure.

### getX() {#getx}

Returns the x-coordinate of the upper-left corner of this `com.aspose.cad.Rectangle` structure.

```java
public int getX()
```

**Returns:** The x-coordinate of the upper-left corner of this `com.aspose.cad.Rectangle` structure.

### getY() {#gety}

Returns the y-coordinate of the upper-left corner of this `com.aspose.cad.Rectangle` structure.

```java
public int getY()
```

**Returns:** The y-coordinate of the upper-left corner of this `com.aspose.cad.Rectangle` structure.

### hashCode() {#hashcode}

Returns the hash code for this `com.aspose.cad.Rectangle` structure.

```java
public int hashCode()
```

**Returns:** An integer that represents the hash code for this rectangle.

### inflate(Rectangle, int, int) {#inflate}

Creates and returns an inflated copy of the specified `com.aspose.cad.Rectangle` structure. The copy is inflated by the specified amount. The original `com.aspose.cad.Rectangle` structure remains unmodified.

```java
public static Rectangle inflate(Rectangle rect, int x, int y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rect | Rectangle | The `com.aspose.cad.Rectangle` with which to start. This rectangle is not modified. |
| x | int | The amount to inflate this `com.aspose.cad.Rectangle` horizontally. |
| y | int | The amount to inflate this `com.aspose.cad.Rectangle` vertically. |

**Returns:** The inflated `com.aspose.cad.Rectangle`.

### inflate(int, int) {#inflate_1}

Inflates this `com.aspose.cad.Rectangle` by the specified amount.

```java
public void inflate(int width, int height)
```

| Parameter | Type | Description |
| --- | --- | --- |
| width | int | The amount to inflate this `com.aspose.cad.Rectangle` horizontally. |
| height | int | The amount to inflate this `com.aspose.cad.Rectangle` vertically. |

### inflate(Size) {#inflate_2}

Inflates this `com.aspose.cad.Rectangle` by the specified amount.

```java
public void inflate(Size size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size | Size | The amount to inflate this rectangle. |

### intersect(Rectangle, Rectangle) {#intersect}

Returns a third `com.aspose.cad.Rectangle` structure that represents the intersection of two other `com.aspose.cad.Rectangle` structures. If there is no intersection, an empty `com.aspose.cad.Rectangle` is returned.

```java
public static Rectangle intersect(Rectangle a, Rectangle b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | Rectangle | A first rectangle to intersect. |
| b | Rectangle | A second rectangle to intersect. |

**Returns:** A `com.aspose.cad.Rectangle` that represents the intersection of `a` and `b`.

### intersect(Rectangle) {#intersect_1}

Replaces this `com.aspose.cad.Rectangle` with the intersection of itself and the specified `com.aspose.cad.Rectangle`.

```java
public void intersect(Rectangle rect)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rect | Rectangle | The `com.aspose.cad.Rectangle` with which to intersect. |

### intersectsWith(Rectangle) {#intersectswith}

Determines if this rectangle intersects with `rect`.

```java
public boolean intersectsWith(Rectangle rect)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rect | Rectangle | The rectangle to test. |

**Returns:** This method returns true if there is any intersection, otherwise false.

### isEmpty() {#isempty}

Returns a value indicating whether all numeric properties of this `com.aspose.cad.Rectangle` have values of zero.

```java
public boolean isEmpty()
```

**Returns:** This property returns true if the `com.aspose.cad.Rectangle#getWidth()`, `com.aspose.cad.Rectangle#getHeight()`, `com.aspose.cad.Rectangle#getX()`, and `com.aspose.cad.Rectangle#getY()` properties of this `com.aspose.cad.Rectangle` all have values of zero; otherwise, false.

### isEquals(Rectangle, Rectangle) {#isequals}

```java
public static boolean isEquals(Rectangle obj1, Rectangle obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | Rectangle |  |
| obj2 | Rectangle |  |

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

### offset(Point) {#offset}

Adjusts the location of this rectangle by the specified amount.

```java
public void offset(Point pos)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pos | Point | Amount to offset the location. |

### offset(int, int) {#offset_1}

Adjusts the location of this rectangle by the specified amount.

```java
public void offset(int x, int y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | int | The horizontal offset. |
| y | int | The vertical offset. |

### op_Equality(Rectangle, Rectangle) {#op_equality}

Tests whether two `com.aspose.cad.Rectangle` structures have equal location and size.

```java
public static boolean op_Equality(Rectangle left, Rectangle right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Rectangle | The `com.aspose.cad.Rectangle` structure that is to the left of the equality operator. |
| right | Rectangle | The `com.aspose.cad.Rectangle` structure that is to the right of the equality operator. |

**Returns:** This operator returns true if the two `com.aspose.cad.Rectangle` structures have equal `com.aspose.cad.Rectangle#getX()`, `com.aspose.cad.Rectangle#getY()`, `com.aspose.cad.Rectangle#getWidth()`, and `com.aspose.cad.Rectangle#getHeight()` properties.

### op_Inequality(Rectangle, Rectangle) {#op_inequality}

Tests whether two `com.aspose.cad.Rectangle` structures differ in location or size.

```java
public static boolean op_Inequality(Rectangle left, Rectangle right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Rectangle | The `com.aspose.cad.Rectangle` structure that is to the left of the inequality operator. |
| right | Rectangle | The `com.aspose.cad.Rectangle` structure that is to the right of the inequality operator. |

**Returns:** This operator returns true if any of the `com.aspose.cad.Rectangle#getX()`, `com.aspose.cad.Rectangle#getY()`, `com.aspose.cad.Rectangle#getWidth()` or `com.aspose.cad.Rectangle#getHeight()` properties of the two `com.aspose.cad.Rectangle` structures are unequal; otherwise false.

### round(RectangleF) {#round}

Converts the specified `com.aspose.cad.RectangleF` to a `com.aspose.cad.Rectangle` by rounding the `com.aspose.cad.RectangleF` values to the nearest integer values.

```java
public static Rectangle round(RectangleF value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | RectangleF | The `com.aspose.cad.RectangleF` to be converted. |

**Returns:** A new `com.aspose.cad.Rectangle`.

### setBottom(int) {#setbottom}

Sets the y-coordinate that is the sum of the `com.aspose.cad.Rectangle#getY()` and `com.aspose.cad.Rectangle#getHeight()` property values of this `com.aspose.cad.Rectangle` structure.

```java
public void setBottom(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The y-coordinate that is the sum of `com.aspose.cad.Rectangle#getY()` and `com.aspose.cad.Rectangle#getHeight()` of this `com.aspose.cad.Rectangle`. |

### setHeight(int) {#setheight}

Sets the height of this `com.aspose.cad.Rectangle` structure.

```java
public void setHeight(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The height of this `com.aspose.cad.Rectangle` structure. |

### setLeft(int) {#setleft}

Sets the x-coordinate of the left edge of this `com.aspose.cad.Rectangle` structure.

```java
public void setLeft(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The x-coordinate of the left edge of this `com.aspose.cad.Rectangle` structure. |

### setLocation(Point) {#setlocation}

Sets the coordinates of the upper-left corner of this `com.aspose.cad.Rectangle` structure.

```java
public void setLocation(Point value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Point | A `Point` that represents the upper-left corner of this `com.aspose.cad.Rectangle` structure. |

### setRight(int) {#setright}

Sets the x-coordinate that is the sum of `com.aspose.cad.Rectangle#getX()` and `com.aspose.cad.Rectangle#getWidth()` property values of this `com.aspose.cad.Rectangle` structure.

```java
public void setRight(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The x-coordinate that is the sum of `com.aspose.cad.Rectangle#getX()` and `com.aspose.cad.Rectangle#getWidth()` of this `com.aspose.cad.Rectangle`. |

### setSize(Size) {#setsize}

Sets the size of this `com.aspose.cad.Rectangle`.

```java
public void setSize(Size value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Size | A `com.aspose.cad.Size` that represents the width and height of this `com.aspose.cad.Rectangle` structure. |

### setTop(int) {#settop}

Sets the y-coordinate of the top edge of this `com.aspose.cad.Rectangle` structure.

```java
public void setTop(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The y-coordinate of the top edge of this `com.aspose.cad.Rectangle` structure. |

### setWidth(int) {#setwidth}

Sets the width of this `com.aspose.cad.Rectangle` structure.

```java
public void setWidth(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The width of this `com.aspose.cad.Rectangle` structure. |

### setX(int) {#setx}

Sets the x-coordinate of the upper-left corner of this `com.aspose.cad.Rectangle` structure.

```java
public void setX(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The x-coordinate of the upper-left corner of this `com.aspose.cad.Rectangle` structure. |

### setY(int) {#sety}

Sets the y-coordinate of the upper-left corner of this `com.aspose.cad.Rectangle` structure.

```java
public void setY(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The y-coordinate of the upper-left corner of this `com.aspose.cad.Rectangle` structure. |

### toString() {#tostring}

Converts the attributes of this `com.aspose.cad.Rectangle` to a human-readable string.

```java
public String toString()
```

**Returns:** A string that contains the position, width, and height of this `com.aspose.cad.Rectangle` structure.

### truncate(RectangleF) {#truncate}

Converts the specified `com.aspose.cad.RectangleF` to a `com.aspose.cad.Rectangle` by truncating the `com.aspose.cad.RectangleF` values.

```java
public static Rectangle truncate(RectangleF value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | RectangleF | The `com.aspose.cad.RectangleF` to be converted. |

**Returns:** A new `com.aspose.cad.Rectangle`.

### union(Rectangle, Rectangle) {#union}

Gets a `com.aspose.cad.Rectangle` structure that contains the union of two `com.aspose.cad.Rectangle` structures.

```java
public static Rectangle union(Rectangle a, Rectangle b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | Rectangle | A first rectangle to union. |
| b | Rectangle | A second rectangle to union. |

**Returns:** A `com.aspose.cad.Rectangle` structure that bounds the union of the two `com.aspose.cad.Rectangle` structures.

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

