---
title: "Matrix4x4 Class"
linktitle: "Matrix4x4"
articleTitle: "Matrix4x4"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.math.Matrix4x4 class."
type: docs
weight: 30
url: "/java/com.aspose.cad.math/matrix4x4/"
keywords: "Matrix4x4, com.aspose.cad.math, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Matrix4x4 class



```java
public class Matrix4x4 extends com.aspose.ms.lang.Struct<Matrix4x4> implements Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [Matrix4x4](#constructor)() | Initializes a new instance of the Matrix4x4 class. |
| [Matrix4x4](#constructor_1)(float, float, float, float, float, float, float, float, float, float, float, float, float, float, float, float) | Initializes a new instance of the `Matrix4x4` struct. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Matrix4x4) |  |
| [clone](#clone)() |  |
| static [createFromQuaternion](#createfromquaternion)(Quaternion) |  |
| static [createScale](#createscale)(Vector3) |  |
| static [createWorld](#createworld)(Vector3, Vector3, Vector3) |  |
| static [decompose](#decompose)(Matrix4x4, Vector3[], Quaternion[], Vector3[]) |  |
| [determinant](#determinant)() | Calculates determinant. |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getDeterminant](#getdeterminant)() |  |
| static [getIdentity](#getidentity)() |  |
| [getTranslation](#gettranslation)() |  |
| [hashCode](#hashcode)() |  |
| static [identity](#identity)() | Returns identity matrix. |
| [inverse](#inverse)() | Creates inverse matrix. |
| static [invert](#invert)(Matrix4x4, Matrix4x4[]) |  |
| static [isEquals](#isequals)(Matrix4x4, Matrix4x4) |  |
| static [multiply](#multiply)(Matrix4x4, Matrix4x4) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Addition](#op_addition)(Matrix4x4, Matrix4x4) | Adds two matrices. |
| static [op_Multiply](#op_multiply)(Matrix4x4, Matrix4x4) | Multiplies a matrix by another matrix. |
| static [op_Multiply](#op_multiply_1)(float, Matrix4x4) | Adds two matrices. |
| static [orthographicRH](#orthographicrh)(float, float, float, float) | Creates an orthographic perspective matrix from the given view volume dimensions. |
| static [perspectiveRH](#perspectiverh)(float, float, float, float) | Creates a perspective projection matrix based on a field of view, aspect ratio, and near and far view plane distances. |
| static [rotationX](#rotationx)(float) | Creates rotation around X-axis. |
| static [rotationY](#rotationy)(float) | Creates rotation around Y-axis. |
| static [rotationZ](#rotationz)(float) | Creates rotation around Z-axis. |
| static [scaling](#scaling)(float) | Creates a scaling matrix. |
| [setTranslation](#settranslation)(Vector3) |  |
| [toString](#tostring)() |  |
| [transpose](#transpose)() | Transposes matrix. |
| [transposed](#transposed)() | Creates transposed matrix. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| M11 | A1. |
| M12 | A2. |
| M13 | A3. |
| M14 | A4. |
| M21 | B1. |
| M22 | B2. |
| M23 | B3. |
| M24 | B4. |
| M31 | C1. |
| M32 | C2. |
| M33 | C3. |
| M34 | C4. |
| M41 | D1. |
| M42 | D2. |
| M43 | D3. |
| M44 | D4. |

### Matrix4x4() {#constructor}

Initializes a new instance of the Matrix4x4 class.

### Matrix4x4(float, float, float, float, float, float, float, float, float, float, float, float, float, float, float, float) {#constructor_1}

Initializes a new instance of the [`Matrix4x4`](../matrix4x4/) struct.

| Parameter | Type | Description |
| --- | --- | --- |
| m11 | float | A1. |
| m12 | float | A2. |
| m13 | float | A3. |
| m14 | float | A4. |
| m21 | float | B1. |
| m22 | float | B2. |
| m23 | float | B3. |
| m24 | float | B4. |
| m31 | float | C1. |
| m32 | float | C2. |
| m33 | float | C3. |
| m34 | float | C4. |
| m41 | float | D1. |
| m42 | float | D2. |
| m43 | float | D3. |
| m44 | float | D4. |

### Clone() {#clone}

```java
public Matrix4x4 Clone()
```

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### CloneTo(Matrix4x4) {#cloneto}

```java
public void CloneTo(Matrix4x4 that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Matrix4x4 |  |

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### createFromQuaternion(Quaternion) {#createfromquaternion}

```java
public static Matrix4x4 createFromQuaternion(Quaternion value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Quaternion |  |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### createScale(Vector3) {#createscale}

```java
public static Matrix4x4 createScale(Vector3 scale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scale | Vector3 |  |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### createWorld(Vector3, Vector3, Vector3) {#createworld}

```java
public static Matrix4x4 createWorld(Vector3 position, Vector3 forward, Vector3 up)
```

| Parameter | Type | Description |
| --- | --- | --- |
| position | Vector3 |  |
| forward | Vector3 |  |
| up | Vector3 |  |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### decompose(Matrix4x4, Vector3[], Quaternion[], Vector3[]) {#decompose}

```java
public static boolean decompose(Matrix4x4 matrix, Vector3[] scale, Quaternion[] rotation, Vector3[] translation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| matrix | Matrix4x4 |  |
| scale | Vector3[] |  |
| rotation | Quaternion[] |  |
| translation | Vector3[] |  |

**Returns:** boolean

### determinant() {#determinant}

Calculates determinant.

```java
public final float determinant()
```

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

### getDeterminant() {#getdeterminant}

```java
public float getDeterminant()
```

**Returns:** float

### getIdentity() {#getidentity}

```java
public static Matrix4x4 getIdentity()
```

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### getTranslation() {#gettranslation}

```java
public Vector3 getTranslation()
```

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### identity() {#identity}

Returns identity matrix.

```java
public static Matrix4x4 identity()
```

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### inverse() {#inverse}

Creates inverse matrix.

```java
public final Matrix4x4 inverse()
```

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### invert(Matrix4x4, Matrix4x4[]) {#invert}

```java
public static boolean invert(Matrix4x4 matrix, Matrix4x4[] result)
```

| Parameter | Type | Description |
| --- | --- | --- |
| matrix | Matrix4x4 |  |
| result | Matrix4x4[] |  |

**Returns:** boolean

### isEquals(Matrix4x4, Matrix4x4) {#isequals}

```java
public static boolean isEquals(Matrix4x4 obj1, Matrix4x4 obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | Matrix4x4 |  |
| obj2 | Matrix4x4 |  |

**Returns:** boolean

### multiply(Matrix4x4, Matrix4x4) {#multiply}

```java
public static Matrix4x4 multiply(Matrix4x4 left, Matrix4x4 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Matrix4x4 |  |
| right | Matrix4x4 |  |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Addition(Matrix4x4, Matrix4x4) {#op_addition}

Adds two matrices.

```java
public static Matrix4x4 op_Addition(Matrix4x4 left, Matrix4x4 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Matrix4x4 | First source matrix. |
| right | Matrix4x4 | Second source matrix. |

**Returns:** Result of the addition.

### op_Multiply(Matrix4x4, Matrix4x4) {#op_multiply}

Multiplies a matrix by another matrix.

```java
public static Matrix4x4 op_Multiply(Matrix4x4 left, Matrix4x4 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Matrix4x4 | First source matrix. |
| right | Matrix4x4 | Second source matrix. |

**Returns:** Result of the multiplication.

### op_Multiply(float, Matrix4x4) {#op_multiply_1}

Adds two matrices.

```java
public static Matrix4x4 op_Multiply(float scalar, Matrix4x4 m)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scalar | float | Scalar. |
| m | Matrix4x4 | Matrix. |

**Returns:** Result of the multiplication.

### orthographicRH(float, float, float, float) {#orthographicrh}

Creates an orthographic perspective matrix from the given view volume dimensions.

```java
public static Matrix4x4 orthographicRH(float width, float height, float znearPlane, float zfarPlane)
```

| Parameter | Type | Description |
| --- | --- | --- |
| width | float | Width of the view volume. |
| height | float | Height of the view volume. |
| znearPlane | float | Minimum Z-value of the view volume. |
| zfarPlane | float | Maximum Z-value of the view volume. |

**Returns:** Orthographic projection matrix.

### perspectiveRH(float, float, float, float) {#perspectiverh}

Creates a perspective projection matrix based on a field of view, aspect ratio, and near and far view plane distances.

```java
public static Matrix4x4 perspectiveRH(float fieldOfViewY, float aspectRatio, float znearPlane, float zfarPlane)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fieldOfViewY | float | Field of view in the y direction, in radians. |
| aspectRatio | float | Aspect ratio, defined as view space width divided by height. |
| znearPlane | float | Distance to the near view plane. |
| zfarPlane | float | Distance to the far view plane. |

**Returns:** Perspective projection matrix.

### rotationX(float) {#rotationx}

Creates rotation around X-axis.

```java
public static Matrix4x4 rotationX(float radians)
```

| Parameter | Type | Description |
| --- | --- | --- |
| radians | float | The amount, in radians, by which to rotate around the X-axis. |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### rotationY(float) {#rotationy}

Creates rotation around Y-axis.

```java
public static Matrix4x4 rotationY(float radians)
```

| Parameter | Type | Description |
| --- | --- | --- |
| radians | float | Amount, in radians, by which to rotate around the Y-axis. |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### rotationZ(float) {#rotationz}

Creates rotation around Z-axis.

```java
public static Matrix4x4 rotationZ(float radians)
```

| Parameter | Type | Description |
| --- | --- | --- |
| radians | float | Amount, in radians, by which to rotate around the Z-axis. |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### scaling(float) {#scaling}

Creates a scaling matrix.

```java
public static Matrix4x4 scaling(float scale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scale | float | Value to scale. |

**Returns:** Scaling matrix.

### setTranslation(Vector3) {#settranslation}

```java
public void setTranslation(Vector3 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vector3 |  |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### transpose() {#transpose}

Transposes matrix.

```java
public final void transpose()
```

### transposed() {#transposed}

Creates transposed matrix.

```java
public final Matrix4x4 transposed()
```

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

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

