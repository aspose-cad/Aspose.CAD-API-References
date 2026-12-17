---
title: "Size Class"
linktitle: "Size"
articleTitle: "Size"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.Size class. Represents size."
type: docs
weight: 850
url: "/java/com.aspose.cad/size/"
keywords: "Size, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Size class

Represents size.

```java
public class Size extends com.aspose.ms.lang.Struct<Size>
```

## Constructors

| Name | Description |
| --- | --- |
| [Size](#constructor)() | Initializes a new instance of the Size class. |
| [Size](#constructor_1)(Point) | Initializes a new instance of the `com.aspose.cad.Size` structure from the specified `com.aspose.cad.Point`. |
| [Size](#constructor_2)(int, int) | Initializes a new instance of the `com.aspose.cad.Size` structure from the specified dimensions. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Size) |  |
| static [add](#add)(Size, Size) | Adds the width and height of one `com.aspose.cad.Size` structure to the width and height of another `com.aspose.cad.Size` structure. |
| static [ceiling](#ceiling)(SizeF) | Converts the specified `com.aspose.cad.SizeF` structure to a `com.aspose.cad.Size` structure by rounding the values of the `com.aspose.cad.Size` structure to the next higher integer values. |
| [equals](#equals)(Object) | Tests to see whether the specified object is a `com.aspose.cad.Size` with the same dimensions as this `com.aspose.cad.Size`. |
| [getClass](#getclass)() |  |
| static [getEmpty](#getempty)() | Returns a new instance of the `com.aspose.cad.Size` structure that has `com.aspose.cad.Size#getWidth()` and `com.aspose.cad.Size#getHeight()` values set to zero. |
| [getHeight](#getheight)() | Returns the vertical component of this `com.aspose.cad.Size`. |
| [getWidth](#getwidth)() | Returns the horizontal component of this `com.aspose.cad.Size`. |
| [hashCode](#hashcode)() | Returns a hash code for this `com.aspose.cad.Size` structure. |
| [isEmpty](#isempty)() | Returns a value indicating whether this `com.aspose.cad.Size` has width and height of 0. |
| static [isEquals](#isequals)(Size, Size) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Addition](#op_addition)(Size, Size) | Adds the width and height of one `com.aspose.cad.Size` structure to the width and height of another `com.aspose.cad.Size` structure. |
| static [op_Equality](#op_equality)(Size, Size) | Tests whether two `com.aspose.cad.Size` structures are equal. |
| static [op_Inequality](#op_inequality)(Size, Size) | Tests whether two `com.aspose.cad.Size` structures are different. |
| static [op_Subtraction](#op_subtraction)(Size, Size) | Subtracts the width and height of one `com.aspose.cad.Size` structure from the width and height of another `com.aspose.cad.Size` structure. |
| static [round](#round)(SizeF) | Converts the specified `com.aspose.cad.SizeF` structure to a `com.aspose.cad.Size` structure by rounding the values of the `com.aspose.cad.SizeF` structure to the nearest integer values. |
| [setHeight](#setheight)(int) | Sets the vertical component of this `com.aspose.cad.Size`. |
| [setWidth](#setwidth)(int) | Sets the horizontal component of this `com.aspose.cad.Size`. |
| static [subtract](#subtract)(Size, Size) | Subtracts the width and height of one `com.aspose.cad.Size` structure from the width and height of another `com.aspose.cad.Size` structure. |
| [toString](#tostring)() | Creates a human-readable string that represents this `com.aspose.cad.Size`. |
| static [to_Point](#to_point)(Size) | Converts the specified `com.aspose.cad.Size` to a `com.aspose.cad.Point`. |
| static [to_SizeF](#to_sizef)(Size) | Converts the specified `com.aspose.cad.Size` to a `com.aspose.cad.SizeF`. |
| static [truncate](#truncate)(SizeF) | Converts the specified `com.aspose.cad.SizeF` structure to a `com.aspose.cad.Size` structure by truncating the values of the `com.aspose.cad.SizeF` structure to the next lower integer values. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Size() {#constructor}

Initializes a new instance of the Size class.

### Size(Point) {#constructor_1}

Initializes a new instance of the `com.aspose.cad.Size` structure from the specified `com.aspose.cad.Point`.

| Parameter | Type | Description |
| --- | --- | --- |
| point | Point | The `com.aspose.cad.Point` from which to initialize this `com.aspose.cad.Size`. |

### Size(int, int) {#constructor_2}

Initializes a new instance of the `com.aspose.cad.Size` structure from the specified dimensions.

| Parameter | Type | Description |
| --- | --- | --- |
| width | int | The width component of the new `com.aspose.cad.Size`. |
| height | int | The height component of the new `com.aspose.cad.Size`. |

### Clone() {#clone}

```java
public Size Clone()
```

**Returns:** [Size](../../../com.aspose.cad/size/)

### CloneTo(Size) {#cloneto}

```java
public void CloneTo(Size that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Size |  |

### add(Size, Size) {#add}

Adds the width and height of one `com.aspose.cad.Size` structure to the width and height of another `com.aspose.cad.Size` structure.

```java
public static Size add(Size size1, Size size2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size1 | Size | The first `com.aspose.cad.Size` to add. |
| size2 | Size | The second `com.aspose.cad.Size` to add. |

**Returns:** A `com.aspose.cad.Size` structure that is the result of the addition operation.

### ceiling(SizeF) {#ceiling}

Converts the specified `com.aspose.cad.SizeF` structure to a `com.aspose.cad.Size` structure by rounding the values of the `com.aspose.cad.Size` structure to the next higher integer values.

```java
public static Size ceiling(SizeF size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size | SizeF | The `com.aspose.cad.SizeF` structure to convert. |

**Returns:** The `com.aspose.cad.Size` structure this method converts to.

### equals(Object) {#equals}

Tests to see whether the specified object is a `com.aspose.cad.Size` with the same dimensions as this `com.aspose.cad.Size`.

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | The `java.lang.Object` to test. |

**Returns:** `true` if `obj` is a `com.aspose.cad.Size` and has the same width and height as this `com.aspose.cad.Size`; otherwise, false.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getEmpty() {#getempty}

Returns a new instance of the `com.aspose.cad.Size` structure that has `com.aspose.cad.Size#getWidth()` and `com.aspose.cad.Size#getHeight()` values set to zero.

```java
public static Size getEmpty()
```

**Returns:** a new instance of the `com.aspose.cad.Size` structure that has `com.aspose.cad.Size#getWidth()` and `com.aspose.cad.Size#getHeight()` values set to zero.

### getHeight() {#getheight}

Returns the vertical component of this `com.aspose.cad.Size`.

```java
public int getHeight()
```

**Returns:** the vertical component of this `com.aspose.cad.Size`.

### getWidth() {#getwidth}

Returns the horizontal component of this `com.aspose.cad.Size`.

```java
public int getWidth()
```

**Returns:** the horizontal component of this `com.aspose.cad.Size`.

### hashCode() {#hashcode}

Returns a hash code for this `com.aspose.cad.Size` structure.

```java
public int hashCode()
```

**Returns:** An integer value that specifies a hash value for this `com.aspose.cad.Size` structure.

### isEmpty() {#isempty}

Returns a value indicating whether this `com.aspose.cad.Size` has width and height of 0.

```java
public boolean isEmpty()
```

**Returns:** a value indicating whether this `com.aspose.cad.Size` has width and height of 0.

### isEquals(Size, Size) {#isequals}

```java
public static boolean isEquals(Size obj1, Size obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | Size |  |
| obj2 | Size |  |

**Returns:** boolean

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Addition(Size, Size) {#op_addition}

Adds the width and height of one `com.aspose.cad.Size` structure to the width and height of another `com.aspose.cad.Size` structure.

```java
public static Size op_Addition(Size size1, Size size2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size1 | Size | The first `com.aspose.cad.Size` to add. |
| size2 | Size | The second `com.aspose.cad.Size` to add. |

**Returns:** A `com.aspose.cad.Size` structure that is the result of the addition operation.

### op_Equality(Size, Size) {#op_equality}

Tests whether two `com.aspose.cad.Size` structures are equal.

```java
public static boolean op_Equality(Size size1, Size size2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size1 | Size | The `com.aspose.cad.Size` structure on the left side of the equality operator. |
| size2 | Size | The `com.aspose.cad.Size` structure on the right of the equality operator. |

**Returns:** `true` if `size1` and `size2` have equal width and height; otherwise, false.

### op_Inequality(Size, Size) {#op_inequality}

Tests whether two `com.aspose.cad.Size` structures are different.

```java
public static boolean op_Inequality(Size size1, Size size2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size1 | Size | The `com.aspose.cad.Size` structure on the left of the inequality operator. |
| size2 | Size | The `com.aspose.cad.Size` structure on the right of the inequality operator. |

**Returns:** `true` if `size1` and `size2` differ either in width or height; false if `size1` and `size2` are equal.

### op_Subtraction(Size, Size) {#op_subtraction}

Subtracts the width and height of one `com.aspose.cad.Size` structure from the width and height of another `com.aspose.cad.Size` structure.

```java
public static Size op_Subtraction(Size size1, Size size2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size1 | Size | The `com.aspose.cad.Size` structure on the left side of the subtraction operator. |
| size2 | Size | The `com.aspose.cad.Size` structure on the right side of the subtraction operator. |

**Returns:** A `com.aspose.cad.Size` structure that is the result of the subtraction operation.

### round(SizeF) {#round}

Converts the specified `com.aspose.cad.SizeF` structure to a `com.aspose.cad.Size` structure by rounding the values of the `com.aspose.cad.SizeF` structure to the nearest integer values.

```java
public static Size round(SizeF size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size | SizeF | The `com.aspose.cad.SizeF` structure to convert. |

**Returns:** The `com.aspose.cad.Size` structure this method converts to.

### setHeight(int) {#setheight}

Sets the vertical component of this `com.aspose.cad.Size`.

```java
public void setHeight(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the vertical component of this `com.aspose.cad.Size`. |

### setWidth(int) {#setwidth}

Sets the horizontal component of this `com.aspose.cad.Size`.

```java
public void setWidth(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the horizontal component of this `com.aspose.cad.Size`. |

### subtract(Size, Size) {#subtract}

Subtracts the width and height of one `com.aspose.cad.Size` structure from the width and height of another `com.aspose.cad.Size` structure.

```java
public static Size subtract(Size size1, Size size2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size1 | Size | The `com.aspose.cad.Size` structure on the left side of the subtraction operator. |
| size2 | Size | The `com.aspose.cad.Size` structure on the right side of the subtraction operator. |

**Returns:** The `com.aspose.cad.Size` that is a result of the subtraction operation.

### toString() {#tostring}

Creates a human-readable string that represents this `com.aspose.cad.Size`.

```java
public String toString()
```

**Returns:** A string that represents this `com.aspose.cad.Size`.

### to_Point(Size) {#to_point}

Converts the specified `com.aspose.cad.Size` to a `com.aspose.cad.Point`.

```java
public static Point to_Point(Size size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size | Size | The `com.aspose.cad.Size` to convert. |

**Returns:** The `com.aspose.cad.Point` structure to which this operator converts.

### to_SizeF(Size) {#to_sizef}

Converts the specified `com.aspose.cad.Size` to a `com.aspose.cad.SizeF`.

```java
public static SizeF to_SizeF(Size size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size | Size | The `com.aspose.cad.Size` to convert. |

**Returns:** The `com.aspose.cad.SizeF` structure to which this operator converts.

### truncate(SizeF) {#truncate}

Converts the specified `com.aspose.cad.SizeF` structure to a `com.aspose.cad.Size` structure by truncating the values of the `com.aspose.cad.SizeF` structure to the next lower integer values.

```java
public static Size truncate(SizeF size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size | SizeF | The `com.aspose.cad.SizeF` structure to convert. |

**Returns:** The `com.aspose.cad.Size` structure this method converts to.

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

