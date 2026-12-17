---
title: "CgmRectangle Class"
linktitle: "CgmRectangle"
articleTitle: "CgmRectangle"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.classes.CgmRectangle class."
type: docs
weight: 60
url: "/java/com.aspose.cad.fileformats.cgm.classes/cgmrectangle/"
keywords: "CgmRectangle, com.aspose.cad.fileformats.cgm.classes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CgmRectangle class



```java
public class CgmRectangle extends com.aspose.ms.lang.Struct<CgmRectangle> implements Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [CgmRectangle](#constructor)() | Initializes a new instance of the CgmRectangle class. |
| [CgmRectangle](#constructor_1)(double, double, double, double) | Initializes a new instance of the CgmRectangle class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(CgmRectangle) |  |
| [clone](#clone)() |  |
| [contains](#contains)(CgmPoint) | Determines if the specified point is contained within this rectangle. |
| [contains](#contains_1)(double, double) | Determines if the specified point is contained within this rectangle. |
| [contains](#contains_2)(CgmPoint, double) | Determines if the specified point is contained within this rectangle. |
| [contains](#contains_3)(double, double, double) | Determines if the specified point is contained within this rectangle. |
| [equals](#equals)(Object) |  |
| static [fromPoints](#frompoints)(CgmPoint, CgmPoint, CgmPoint, CgmPoint) | Create a rectangle from the rectangle points. |
| [getClass](#getclass)() |  |
| [getHeight](#getheight)() |  |
| [getWidth](#getwidth)() |  |
| [getX](#getx)() |  |
| [getY](#gety)() |  |
| [hashCode](#hashcode)() |  |
| [isEmpty](#isempty)() | Tests whether the width or height of this `CgmRectangle` is zero. |
| static [isEquals](#isequals)(CgmRectangle, CgmRectangle) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static EMPTY | Represents an instance of the CGMRectangle class with its members uninitialized. |

### CgmRectangle() {#constructor}

Initializes a new instance of the CgmRectangle class.

### CgmRectangle(double, double, double, double) {#constructor_1}

Initializes a new instance of the CgmRectangle class.

| Parameter | Type | Description |
| --- | --- | --- |
| x | double |  |
| y | double |  |
| width | double |  |
| height | double |  |

### Clone() {#clone}

```java
public CgmRectangle Clone()
```

**Returns:** [CgmRectangle](../../../com.aspose.cad.fileformats.cgm.classes/cgmrectangle/)

### CloneTo(CgmRectangle) {#cloneto}

```java
public void CloneTo(CgmRectangle that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | CgmRectangle |  |

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### contains(CgmPoint) {#contains}

Determines if the specified point is contained within this rectangle.

```java
public final boolean contains(CgmPoint point)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | CgmPoint | The point to test. |

**Returns:** This method returns true if the point defined by `x` and `y` is contained within this rectangle; otherwise false.

### contains(double, double) {#contains_1}

Determines if the specified point is contained within this rectangle.

```java
public final boolean contains(double x, double y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | double | The x-coordinate of the point to test. |
| y | double | The y-coordinate of the point to test. |

**Returns:** This method returns true if the point defined by `x` and `y` is contained within this rectangle; otherwise false.

### contains(CgmPoint, double) {#contains_2}

Determines if the specified point is contained within this rectangle.

```java
public final boolean contains(CgmPoint point, double maxDistance)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | CgmPoint | The point to test. |
| maxDistance | double | The maximum distance to the rectangle border. |

**Returns:** This method returns true if the point defined by `x` and `y` is contained within this rectangle; otherwise false.

### contains(double, double, double) {#contains_3}

Determines if the specified point is contained within this rectangle.

```java
public final boolean contains(double x, double y, double maxDistance)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | double | The x-coordinate of the point to test. |
| y | double | The y-coordinate of the point to test. |
| maxDistance | double | The maximum distance to the rectangle border. |

**Returns:** This method returns true if the point defined by `x` and `y` is contained within this rectangle; otherwise false.

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### fromPoints(CgmPoint, CgmPoint, CgmPoint, CgmPoint) {#frompoints}

Create a rectangle from the rectangle points.

```java
public static CgmRectangle fromPoints(CgmPoint leftUpperCorner, CgmPoint rightUpperCorner, CgmPoint leftLowerCorner, CgmPoint rightLowerCorner)
```

| Parameter | Type | Description |
| --- | --- | --- |
| leftUpperCorner | CgmPoint | The left upper corner. |
| rightUpperCorner | CgmPoint | The right upper corner. |
| leftLowerCorner | CgmPoint | The left lower corner. |
| rightLowerCorner | CgmPoint | The right lower corner. |

**Returns:** [CgmRectangle](../../../com.aspose.cad.fileformats.cgm.classes/cgmrectangle/)

| Exception | Condition |
| --- | --- |
| NotImplementedException | NotImplementedException |

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getHeight() {#getheight}

```java
public final double getHeight()
```

**Returns:** double

### getWidth() {#getwidth}

```java
public final double getWidth()
```

**Returns:** double

### getX() {#getx}

```java
public final double getX()
```

**Returns:** double

### getY() {#gety}

```java
public final double getY()
```

**Returns:** double

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isEmpty() {#isempty}

Tests whether the width or height of this [`CgmRectangle`](../cgmrectangle/) is zero.

```java
public final boolean isEmpty()
```

**Returns:** `true` if the width or height is zero; otherwise, `false`

### isEquals(CgmRectangle, CgmRectangle) {#isequals}

```java
public static boolean isEquals(CgmRectangle obj1, CgmRectangle obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | CgmRectangle |  |
| obj2 | CgmRectangle |  |

**Returns:** boolean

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

* namespace [com.aspose.cad.fileformats.cgm.classes](../../com.aspose.cad.fileformats.cgm.classes/)
* assembly [Aspose.CAD](../../)

