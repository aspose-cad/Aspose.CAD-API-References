---
title: "Vector3F Class"
linktitle: "Vector3F"
articleTitle: "Vector3F"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.Vector3F class. Vector with 3 float parameters"
type: docs
weight: 1020
url: "/java/com.aspose.cad/vector3f/"
keywords: "Vector3F, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Vector3F class

Vector with 3 float parameters

```java
public class Vector3F extends com.aspose.ms.lang.Struct<Vector3F> implements com.aspose.ms.System.IEquatable<Vector3F>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [Vector3F](#constructor)() | Initializes a new instance of the Vector3F class. |
| [Vector3F](#constructor_1)(float, float, float) | Initializes a new instance of the `Vector3F` struct. |
| [Vector3F](#constructor_2)(Vector3F) | Initializes a new instance of the `Vector3F` struct. |
| [Vector3F](#constructor_3)(float) | Initializes a new instance of the `Vector3F` struct. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Vector3F) |  |
| static [XAxis](#xaxis)() | Creates x-axis. |
| static [YAxis](#yaxis)() | Creates y-axis. |
| static [ZAxis](#zaxis)() | Creates z-axis. |
| [clone](#clone)() |  |
| static [crossProduct](#crossproduct)(Vector3F, Vector3F) | Returns the cross product of two vectors. |
| static [dotProduct](#dotproduct)(Vector3F, Vector3F) | Returns the dot product of two vectors. |
| [equals](#equals)(Vector3F) | Returns a boolean indicating whether the given Vector3F is equal to this Vector3F instance. |
| [equals](#equals_1)(Object) |  |
| [getB](#getb)() | Blue component |
| [getClass](#getclass)() |  |
| [getG](#getg)() | Green component |
| [getLength](#getlength)() | Length |
| [getR](#getr)() | Red component |
| [getSquareLength](#getsquarelength)() | Square length |
| [get_Item](#get_item)(int) | Returns a coordinate at the specified index. |
| [hashCode](#hashcode)() | Returns the hash code for this instance. |
| static [isEquals](#isequals)(Vector3F, Vector3F) |  |
| static [newellFaceNormal](#newellfacenormal)(List&lt;Vector3F&gt;, List&lt;Integer&gt;) | Calculates normal of face by newell's method. |
| [normalized](#normalized)() | Creates normilized vector. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Addition](#op_addition)(Vector3F, Vector3F) | Adds two vectors together. |
| static [op_Equality](#op_equality)(Vector3F, Vector3F) | Returns a boolean indicating whether the two given vectors are equal. |
| static [op_Inequality](#op_inequality)(Vector3F, Vector3F) | Returns a boolean indicating whether the two given vectors are not equal. |
| static [op_Multiply](#op_multiply)(float, Vector3F) | Multiplies vector by scalar value. |
| static [op_Multiply](#op_multiply_1)(Vector3F, float) | Multiplies vector by scalar value. |
| static [op_Multiply](#op_multiply_2)(Vector3F, Vector3F) | Subtracts the second vector from the first. |
| static [op_Subtraction](#op_subtraction)(Vector3F, Vector3F) | Subtracts the second vector from the first. |
| static [op_UnaryNegation](#op_unarynegation)(Vector3F) | Negates a given vector. |
| static [reflect](#reflect)(Vector3F, Vector3F) | Calculates a reflected vector. |
| [safeNormalized](#safenormalized)() | Creates normilized vector safely(returns self if length is zero). |
| [setB](#setb)(float) | Blue component |
| [setG](#setg)(float) | Green component |
| [setR](#setr)(float) | Red component |
| [to2F](#to2f)() | Creates Vector2F. |
| [toString](#tostring)() |  |
| [toVector4F](#tovector4f)(float) | Creates Vector4F. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| static [zero](#zero)() | Creates vector with (0, 0, 0). |

## Fields

| Name | Description |
| --- | --- |
| X | X coordinate |
| Y | Y coordinate |
| Z | Z coordinate |

### Vector3F() {#constructor}

Initializes a new instance of the Vector3F class.

### Vector3F(float, float, float) {#constructor_1}

Initializes a new instance of the `Vector3F` struct.

| Parameter | Type | Description |
| --- | --- | --- |
| x | float | X coordinate. |
| y | float | Y coordinate. |
| z | float | Z coordinate. |

### Vector3F(Vector3F) {#constructor_2}

Initializes a new instance of the `Vector3F` struct.

| Parameter | Type | Description |
| --- | --- | --- |
| other | Vector3F | The other vector. |

### Vector3F(float) {#constructor_3}

Initializes a new instance of the `Vector3F` struct.

| Parameter | Type | Description |
| --- | --- | --- |
| val | float | X,Y,Z coordinate. |

### Clone() {#clone}

```java
public Vector3F Clone()
```

**Returns:** [Vector3F](../../../com.aspose.cad/vector3f/)

### CloneTo(Vector3F) {#cloneto}

```java
public void CloneTo(Vector3F that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Vector3F |  |

### XAxis() {#xaxis}

Creates x-axis.

```java
public static Vector3F XAxis()
```

**Returns:** X vector.

### YAxis() {#yaxis}

Creates y-axis.

```java
public static Vector3F YAxis()
```

**Returns:** Y vector.

### ZAxis() {#zaxis}

Creates z-axis.

```java
public static Vector3F ZAxis()
```

**Returns:** Z vector.

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### crossProduct(Vector3F, Vector3F) {#crossproduct}

Returns the cross product of two vectors.

```java
public static Vector3F crossProduct(Vector3F v1, Vector3F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector3F | First vector. |
| v2 | Vector3F | Second vector. |

**Returns:** The cross product.

### dotProduct(Vector3F, Vector3F) {#dotproduct}

Returns the dot product of two vectors.

```java
public static float dotProduct(Vector3F v1, Vector3F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector3F | First vector. |
| v2 | Vector3F | Second vector. |

**Returns:** The dot product.

### equals(Vector3F) {#equals}

Returns a boolean indicating whether the given Vector3F is equal to this Vector3F instance.

```java
public final boolean equals(Vector3F other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | Vector3F | Vector3F to compare against. |

**Returns:** `true` if the Object is equal to this Vector3F; `false` otherwise.

### equals(Object) {#equals_1}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### getB() {#getb}

Blue component

```java
public final float getB()
```

**Returns:** blue component.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getG() {#getg}

Green component

```java
public final float getG()
```

**Returns:** green component.

### getLength() {#getlength}

Length

```java
public final float getLength()
```

**Returns:** length.

### getR() {#getr}

Red component

```java
public final float getR()
```

**Returns:** red component.

### getSquareLength() {#getsquarelength}

Square length

```java
public final float getSquareLength()
```

**Returns:** square length.

### get_Item(int) {#get_item}

Returns a coordinate at the specified index.

```java
public final float get_Item(int i)
```

| Parameter | Type | Description |
| --- | --- | --- |
| i | int | The index. |

**Returns:** coordinate.

### hashCode() {#hashcode}

Returns the hash code for this instance.

```java
public int hashCode()
```

**Returns:** Hash code.

### isEquals(Vector3F, Vector3F) {#isequals}

```java
public static boolean isEquals(Vector3F obj1, Vector3F obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | Vector3F |  |
| obj2 | Vector3F |  |

**Returns:** boolean

### newellFaceNormal(List&lt;Vector3F&gt;, List&lt;Integer&gt;) {#newellfacenormal}

Calculates normal of face by newell's method.

```java
public static Vector3F newellFaceNormal(List<Vector3F> vertices, List<Integer> face)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vertices | List<Vector3F> | Vertices. |
| face | List<Integer> | Face. |

**Returns:** Normal.

### normalized() {#normalized}

Creates normilized vector.

```java
public final Vector3F normalized()
```

**Returns:** Vector3F.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Addition(Vector3F, Vector3F) {#op_addition}

Adds two vectors together.

```java
public static Vector3F op_Addition(Vector3F v1, Vector3F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector3F | First source vector. |
| v2 | Vector3F | Second source vector. |

**Returns:** Summed vector.

### op_Equality(Vector3F, Vector3F) {#op_equality}

Returns a boolean indicating whether the two given vectors are equal.

```java
public static boolean op_Equality(Vector3F v1, Vector3F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector3F | First vector to compare. |
| v2 | Vector3F | Second vector to compare. |

**Returns:** `true` if the vectors are equal; `false` otherwise.

### op_Inequality(Vector3F, Vector3F) {#op_inequality}

Returns a boolean indicating whether the two given vectors are not equal.

```java
public static boolean op_Inequality(Vector3F v1, Vector3F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector3F | First vector to compare. |
| v2 | Vector3F | Second vector to compare. |

**Returns:** `true` if the vectors are not equal; `false` if they are equal.

### op_Multiply(float, Vector3F) {#op_multiply}

Multiplies vector by scalar value.

```java
public static Vector3F op_Multiply(float s, Vector3F v1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| s | float | Scalar value. |
| v1 | Vector3F | Vector. |

**Returns:** Product vector.

### op_Multiply(Vector3F, float) {#op_multiply_1}

Multiplies vector by scalar value.

```java
public static Vector3F op_Multiply(Vector3F v1, float s)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector3F | Vector. |
| s | float | Scalar value. |

**Returns:** Product vector.

### op_Multiply(Vector3F, Vector3F) {#op_multiply_2}

Subtracts the second vector from the first.

```java
public static Vector3F op_Multiply(Vector3F v1, Vector3F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector3F | First source vector. |
| v2 | Vector3F | Second source vector. |

**Returns:** Difference vector.

### op_Subtraction(Vector3F, Vector3F) {#op_subtraction}

Subtracts the second vector from the first.

```java
public static Vector3F op_Subtraction(Vector3F v1, Vector3F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector3F | First source vector. |
| v2 | Vector3F | Second source vector. |

**Returns:** Difference vector.

### op_UnaryNegation(Vector3F) {#op_unarynegation}

Negates a given vector.

```java
public static Vector3F op_UnaryNegation(Vector3F v1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector3F | Source vector. |

**Returns:** Negated vector.

### reflect(Vector3F, Vector3F) {#reflect}

Calculates a reflected vector.

```java
public static Vector3F reflect(Vector3F vector, Vector3F normal)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vector | Vector3F | Vector. |
| normal | Vector3F | Normal. |

**Returns:** Reflected vector.

### safeNormalized() {#safenormalized}

Creates normilized vector safely(returns self if length is zero).

```java
public final Vector3F safeNormalized()
```

**Returns:** Vector3F.

### setB(float) {#setb}

Blue component

```java
public final void setB(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | blue component. |

### setG(float) {#setg}

Green component

```java
public final void setG(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | green component. |

### setR(float) {#setr}

Red component

```java
public final void setR(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | red component. |

### to2F() {#to2f}

Creates Vector2F.

```java
public final Vector2F to2F()
```

**Returns:** Vector2F.

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toVector4F(float) {#tovector4f}

Creates Vector4F.

```java
public final Vector4F toVector4F(float w)
```

| Parameter | Type | Description |
| --- | --- | --- |
| w | float | W coordinate. |

**Returns:** Vector4F.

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

### zero() {#zero}

Creates vector with (0, 0, 0).

```java
public static Vector3F zero()
```

**Returns:** Zero vector.

### See Also

* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

