---
title: "SizeF Class"
linktitle: "SizeF"
articleTitle: "SizeF"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.SizeF class. Stores an ordered pair of floating-point numbers, typically the width and height of a rectangle."
type: docs
weight: 860
url: "/java/com.aspose.cad/sizef/"
keywords: "SizeF, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## SizeF class

Stores an ordered pair of floating-point numbers, typically the width and height of a rectangle.

```java
public class SizeF extends com.aspose.ms.lang.Struct<SizeF>
```

## Constructors

| Name | Description |
| --- | --- |
| [SizeF](#constructor)() | Initializes a new instance of the SizeF class. |
| [SizeF](#constructor_1)(SizeF) | Initializes a new instance of the `com.aspose.cad.SizeF` structure from the specified `com.aspose.cad.SizeF`. |
| [SizeF](#constructor_2)(PointF) | Initializes a new instance of the `com.aspose.cad.SizeF` structure from the specified `com.aspose.cad.PointF`. |
| [SizeF](#constructor_3)(float, float) | Initializes a new instance of the `com.aspose.cad.SizeF` structure from the specified dimensions. |
| [SizeF](#constructor_4)(float, float, float) | Initializes a new instance of the `SizeF` struct. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(SizeF) |  |
| static [add](#add)(SizeF, SizeF) | Adds the width and height of one `com.aspose.cad.SizeF` structure to the width and height of another `com.aspose.cad.SizeF` structure. |
| [equals](#equals)(Object) | Tests to see whether the specified object is a `com.aspose.cad.SizeF` with the same dimensions as this `com.aspose.cad.SizeF`. |
| [getClass](#getclass)() |  |
| [getDepth](#getdepth)() | Returns the depth. |
| static [getEmpty](#getempty)() | Returns a new instance of the `com.aspose.cad.SizeF` structure that has `com.aspose.cad.SizeF#getWidth()` and `com.aspose.cad.SizeF#getHeight()` values set to zero. |
| [getHeight](#getheight)() | Returns the vertical component of this `com.aspose.cad.SizeF`. |
| [getWidth](#getwidth)() | Returns the horizontal component of this `com.aspose.cad.SizeF`. |
| [hashCode](#hashcode)() | Returns a hash code for this `com.aspose.cad.Size` structure. |
| [isEmpty](#isempty)() | Returns a value indicating whether this `com.aspose.cad.SizeF` has zero width and height. |
| static [isEquals](#isequals)(SizeF, SizeF) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Addition](#op_addition)(SizeF, SizeF) | Adds the width and height of one `com.aspose.cad.SizeF` structure to the width and height of another `com.aspose.cad.SizeF` structure. |
| static [op_Equality](#op_equality)(SizeF, SizeF) | Tests whether two `com.aspose.cad.SizeF` structures are equal. |
| static [op_Inequality](#op_inequality)(SizeF, SizeF) | Tests whether two `com.aspose.cad.SizeF` structures are different. |
| static [op_Subtraction](#op_subtraction)(SizeF, SizeF) | Subtracts the width and height of one `com.aspose.cad.SizeF` structure from the width and height of another `com.aspose.cad.SizeF` structure. |
| [setDepth](#setdepth)(float) | Sets the depth. |
| [setHeight](#setheight)(float) | Sets the vertical component of this `com.aspose.cad.SizeF`. |
| [setWidth](#setwidth)(float) | Sets the horizontal component of this `com.aspose.cad.SizeF`. |
| static [subtract](#subtract)(SizeF, SizeF) | Subtracts the width and height of one `com.aspose.cad.SizeF` structure from the width and height of another `com.aspose.cad.SizeF` structure. |
| [toPointF](#topointf)() | Converts a `com.aspose.cad.SizeF` to a `com.aspose.cad.PointF`. |
| [toSize](#tosize)() | Converts a `com.aspose.cad.SizeF` to a `com.aspose.cad.Size` structure with truncated size values. |
| [toString](#tostring)() | Creates a human-readable string that represents this `com.aspose.cad.SizeF`. |
| static [to_PointF](#to_pointf)(SizeF) | Converts the specified `com.aspose.cad.SizeF` to a `com.aspose.cad.PointF`. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### SizeF() {#constructor}

Initializes a new instance of the SizeF class.

### SizeF(SizeF) {#constructor_1}

Initializes a new instance of the `com.aspose.cad.SizeF` structure from the specified `com.aspose.cad.SizeF`.

| Parameter | Type | Description |
| --- | --- | --- |
| size | SizeF | The `com.aspose.cad.SizeF` from which to create the new `com.aspose.cad.SizeF`. |

### SizeF(PointF) {#constructor_2}

Initializes a new instance of the `com.aspose.cad.SizeF` structure from the specified `com.aspose.cad.PointF`.

| Parameter | Type | Description |
| --- | --- | --- |
| point | PointF | The `com.aspose.cad.PointF` from which to initialize this `com.aspose.cad.SizeF`. |

### SizeF(float, float) {#constructor_3}

Initializes a new instance of the `com.aspose.cad.SizeF` structure from the specified dimensions.

| Parameter | Type | Description |
| --- | --- | --- |
| width | float | The width component of the new `com.aspose.cad.SizeF`. |
| height | float | The height component of the new `com.aspose.cad.SizeF`. |

### SizeF(float, float, float) {#constructor_4}

Initializes a new instance of the `SizeF` struct.

| Parameter | Type | Description |
| --- | --- | --- |
| width | float | The width. |
| height | float | The height. |
| depth | float | The depth. |

### Clone() {#clone}

```java
public SizeF Clone()
```

**Returns:** [SizeF](../../../com.aspose.cad/sizef/)

### CloneTo(SizeF) {#cloneto}

```java
public void CloneTo(SizeF that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | SizeF |  |

### add(SizeF, SizeF) {#add}

Adds the width and height of one `com.aspose.cad.SizeF` structure to the width and height of another `com.aspose.cad.SizeF` structure.

```java
public static SizeF add(SizeF size1, SizeF size2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size1 | SizeF | The first `com.aspose.cad.SizeF` to add. |
| size2 | SizeF | The second `com.aspose.cad.SizeF` to add. |

**Returns:** A `com.aspose.cad.SizeF` structure that is the result of the addition operation.

### equals(Object) {#equals}

Tests to see whether the specified object is a `com.aspose.cad.SizeF` with the same dimensions as this `com.aspose.cad.SizeF`.

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | The `java.lang.Object` to test. |

**Returns:** This method returns true if `obj` is a `com.aspose.cad.SizeF` and has the same width and height as this `com.aspose.cad.SizeF`; otherwise, false.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDepth() {#getdepth}

Returns the depth.

The depth.

```java
public final float getDepth()
```

**Returns:** the depth.

### getEmpty() {#getempty}

Returns a new instance of the `com.aspose.cad.SizeF` structure that has `com.aspose.cad.SizeF#getWidth()` and `com.aspose.cad.SizeF#getHeight()` values set to zero.

```java
public static SizeF getEmpty()
```

**Returns:** a new instance of the `com.aspose.cad.SizeF` structure that has `com.aspose.cad.SizeF#getWidth()` and `com.aspose.cad.SizeF#getHeight()` values set to zero.

### getHeight() {#getheight}

Returns the vertical component of this `com.aspose.cad.SizeF`.

```java
public float getHeight()
```

**Returns:** The vertical component of this `com.aspose.cad.SizeF`, typically measured in pixels.

### getWidth() {#getwidth}

Returns the horizontal component of this `com.aspose.cad.SizeF`.

```java
public float getWidth()
```

**Returns:** The horizontal component of this `com.aspose.cad.SizeF`, typically measured in pixels.

### hashCode() {#hashcode}

Returns a hash code for this `com.aspose.cad.Size` structure.

```java
public int hashCode()
```

**Returns:** An integer value that specifies a hash value for this `com.aspose.cad.Size` structure.

### isEmpty() {#isempty}

Returns a value indicating whether this `com.aspose.cad.SizeF` has zero width and height.

```java
public boolean isEmpty()
```

**Returns:** This property returns true when this `com.aspose.cad.SizeF` has both a width and height of zero; otherwise, false.

### isEquals(SizeF, SizeF) {#isequals}

```java
public static boolean isEquals(SizeF obj1, SizeF obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | SizeF |  |
| obj2 | SizeF |  |

**Returns:** boolean

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Addition(SizeF, SizeF) {#op_addition}

Adds the width and height of one `com.aspose.cad.SizeF` structure to the width and height of another `com.aspose.cad.SizeF` structure.

```java
public static SizeF op_Addition(SizeF size1, SizeF size2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size1 | SizeF | The first `com.aspose.cad.SizeF` to add. |
| size2 | SizeF | The second `com.aspose.cad.SizeF` to add. |

**Returns:** A `com.aspose.cad.SizeF` structure that is the result of the addition operation.

### op_Equality(SizeF, SizeF) {#op_equality}

Tests whether two `com.aspose.cad.SizeF` structures are equal.

```java
public static boolean op_Equality(SizeF size1, SizeF size2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size1 | SizeF | The `com.aspose.cad.SizeF` structure on the left side of the equality operator. |
| size2 | SizeF | The `com.aspose.cad.SizeF` structure on the right of the equality operator. |

**Returns:** This operator returns true if `size1` and `size2` have equal width and height; otherwise, false.

### op_Inequality(SizeF, SizeF) {#op_inequality}

Tests whether two `com.aspose.cad.SizeF` structures are different.

```java
public static boolean op_Inequality(SizeF size1, SizeF size2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size1 | SizeF | The `com.aspose.cad.SizeF` structure on the left of the inequality operator. |
| size2 | SizeF | The `com.aspose.cad.SizeF` structure on the right of the inequality operator. |

**Returns:** This operator returns true if `size1` and `size2` differ either in width or height; false if `size1` and `size2` are equal.

### op_Subtraction(SizeF, SizeF) {#op_subtraction}

Subtracts the width and height of one `com.aspose.cad.SizeF` structure from the width and height of another `com.aspose.cad.SizeF` structure.

```java
public static SizeF op_Subtraction(SizeF size1, SizeF size2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size1 | SizeF | The `com.aspose.cad.SizeF` on the left side of the subtraction operator. |
| size2 | SizeF | The `com.aspose.cad.SizeF` on the right side of the subtraction operator. |

**Returns:** A `com.aspose.cad.SizeF` that is the result of the subtraction operation.

### setDepth(float) {#setdepth}

Sets the depth.

The depth.

```java
public final void setDepth(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the depth. |

### setHeight(float) {#setheight}

Sets the vertical component of this `com.aspose.cad.SizeF`.

```java
public void setHeight(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the vertical component of this `com.aspose.cad.SizeF`. |

### setWidth(float) {#setwidth}

Sets the horizontal component of this `com.aspose.cad.SizeF`.

```java
public void setWidth(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | the horizontal component of this `com.aspose.cad.SizeF`. |

### subtract(SizeF, SizeF) {#subtract}

Subtracts the width and height of one `com.aspose.cad.SizeF` structure from the width and height of another `com.aspose.cad.SizeF` structure.

```java
public static SizeF subtract(SizeF size1, SizeF size2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size1 | SizeF | The `com.aspose.cad.SizeF` structure on the left side of the subtraction operator. |
| size2 | SizeF | The `com.aspose.cad.SizeF` structure on the right side of the subtraction operator. |

**Returns:** The `com.aspose.cad.SizeF` that is a result of the subtraction operation.

### toPointF() {#topointf}

Converts a `com.aspose.cad.SizeF` to a `com.aspose.cad.PointF`.

```java
public PointF toPointF()
```

**Returns:** Returns a `com.aspose.cad.PointF` structure.

### toSize() {#tosize}

Converts a `com.aspose.cad.SizeF` to a `com.aspose.cad.Size` structure with truncated size values.

```java
public Size toSize()
```

**Returns:** Returns a `com.aspose.cad.Size` structure.

### toString() {#tostring}

Creates a human-readable string that represents this `com.aspose.cad.SizeF`.

```java
public String toString()
```

**Returns:** A string that represents this `com.aspose.cad.SizeF`.

### to_PointF(SizeF) {#to_pointf}

Converts the specified `com.aspose.cad.SizeF` to a `com.aspose.cad.PointF`.

```java
public static PointF to_PointF(SizeF size)
```

| Parameter | Type | Description |
| --- | --- | --- |
| size | SizeF | The `com.aspose.cad.SizeF` structure to be converted |

**Returns:** The `com.aspose.cad.PointF` structure to which this operator converts.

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

