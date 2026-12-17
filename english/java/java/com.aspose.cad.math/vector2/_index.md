---
title: "Vector2 Class"
linktitle: "Vector2"
articleTitle: "Vector2"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.math.Vector2 class. 2 Dimensional Vector class"
type: docs
weight: 50
url: "/java/com.aspose.cad.math/vector2/"
keywords: "Vector2, com.aspose.cad.math, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Vector2 class

2 Dimensional Vector class

```java
public class Vector2
```

## Constructors

| Name | Description |
| --- | --- |
| [Vector2](#constructor)() | Default constructor, sets x and y to 0 |
| [Vector2](#constructor_1)(float, float) | Constructor with arguments |
| [Vector2](#constructor_2)(Vector2) | Constructor from another Vector2 |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Vector2) |  |
| [clone](#clone)() |  |
| [distanceTo](#distanceto)(Vector2) | Gets the distance to another Vector (as a point) |
| [divide](#divide)(float) | Returns the vector divided by the scalar |
| static [dot](#dot)(Vector2, Vector2) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getHashCode](#gethashcode)() |  |
| static [getOne](#getone)() |  |
| static [getUnitX](#getunitx)() |  |
| static [getUnitY](#getunity)() |  |
| static [getZero](#getzero)() |  |
| [hashCode](#hashcode)() |  |
| [magnitude](#magnitude)() | Gets the magnitude of a vector |
| [magnitudeSqr](#magnitudesqr)() | Gets the squared magnitude of the vector |
| static [max](#max)(Vector2, Vector2) |  |
| static [min](#min)(Vector2, Vector2) | The dot product of two vectors |
| [minus](#minus)(Vector2) | Subtracts one vector from another |
| [multiply](#multiply)(float) |  |
| [negate](#negate)() | Gets the negated vector |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [plus](#plus)(Vector2) | Adds two vectors |
| [scale](#scale)(float) | Returns the scaled vector |
| [toString](#tostring)() |  |
| static [transform](#transform)(Vector2, Matrix3x2) |  |
| [unitVector](#unitvector)() | Gets the unit (normalised) vector from this vector |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| x | Public members |
| y | Public members |

### Vector2() {#constructor}

Default constructor, sets x and y to 0

### Vector2(float, float) {#constructor_1}

Constructor with arguments

| Parameter | Type | Description |
| --- | --- | --- |
| x | float | the x-coordinate |
| y | float | the y-coordinate |

### Vector2(Vector2) {#constructor_2}

Constructor from another Vector2

| Parameter | Type | Description |
| --- | --- | --- |
| vector | Vector2 | Another 2D Vector |

### Clone() {#clone}

```java
public Vector2 Clone()
```

**Returns:** [Vector2](../../../com.aspose.cad.math/vector2/)

### CloneTo(Vector2) {#cloneto}

```java
public void CloneTo(Vector2 target)
```

| Parameter | Type | Description |
| --- | --- | --- |
| target | Vector2 |  |

### clone() {#clone}

```java
public Vector2 clone()
```

**Returns:** [Vector2](../../../com.aspose.cad.math/vector2/)

### distanceTo(Vector2) {#distanceto}

Gets the distance to another Vector (as a point)

```java
public float distanceTo(Vector2 vectorTo)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vectorTo | Vector2 | the vector to measure to |

**Returns:** the distance to the vector

### divide(float) {#divide}

Returns the vector divided by the scalar

```java
public Vector2 divide(float scalar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scalar | float | the scalar to divide by |

**Returns:** a new Vector2 which is this/scalar

### dot(Vector2, Vector2) {#dot}

```java
public static float dot(Vector2 v1, Vector2 v2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector2 |  |
| v2 | Vector2 |  |

**Returns:** float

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
public static Vector2 getOne()
```

**Returns:** [Vector2](../../../com.aspose.cad.math/vector2/)

### getUnitX() {#getunitx}

```java
public static Vector2 getUnitX()
```

**Returns:** [Vector2](../../../com.aspose.cad.math/vector2/)

### getUnitY() {#getunity}

```java
public static Vector2 getUnitY()
```

**Returns:** [Vector2](../../../com.aspose.cad.math/vector2/)

### getZero() {#getzero}

```java
public static Vector2 getZero()
```

**Returns:** [Vector2](../../../com.aspose.cad.math/vector2/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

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

### max(Vector2, Vector2) {#max}

```java
public static Vector2 max(Vector2 left, Vector2 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Vector2 |  |
| right | Vector2 |  |

**Returns:** [Vector2](../../../com.aspose.cad.math/vector2/)

### min(Vector2, Vector2) {#min}

The dot product of two vectors

```java
public static Vector2 min(Vector2 left, Vector2 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Vector2 |  |
| right | Vector2 |  |

**Returns:** the dot product of the two vectors

### minus(Vector2) {#minus}

Subtracts one vector from another

```java
public Vector2 minus(Vector2 v1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector2 | vector to subtract from this |

**Returns:** a new Vector which is this - v1

### multiply(float) {#multiply}

```java
public Vector2 multiply(float scalar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scalar | float |  |

**Returns:** [Vector2](../../../com.aspose.cad.math/vector2/)

### negate() {#negate}

Gets the negated vector

```java
public Vector2 negate()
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

### plus(Vector2) {#plus}

Adds two vectors

```java
public Vector2 plus(Vector2 v1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| v1 | Vector2 | the other vector |

**Returns:** a new Vector which is the sum of this and v1

### scale(float) {#scale}

Returns the scaled vector

```java
public Vector2 scale(float scalar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scalar | float | the scalar to scale by |

**Returns:** a new, scaled Vector2

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### transform(Vector2, Matrix3x2) {#transform}

```java
public static Vector2 transform(Vector2 value, Matrix3x2 matrix)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vector2 |  |
| matrix | Matrix3x2 |  |

**Returns:** [Vector2](../../../com.aspose.cad.math/vector2/)

### unitVector() {#unitvector}

Gets the unit (normalised) vector from this vector

```java
public Vector2 unitVector()
```

**Returns:** a new, normalised unit Vector2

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

