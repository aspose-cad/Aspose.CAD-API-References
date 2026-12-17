---
title: "Vector2F Class"
linktitle: "Vector2F"
articleTitle: "Vector2F"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.Vector2F class. Vector with 2 float parameters"
type: docs
weight: 1010
url: "/java/com.aspose.cad/vector2f/"
keywords: "Vector2F, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Vector2F class

Vector with 2 float parameters

```java
public class Vector2F extends com.aspose.ms.lang.Struct<Vector2F> implements com.aspose.ms.System.IEquatable<Vector2F>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [Vector2F](#constructor)() | Initializes a new instance of the Vector2F class. |
| [Vector2F](#constructor_1)(float, float) | Initializes a new instance of the `Vector2F` struct. |
| [Vector2F](#constructor_2)(Vector2F) | Initializes a new instance of the `Vector2F` struct. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Vector2F) |  |
| [clone](#clone)() |  |
| static [dotProduct](#dotproduct)(Vector2F, Vector2F) | Returns the dot product of two vectors. |
| [equals](#equals)(Vector2F) | Returns a boolean indicating whether the given Vector2F is equal to this Vector2F instance. |
| [equals](#equals_1)(Object) |  |
| [getClass](#getclass)() |  |
| [getLength](#getlength)() | Length |
| [getSquareLength](#getsquarelength)() | Square length |
| [hashCode](#hashcode)() | Returns the hash code for this instance. |
| static [isEquals](#isequals)(Vector2F, Vector2F) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Addition](#op_addition)(Vector2F, Vector2F) | Adds two vectors together. |
| static [op_Equality](#op_equality)(Vector2F, Vector2F) | Returns a boolean indicating whether the two given vectors are equal. |
| static [op_Inequality](#op_inequality)(Vector2F, Vector2F) | Returns a boolean indicating whether the two given vectors are not equal. |
| static [op_Multiply](#op_multiply)(Vector2F, float) | Multiplies vector by scalar value. |
| static [op_Subtraction](#op_subtraction)(Vector2F, Vector2F) | Subtracts the second vector from the first. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| X | X coordinate |
| Y | Y coordinate |

### Vector2F() {#constructor}

Initializes a new instance of the Vector2F class.

### Vector2F(float, float) {#constructor_1}

Initializes a new instance of the `Vector2F` struct.

| Parameter | Type | Description |
| --- | --- | --- |
| x | float | X coordinate. |
| y | float | Y coordinate. |

### Vector2F(Vector2F) {#constructor_2}

Initializes a new instance of the `Vector2F` struct.

| Parameter | Type | Description |
| --- | --- | --- |
| other | Vector2F | The other vector. |

### Clone() {#clone}

```java
public Vector2F Clone()
```

**Returns:** [Vector2F](../../../com.aspose.cad/vector2f/)

### CloneTo(Vector2F) {#cloneto}

```java
public void CloneTo(Vector2F that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Vector2F |  |

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### dotProduct(Vector2F, Vector2F) {#dotproduct}

Returns the dot product of two vectors.

```java
public static float dotProduct(Vector2F v1, Vector2F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector2F | First vector. |
| v2 | Vector2F | Second vector. |

**Returns:** The dot product.

### equals(Vector2F) {#equals}

Returns a boolean indicating whether the given Vector2F is equal to this Vector2F instance.

```java
public final boolean equals(Vector2F other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | Vector2F | Vector2F to compare against. |

**Returns:** `true` if the Object is equal to this Vector2F; `false` otherwise.

### equals(Object) {#equals_1}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getLength() {#getlength}

Length

```java
public final float getLength()
```

**Returns:** length.

### getSquareLength() {#getsquarelength}

Square length

```java
public final float getSquareLength()
```

**Returns:** square length.

### hashCode() {#hashcode}

Returns the hash code for this instance.

```java
public int hashCode()
```

**Returns:** Hash code.

### isEquals(Vector2F, Vector2F) {#isequals}

```java
public static boolean isEquals(Vector2F obj1, Vector2F obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | Vector2F |  |
| obj2 | Vector2F |  |

**Returns:** boolean

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Addition(Vector2F, Vector2F) {#op_addition}

Adds two vectors together.

```java
public static Vector2F op_Addition(Vector2F v1, Vector2F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector2F | First source vector. |
| v2 | Vector2F | Second source vector. |

**Returns:** Summed vector.

### op_Equality(Vector2F, Vector2F) {#op_equality}

Returns a boolean indicating whether the two given vectors are equal.

```java
public static boolean op_Equality(Vector2F v1, Vector2F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector2F | First vector to compare. |
| v2 | Vector2F | Second vector to compare. |

**Returns:** `true` if the vectors are equal; `false` otherwise.

### op_Inequality(Vector2F, Vector2F) {#op_inequality}

Returns a boolean indicating whether the two given vectors are not equal.

```java
public static boolean op_Inequality(Vector2F v1, Vector2F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector2F | First vector to compare. |
| v2 | Vector2F | Second vector to compare. |

**Returns:** `true` if the vectors are not equal; `false` if they are equal.

### op_Multiply(Vector2F, float) {#op_multiply}

Multiplies vector by scalar value.

```java
public static Vector2F op_Multiply(Vector2F v1, float s)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector2F | Vector. |
| s | float | Scalar value. |

**Returns:** Product vector.

### op_Subtraction(Vector2F, Vector2F) {#op_subtraction}

Subtracts the second vector from the first.

```java
public static Vector2F op_Subtraction(Vector2F v1, Vector2F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector2F | First source vector. |
| v2 | Vector2F | Second source vector. |

**Returns:** Difference vector.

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

* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

