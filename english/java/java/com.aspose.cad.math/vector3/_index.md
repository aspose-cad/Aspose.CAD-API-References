---
title: "Vector3 Class"
linktitle: "Vector3"
articleTitle: "Vector3"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.math.Vector3 class."
type: docs
weight: 70
url: "/java/com.aspose.cad.math/vector3/"
keywords: "Vector3, com.aspose.cad.math, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Vector3 class



```java
public class Vector3
```

## Constructors

| Name | Description |
| --- | --- |
| [Vector3](#constructor)() | Default constructor, sets x, y and z to 0 |
| [Vector3](#constructor_1)(float) | Constructor with arguments |
| [Vector3](#constructor_2)(float, float, float) | Initializes a new instance of the Vector3 class. |
| [Vector3](#constructor_3)(Vector3) | Constructor from another Vector3 |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Vector3) |  |
| [clone](#clone)() |  |
| static [cross](#cross)(Vector3, Vector3) | The cross product of two vectors |
| static [distance](#distance)(Vector3, Vector3) |  |
| [distanceTo](#distanceto)(Vector3) | Gets the distance to another Vector (as a point) |
| [divide](#divide)(float) | Returns the vector divided by the scalar |
| static [dot](#dot)(Vector3, Vector3) | The dot product of two vectors |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getHashCode](#gethashcode)() |  |
| static [getOne](#getone)() |  |
| static [getUnitX](#getunitx)() |  |
| static [getUnitY](#getunity)() |  |
| static [getUnitZ](#getunitz)() |  |
| static [getZero](#getzero)() |  |
| [hashCode](#hashcode)() |  |
| [increment](#increment)(Vector3) | Increments this vector |
| [length](#length)() |  |
| static [lerp](#lerp)(Vector3, Vector3, float) |  |
| [magnitude](#magnitude)() | Gets the magnitude of a vector |
| [magnitudeSqr](#magnitudesqr)() | Gets the squared magnitude of the vector |
| static [max](#max)(Vector3, Vector3) |  |
| static [min](#min)(Vector3, Vector3) |  |
| [minus](#minus)(Vector3) | Subtracts one vector from another |
| [multiply](#multiply)(float) |  |
| [negate](#negate)() | Gets the negated vector |
| static [normalize](#normalize)(Vector3) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [plus](#plus)(Vector3) | Adds two vectors |
| [scale](#scale)(float) | Returns the scaled vector |
| [toString](#tostring)() |  |
| static [transform](#transform)(Vector3, Matrix4x4) |  |
| static [transform](#transform_1)(Vector3, Quaternion) |  |
| static [transformNormal](#transformnormal)(Vector3, Matrix4x4) |  |
| [unitVector](#unitvector)() | Gets the unit (normalised) vector from this vector |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| X | Public members |
| Y | Public members |
| Z | Public members |

### Vector3() {#constructor}

Default constructor, sets x, y and z to 0

### Vector3(float) {#constructor_1}

Constructor with arguments

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

### Vector3(float, float, float) {#constructor_2}

Initializes a new instance of the Vector3 class.

| Parameter | Type | Description |
| --- | --- | --- |
| x | float |  |
| y | float |  |
| z | float |  |

### Vector3(Vector3) {#constructor_3}

Constructor from another Vector3

| Parameter | Type | Description |
| --- | --- | --- |
| vector | Vector3 | Another 3D Vector |

### Clone() {#clone}

```java
public Vector3 Clone()
```

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### CloneTo(Vector3) {#cloneto}

```java
public void CloneTo(Vector3 target)
```

| Parameter | Type | Description |
| --- | --- | --- |
| target | Vector3 |  |

### clone() {#clone}

```java
public Vector3 clone()
```

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### cross(Vector3, Vector3) {#cross}

The cross product of two vectors

```java
public static Vector3 cross(Vector3 v1, Vector3 v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector3 | The first vector |
| v2 | Vector3 | The second vector |

**Returns:** the cross product of the two vectors

### distance(Vector3, Vector3) {#distance}

```java
public static float distance(Vector3 left, Vector3 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Vector3 |  |
| right | Vector3 |  |

**Returns:** float

### distanceTo(Vector3) {#distanceto}

Gets the distance to another Vector (as a point)

```java
public float distanceTo(Vector3 vectorTo)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vectorTo | Vector3 | the vector to measure to |

**Returns:** the distance to the vector

### divide(float) {#divide}

Returns the vector divided by the scalar

```java
public Vector3 divide(float scalar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scalar | float | the scalar to divide by |

**Returns:** a new Vector3 which is this/scalar

### dot(Vector3, Vector3) {#dot}

The dot product of two vectors

```java
public static float dot(Vector3 v1, Vector3 v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector3 | The first vector |
| v2 | Vector3 | The second vector |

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
public static Vector3 getOne()
```

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### getUnitX() {#getunitx}

```java
public static Vector3 getUnitX()
```

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### getUnitY() {#getunity}

```java
public static Vector3 getUnitY()
```

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### getUnitZ() {#getunitz}

```java
public static Vector3 getUnitZ()
```

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### getZero() {#getzero}

```java
public static Vector3 getZero()
```

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### increment(Vector3) {#increment}

Increments this vector

```java
public Vector3 increment(Vector3 vector)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vector | Vector3 | the vector to increment by |

**Returns:** this

### length() {#length}

```java
public float length()
```

**Returns:** float

### lerp(Vector3, Vector3, float) {#lerp}

```java
public static Vector3 lerp(Vector3 left, Vector3 right, float amount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Vector3 |  |
| right | Vector3 |  |
| amount | float |  |

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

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

### max(Vector3, Vector3) {#max}

```java
public static Vector3 max(Vector3 left, Vector3 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Vector3 |  |
| right | Vector3 |  |

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### min(Vector3, Vector3) {#min}

```java
public static Vector3 min(Vector3 left, Vector3 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Vector3 |  |
| right | Vector3 |  |

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### minus(Vector3) {#minus}

Subtracts one vector from another

```java
public Vector3 minus(Vector3 v1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector3 | vector to subtract from this |

**Returns:** a new Vector which is this - v1

### multiply(float) {#multiply}

```java
public Vector3 multiply(float scalar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scalar | float |  |

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### negate() {#negate}

Gets the negated vector

```java
public Vector3 negate()
```

**Returns:** the negated vector

### normalize(Vector3) {#normalize}

```java
public static Vector3 normalize(Vector3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vector3 |  |

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### plus(Vector3) {#plus}

Adds two vectors

```java
public Vector3 plus(Vector3 v1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector3 | the other vector |

**Returns:** a new Vector which is the sum of this and v1

### scale(float) {#scale}

Returns the scaled vector

```java
public Vector3 scale(float scalar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scalar | float | the scalar to scale by |

**Returns:** a new, scaled Vector3

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### transform(Vector3, Matrix4x4) {#transform}

```java
public static Vector3 transform(Vector3 position, Matrix4x4 matrix)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | Vector3 |  |
| matrix | Matrix4x4 |  |

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### transform(Vector3, Quaternion) {#transform_1}

```java
public static Vector3 transform(Vector3 value, Quaternion rotation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vector3 |  |
| rotation | Quaternion |  |

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### transformNormal(Vector3, Matrix4x4) {#transformnormal}

```java
public static Vector3 transformNormal(Vector3 normal, Matrix4x4 matrix)
```

| Parameter | Type | Description |
| --- | --- | --- |
| normal | Vector3 |  |
| matrix | Matrix4x4 |  |

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### unitVector() {#unitvector}

Gets the unit (normalised) vector from this vector

```java
public Vector3 unitVector()
```

**Returns:** a new, normalised unit Vector3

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

