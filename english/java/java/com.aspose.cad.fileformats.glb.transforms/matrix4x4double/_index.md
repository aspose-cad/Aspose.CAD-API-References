---
title: "Matrix4x4Double Class"
linktitle: "Matrix4x4Double"
articleTitle: "Matrix4x4Double"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.transforms.Matrix4x4Double class."
type: docs
weight: 30
url: "/java/com.aspose.cad.fileformats.glb.transforms/matrix4x4double/"
keywords: "Matrix4x4Double, com.aspose.cad.fileformats.glb.transforms, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Matrix4x4Double class



```java
public class Matrix4x4Double extends com.aspose.ms.lang.Struct<Matrix4x4Double> implements com.aspose.ms.System.IEquatable<Matrix4x4Double>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [Matrix4x4Double](#constructor)() | Initializes a new instance of the Matrix4x4Double class. |
| [Matrix4x4Double](#constructor_1)(double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double) | Constructs a Matrix4x4 from the given components. |
| [Matrix4x4Double](#constructor_2)(Matrix4x4) | Initializes a new instance of the Matrix4x4Double class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Matrix4x4Double) |  |
| [clone](#clone)() |  |
| static [createFromQuaternion](#createfromquaternion)(Quaternion) | Creates a rotation matrix from the given Quaternion rotation value. |
| static [createScale](#createscale)(double, double, double) | Creates a scaling matrix. |
| static [createTranslation](#createtranslation)(double, double, double) | Creates a translation matrix. |
| [equals](#equals)(Matrix4x4Double) | Returns a boolean indicating whether this matrix instance is equal to the other given matrix. |
| [equals](#equals_1)(Object) | Returns a boolean indicating whether the given Object is equal to this matrix instance. |
| [getClass](#getclass)() |  |
| static [getIdentity](#getidentity)() | Returns the multiplicative identity matrix. |
| [hashCode](#hashcode)() | Returns the hash code for this instance. |
| static [invert](#invert)(Matrix4x4Double, Matrix4x4Double[]) | Attempts to calculate the inverse of the given matrix. If successful, result will contain the inverted matrix. |
| static [multiply](#multiply)(Matrix4x4Double, Matrix4x4Double) | Multiplies a matrix by another matrix. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](#op_equality)(Matrix4x4Double, Matrix4x4Double) | Returns a boolean indicating whether the given two matrices are equal. |
| static [op_Inequality](#op_inequality)(Matrix4x4Double, Matrix4x4Double) | Returns a boolean indicating whether the given two matrices are not equal. |
| static [op_Multiply](#op_multiply)(Matrix4x4Double, Matrix4x4Double) | Multiplies a matrix by another matrix. |
| [toString](#tostring)() |  |
| static [to_](#to_)(Matrix4x4Double) | Converts a `Matrix4x4Double` to a `Matrix4x4` |
| static [to_Matrix4x4Double](#to_matrix4x4double)(Matrix4x4) | converts from `Matrix4x4` to `Matrix4x4Double` |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| M11 | Value at row 1, column 1 of the matrix. |
| M12 | Value at row 1, column 2 of the matrix. |
| M13 | Value at row 1, column 3 of the matrix. |
| M14 | Value at row 1, column 4 of the matrix. |
| M21 | Value at row 2, column 1 of the matrix. |
| M22 | Value at row 2, column 2 of the matrix. |
| M23 | Value at row 2, column 3 of the matrix. |
| M24 | Value at row 2, column 4 of the matrix. |
| M31 | Value at row 3, column 1 of the matrix. |
| M32 | Value at row 3, column 2 of the matrix. |
| M33 | Value at row 3, column 3 of the matrix. |
| M34 | Value at row 3, column 4 of the matrix. |
| M41 | Value at row 4, column 1 of the matrix. |
| M42 | Value at row 4, column 2 of the matrix. |
| M43 | Value at row 4, column 3 of the matrix. |
| M44 | Value at row 4, column 4 of the matrix. |

### Matrix4x4Double() {#constructor}

Initializes a new instance of the Matrix4x4Double class.

### Matrix4x4Double(double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double) {#constructor_1}

Constructs a Matrix4x4 from the given components.

| Parameter | Type | Description |
| --- | --- | --- |
| m11 | double |  |
| m12 | double |  |
| m13 | double |  |
| m14 | double |  |
| m21 | double |  |
| m22 | double |  |
| m23 | double |  |
| m24 | double |  |
| m31 | double |  |
| m32 | double |  |
| m33 | double |  |
| m34 | double |  |
| m41 | double |  |
| m42 | double |  |
| m43 | double |  |
| m44 | double |  |

### Matrix4x4Double(Matrix4x4) {#constructor_2}

Initializes a new instance of the Matrix4x4Double class.

| Parameter | Type | Description |
| --- | --- | --- |
| other | Matrix4x4 |  |

### Clone() {#clone}

```java
public Matrix4x4Double Clone()
```

**Returns:** [Matrix4x4Double](../../../com.aspose.cad.fileformats.glb.transforms/matrix4x4double/)

### CloneTo(Matrix4x4Double) {#cloneto}

```java
public void CloneTo(Matrix4x4Double that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Matrix4x4Double |  |

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### createFromQuaternion(Quaternion) {#createfromquaternion}

Creates a rotation matrix from the given Quaternion rotation value.

```java
public static Matrix4x4Double createFromQuaternion(Quaternion quaternion)
```

| Parameter | Type | Description |
| --- | --- | --- |
| quaternion | Quaternion | The source Quaternion. |

**Returns:** The rotation matrix.

### createScale(double, double, double) {#createscale}

Creates a scaling matrix.

```java
public static Matrix4x4Double createScale(double xScale, double yScale, double zScale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| xScale | double | Value to scale by on the X-axis. |
| yScale | double | Value to scale by on the Y-axis. |
| zScale | double | Value to scale by on the Z-axis. |

**Returns:** The scaling matrix.

### createTranslation(double, double, double) {#createtranslation}

Creates a translation matrix.

```java
public static Matrix4x4Double createTranslation(double xPosition, double yPosition, double zPosition)
```

| Parameter | Type | Description |
| --- | --- | --- |
| xPosition | double | The amount to translate on the X-axis. |
| yPosition | double | The amount to translate on the Y-axis. |
| zPosition | double | The amount to translate on the Z-axis. |

**Returns:** The translation matrix.

### equals(Matrix4x4Double) {#equals}

Returns a boolean indicating whether this matrix instance is equal to the other given matrix.

```java
public final boolean equals(Matrix4x4Double other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | Matrix4x4Double | The matrix to compare this instance to. |

**Returns:** `true` if the matrices are equal; `false` otherwise.

### equals(Object) {#equals_1}

Returns a boolean indicating whether the given Object is equal to this matrix instance.

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | The Object to compare against. |

**Returns:** `true` if the Object is equal to this matrix; `false` otherwise.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getIdentity() {#getidentity}

Returns the multiplicative identity matrix.

```java
public static Matrix4x4Double getIdentity()
```

**Returns:** the multiplicative identity matrix.

### hashCode() {#hashcode}

Returns the hash code for this instance.

```java
public int hashCode()
```

**Returns:** The hash code.

### invert(Matrix4x4Double, Matrix4x4Double[]) {#invert}

Attempts to calculate the inverse of the given matrix. If successful, result will contain the inverted matrix.

```java
public static boolean invert(Matrix4x4Double matrix, Matrix4x4Double[] result)
```

| Parameter | Type | Description |
| --- | --- | --- |
| matrix | Matrix4x4Double | The source matrix to invert. |
| result | Matrix4x4Double[] | If successful, contains the inverted matrix. |

**Returns:** `true` if the source matrix could be inverted; `false` otherwise.

### multiply(Matrix4x4Double, Matrix4x4Double) {#multiply}

Multiplies a matrix by another matrix.

```java
public static Matrix4x4Double multiply(Matrix4x4Double value1, Matrix4x4Double value2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value1 | Matrix4x4Double | The first source matrix. |
| value2 | Matrix4x4Double | The second source matrix. |

**Returns:** The result of the multiplication.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Equality(Matrix4x4Double, Matrix4x4Double) {#op_equality}

Returns a boolean indicating whether the given two matrices are equal.

```java
public static boolean op_Equality(Matrix4x4Double value1, Matrix4x4Double value2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value1 | Matrix4x4Double | The first matrix to compare. |
| value2 | Matrix4x4Double | The second matrix to compare. |

**Returns:** `true` if the given matrices are equal; `false` otherwise.

### op_Inequality(Matrix4x4Double, Matrix4x4Double) {#op_inequality}

Returns a boolean indicating whether the given two matrices are not equal.

```java
public static boolean op_Inequality(Matrix4x4Double value1, Matrix4x4Double value2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value1 | Matrix4x4Double | The first matrix to compare. |
| value2 | Matrix4x4Double | The second matrix to compare. |

**Returns:** `true` if the given matrices are not equal; `false` if they are equal.

### op_Multiply(Matrix4x4Double, Matrix4x4Double) {#op_multiply}

Multiplies a matrix by another matrix.

```java
public static Matrix4x4Double op_Multiply(Matrix4x4Double value1, Matrix4x4Double value2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value1 | Matrix4x4Double | The first source matrix. |
| value2 | Matrix4x4Double | The second source matrix. |

**Returns:** The result of the multiplication.

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### to_(Matrix4x4Double) {#to_}

Converts a [`Matrix4x4Double`](../matrix4x4double/) to a `Matrix4x4`

```java
public static Matrix4x4 to_(Matrix4x4Double mat)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mat | Matrix4x4Double | The matrix to convert. |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### to_Matrix4x4Double(Matrix4x4) {#to_matrix4x4double}

converts from `Matrix4x4` to [`Matrix4x4Double`](../matrix4x4double/)

```java
public static Matrix4x4Double to_Matrix4x4Double(Matrix4x4 mat)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mat | Matrix4x4 | The matrix to convert. |

**Returns:** [Matrix4x4Double](../../../com.aspose.cad.fileformats.glb.transforms/matrix4x4double/)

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

* namespace [com.aspose.cad.fileformats.glb.transforms](../../com.aspose.cad.fileformats.glb.transforms/)
* assembly [Aspose.CAD](../../)

