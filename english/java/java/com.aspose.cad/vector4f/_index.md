---
title: "Vector4F Class"
linktitle: "Vector4F"
articleTitle: "Vector4F"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.Vector4F class. Vector with 4 float parameters"
type: docs
weight: 1030
url: "/java/com.aspose.cad/vector4f/"
keywords: "Vector4F, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Vector4F class

Vector with 4 float parameters

```java
public class Vector4F extends com.aspose.ms.lang.Struct<Vector4F> implements com.aspose.ms.System.IEquatable<Vector4F>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [Vector4F](#constructor)() | Initializes a new instance of the Vector4F class. |
| [Vector4F](#constructor_1)(float) | Initializes a new instance of the `Vector4F` struct. |
| [Vector4F](#constructor_2)(float, float, float, float) | Initializes a new instance of the `Vector4F` struct. |
| [Vector4F](#constructor_3)(Vector4F) | Initializes a new instance of the `Vector4F` struct. |
| [Vector4F](#constructor_4)(Color) | Initializes a new instance of the `Vector4F` struct. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Vector4F) |  |
| [clone](#clone)() |  |
| [equals](#equals)(Vector4F) | Returns a boolean indicating whether the given Vector4F is equal to this Vector4F instance. |
| [equals](#equals_1)(Object) |  |
| [getA](#geta)() | Alpha component |
| [getB](#getb)() | Blue component |
| [getClass](#getclass)() |  |
| [getG](#getg)() | Green component |
| [getLength](#getlength)() | Length |
| [getR](#getr)() | Red component |
| [getSquareLength](#getsquarelength)() | Square length |
| [get_Item](#get_item)(int) | Returns a coordinate at the specified index. |
| [hashCode](#hashcode)() | Returns the hash code for this instance. |
| static [isEquals](#isequals)(Vector4F, Vector4F) |  |
| [normalized](#normalized)() | Creates normilized vector. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Addition](#op_addition)(Vector4F, Vector4F) | Adds two vectors together. |
| static [op_Division](#op_division)(Vector4F, float) | Divides vector by scalar value. |
| static [op_Equality](#op_equality)(Vector4F, Vector4F) | Returns a boolean indicating whether the two given vectors are equal. |
| static [op_Inequality](#op_inequality)(Vector4F, Vector4F) | Returns a boolean indicating whether the two given vectors are not equal. |
| static [op_Multiply](#op_multiply)(Vector4F, float) | Multiplies vector by scalar value. |
| static [op_Subtraction](#op_subtraction)(Vector4F, Vector4F) | Subtracts the second vector from the first. |
| [safeNormalized](#safenormalized)() | Creates normilized vector safely(returns self if length is zero). |
| [setA](#seta)(float) | Alpha component |
| [setB](#setb)(float) | Blue component |
| [setG](#setg)(float) | Green component |
| [setR](#setr)(float) | Red component |
| [toString](#tostring)() |  |
| [toVector2F](#tovector2f)() | Creates Vector2F. |
| [toVector3F](#tovector3f)() | Creates Vector3F. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| static [zero](#zero)() | Creates vector with (0, 0, 0). |

## Fields

| Name | Description |
| --- | --- |
| W | W coordinate |
| X | X coordinate |
| Y | Y coordinate |
| Z | Z coordinate |

### Vector4F() {#constructor}

Initializes a new instance of the Vector4F class.

### Vector4F(float) {#constructor_1}

Initializes a new instance of the `Vector4F` struct.

| Parameter | Type | Description |
| --- | --- | --- |
| val | float | X,Y,Z,W coordinate. |

### Vector4F(float, float, float, float) {#constructor_2}

Initializes a new instance of the `Vector4F` struct.

| Parameter | Type | Description |
| --- | --- | --- |
| x | float | X coordinate. |
| y | float | Y coordinate. |
| z | float | Z coordinate. |
| w | float | W coordinate. |

### Vector4F(Vector4F) {#constructor_3}

Initializes a new instance of the `Vector4F` struct.

| Parameter | Type | Description |
| --- | --- | --- |
| other | Vector4F | The other vector. |

### Vector4F(Color) {#constructor_4}

Initializes a new instance of the `Vector4F` struct.

| Parameter | Type | Description |
| --- | --- | --- |
| color | Color | Color. |

### Clone() {#clone}

```java
public Vector4F Clone()
```

**Returns:** [Vector4F](../../../com.aspose.cad/vector4f/)

### CloneTo(Vector4F) {#cloneto}

```java
public void CloneTo(Vector4F that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Vector4F |  |

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### equals(Vector4F) {#equals}

Returns a boolean indicating whether the given Vector4F is equal to this Vector4F instance.

```java
public final boolean equals(Vector4F other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | Vector4F | Vector4F to compare against. |

**Returns:** `true` if the Object is equal to this Vector4F; `false` otherwise.

### equals(Object) {#equals_1}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### getA() {#geta}

Alpha component

```java
public final float getA()
```

**Returns:** alpha component.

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

### isEquals(Vector4F, Vector4F) {#isequals}

```java
public static boolean isEquals(Vector4F obj1, Vector4F obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | Vector4F |  |
| obj2 | Vector4F |  |

**Returns:** boolean

### normalized() {#normalized}

Creates normilized vector.

```java
public final Vector4F normalized()
```

**Returns:** Vector4F.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Addition(Vector4F, Vector4F) {#op_addition}

Adds two vectors together.

```java
public static Vector4F op_Addition(Vector4F v1, Vector4F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector4F | First source vector. |
| v2 | Vector4F | Second source vector. |

**Returns:** Summed vector.

### op_Division(Vector4F, float) {#op_division}

Divides vector by scalar value.

```java
public static Vector4F op_Division(Vector4F v1, float s)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector4F | Vector. |
| s | float | Scalar value. |

**Returns:** Product vector.

### op_Equality(Vector4F, Vector4F) {#op_equality}

Returns a boolean indicating whether the two given vectors are equal.

```java
public static boolean op_Equality(Vector4F v1, Vector4F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector4F | First vector to compare. |
| v2 | Vector4F | Second vector to compare. |

**Returns:** `true` if the vectors are equal; `false` otherwise.

### op_Inequality(Vector4F, Vector4F) {#op_inequality}

Returns a boolean indicating whether the two given vectors are not equal.

```java
public static boolean op_Inequality(Vector4F v1, Vector4F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector4F | First vector to compare. |
| v2 | Vector4F | Second vector to compare. |

**Returns:** `true` if the vectors are not equal; `false` if they are equal.

### op_Multiply(Vector4F, float) {#op_multiply}

Multiplies vector by scalar value.

```java
public static Vector4F op_Multiply(Vector4F v1, float s)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector4F | Vector. |
| s | float | Scalar value. |

**Returns:** Product vector.

### op_Subtraction(Vector4F, Vector4F) {#op_subtraction}

Subtracts the second vector from the first.

```java
public static Vector4F op_Subtraction(Vector4F v1, Vector4F v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector4F | First source vector. |
| v2 | Vector4F | Second source vector. |

**Returns:** Difference vector.

### safeNormalized() {#safenormalized}

Creates normilized vector safely(returns self if length is zero).

```java
public final Vector4F safeNormalized()
```

**Returns:** Vector4F.

### setA(float) {#seta}

Alpha component

```java
public final void setA(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | alpha component. |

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

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toVector2F() {#tovector2f}

Creates Vector2F.

```java
public final Vector2F toVector2F()
```

**Returns:** Vector2F.

### toVector3F() {#tovector3f}

Creates Vector3F.

```java
public final Vector3F toVector3F()
```

**Returns:** Vector3F.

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
public static Vector4F zero()
```

**Returns:** Zero vector.

### See Also

* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

