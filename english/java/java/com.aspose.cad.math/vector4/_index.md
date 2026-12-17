---
title: "Vector4 Class"
linktitle: "Vector4"
articleTitle: "Vector4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.math.Vector4 class."
type: docs
weight: 80
url: "/java/com.aspose.cad.math/vector4/"
keywords: "Vector4, com.aspose.cad.math, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Vector4 class



```java
public class Vector4
```

## Constructors

| Name | Description |
| --- | --- |
| [Vector4](#constructor)() | Default constructor, sets x, y and z to 0 |
| [Vector4](#constructor_1)(float, float, float, float) | Constructor with arguments |
| [Vector4](#constructor_2)(Vector3, float) | Initializes a new instance of the Vector4 class. |
| [Vector4](#constructor_3)(Vector4) | Constructor from another Vector4 |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Vector4) |  |
| [clone](#clone)() |  |
| static [cross](#cross)(Vector4, Vector4) | The cross product of two vectors FIXME |
| [distanceTo](#distanceto)(Vector4) | Gets the distance to another Vector (as a point) |
| [divide](#divide)(float) | Returns the vector divided by the scalar |
| static [dot](#dot)(Vector4, Vector4) | The dot product of two vectors |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getHashCode](#gethashcode)() |  |
| static [getOne](#getone)() |  |
| static [getZero](#getzero)() |  |
| [hashCode](#hashcode)() |  |
| [increment](#increment)(Vector4) | Increments this vector |
| static [lerp](#lerp)(Vector4, Vector4, float) |  |
| [magnitude](#magnitude)() | Gets the magnitude of a vector |
| [magnitudeSqr](#magnitudesqr)() | Gets the squared magnitude of the vector |
| static [max](#max)(Vector4, Vector4) |  |
| static [min](#min)(Vector4, Vector4) |  |
| [minus](#minus)(Vector4) | Subtracts one vector from another |
| [multiply](#multiply)(float) |  |
| [negate](#negate)() | Gets the negated vector |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [plus](#plus)(Vector4) | Adds two vectors |
| [scale](#scale)(float) | Returns the scaled vector |
| [toString](#tostring)() |  |
| [unitVector](#unitvector)() | Gets the unit (normalised) vector from this vector |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| W | Public members |
| X | Public members |
| Y | Public members |
| Z | Public members |

### Vector4() {#constructor}

Default constructor, sets x, y and z to 0

### Vector4(float, float, float, float) {#constructor_1}

Constructor with arguments

| Parameter | Type | Description |
| --- | --- | --- |
| x | float | The x-coordinate |
| y | float | The y-coordinate |
| z | float | The z-coordinate |
| w | float |  |

### Vector4(Vector3, float) {#constructor_2}

Initializes a new instance of the Vector4 class.

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vector3 |  |
| w | float |  |

### Vector4(Vector4) {#constructor_3}

Constructor from another Vector4

| Parameter | Type | Description |
| --- | --- | --- |
| vector | Vector4 | Another 3D Vector |

### Clone() {#clone}

```java
public Vector4 Clone()
```

**Returns:** [Vector4](../../../com.aspose.cad.math/vector4/)

### CloneTo(Vector4) {#cloneto}

```java
public void CloneTo(Vector4 target)
```

| Parameter | Type | Description |
| --- | --- | --- |
| target | Vector4 |  |

### clone() {#clone}

```java
public Vector4 clone()
```

**Returns:** [Vector4](../../../com.aspose.cad.math/vector4/)

### cross(Vector4, Vector4) {#cross}

The cross product of two vectors FIXME

```java
public static Vector4 cross(Vector4 v1, Vector4 v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector4 | The first vector |
| v2 | Vector4 | The second vector |

**Returns:** the cross product of the two vectors

### distanceTo(Vector4) {#distanceto}

Gets the distance to another Vector (as a point)

```java
public float distanceTo(Vector4 vectorTo)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vectorTo | Vector4 | the vector to measure to |

**Returns:** the distance to the vector

### divide(float) {#divide}

Returns the vector divided by the scalar

```java
public Vector4 divide(float scalar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scalar | float | the scalar to divide by |

**Returns:** a new Vector4 which is this/scalar

### dot(Vector4, Vector4) {#dot}

The dot product of two vectors

```java
public static float dot(Vector4 v1, Vector4 v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector4 | The first vector |
| v2 | Vector4 | The second vector |

**Returns:** the dot product of the two vectors

### equals(Object) {#equals}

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

### getHashCode() {#gethashcode}

```java
public int getHashCode()
```

**Returns:** int

### getOne() {#getone}

```java
public static Vector4 getOne()
```

**Returns:** [Vector4](../../../com.aspose.cad.math/vector4/)

### getZero() {#getzero}

```java
public static Vector4 getZero()
```

**Returns:** [Vector4](../../../com.aspose.cad.math/vector4/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### increment(Vector4) {#increment}

Increments this vector

```java
public Vector4 increment(Vector4 vector)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vector | Vector4 | the vector to increment by |

**Returns:** this

### lerp(Vector4, Vector4, float) {#lerp}

```java
public static Vector4 lerp(Vector4 left, Vector4 right, float amount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Vector4 |  |
| right | Vector4 |  |
| amount | float |  |

**Returns:** [Vector4](../../../com.aspose.cad.math/vector4/)

### magnitude() {#magnitude}

Gets the magnitude of a vector

```java
public float magnitude()
```

**Returns:** the magnitude of the vector

### magnitudeSqr() {#magnitudesqr}

Gets the squared magnitude of the vector

```java
public float magnitudeSqr()
```

**Returns:** the magnitude squared

### max(Vector4, Vector4) {#max}

```java
public static Vector4 max(Vector4 left, Vector4 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Vector4 |  |
| right | Vector4 |  |

**Returns:** [Vector4](../../../com.aspose.cad.math/vector4/)

### min(Vector4, Vector4) {#min}

```java
public static Vector4 min(Vector4 left, Vector4 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Vector4 |  |
| right | Vector4 |  |

**Returns:** [Vector4](../../../com.aspose.cad.math/vector4/)

### minus(Vector4) {#minus}

Subtracts one vector from another

```java
public Vector4 minus(Vector4 v1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector4 | vector to subtract from this |

**Returns:** a new Vector which is this - v1

### multiply(float) {#multiply}

```java
public Vector4 multiply(float scalar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scalar | float |  |

**Returns:** [Vector4](../../../com.aspose.cad.math/vector4/)

### negate() {#negate}

Gets the negated vector

```java
public Vector4 negate()
```

**Returns:** the negated vector

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### plus(Vector4) {#plus}

Adds two vectors

```java
public Vector4 plus(Vector4 v1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector4 | the other vector |

**Returns:** a new Vector which is the sum of this and v1

### scale(float) {#scale}

Returns the scaled vector

```java
public Vector4 scale(float scalar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scalar | float | the scalar to scale by |

**Returns:** a new, scaled Vector4

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### unitVector() {#unitvector}

Gets the unit (normalised) vector from this vector

```java
public Vector4 unitVector()
```

**Returns:** a new, normalised unit Vector4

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

* namespace [com.aspose.cad.math](../../com.aspose.cad.math/)
* assembly [Aspose.CAD](../../)

