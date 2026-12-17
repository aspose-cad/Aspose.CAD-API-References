---
title: "Matrix Class"
linktitle: "Matrix"
articleTitle: "Matrix"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Matrix class. The matrix. Matrix transformations embody mathematical changes to points within a coordi..."
type: docs
weight: 810
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/matrix/"
keywords: "Matrix, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Matrix class

The matrix.
Matrix transformations embody mathematical changes to points within a coordinate systems or the coordinate system itself.
The matrix element contains a 4-by-4 matrix of floating-point values.

```java
public class Matrix extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Matrix](#constructor)() | Initializes a new instance of the `Matrix` class to the geometric transform defined by the specified rectangle and array of points. |
| [Matrix](#constructor_1)(float, float, float, float, float, float) | Initializes a new instance of the `Matrix` class. |
| [Matrix](#constructor_2)(RectangleF, PointF[]) | Initializes a new instance of the `com.aspose.cad.Matrix` class to the geometric transform defined by the specified rectangle and array of points. |
| [Matrix](#constructor_3)(Rectangle, Point[]) | Initializes a new instance of the `com.aspose.cad.Matrix` class to the geometric transform defined by the specified rectangle and array of points. |
| [Matrix](#constructor_4)() | Initializes a new instance of the Matrix class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) | Determines whether the specified `java.lang.Object` is equal to this instance. |
| static [equals](#equals_1)(Matrix, Matrix) | Determines whether two matrixes are equal. |
| [equals](#equals_2)(Object) |  |
| [getClass](#getclass)() |  |
| [getClass](#getclass_1)() |  |
| [getElements](#getelements)() | Returns an array of floating-point values that represents the elements of this `Matrix`. |
| [getM11](#getm11)() | Returns the matrix element at first row first column. Represents scale along X axis. |
| [getM12](#getm12)() | Returns the matrix element at first row second column. Represents shear along Y axis. |
| [getM21](#getm21)() | Returns the matrix element at second row first column. Represents shear along X axis. |
| [getM22](#getm22)() | Returns the matrix element at second row second column. Represents scale along Y axis. |
| [getM31](#getm31)() | Returns the matrix element at third row first column. Represents translation along X axis. |
| [getM32](#getm32)() | Returns the matrix element at third row first column. Represents translation along Y axis. |
| [getSid](#getsid)() | Returns the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element. Optional attribute. |
| [getText](#gettext)() | Returns the value as float4x4 text. |
| [hashCode](#hashcode)() | Returns a hash code for this instance. |
| [hashCode](#hashcode_1)() |  |
| [multiply](#multiply)(Matrix, MatrixOrder) | Multiplies this Matrix by the matrix specified in the matrix parameter, and in the order specified in the order parameter. |
| [multiply](#multiply_1)(Matrix) | Multiplies this Matrix by the matrix specified in the matrix parameter using (default) Prepend order. |
| [notify](#notify)() |  |
| [notify](#notify_1)() |  |
| [notifyAll](#notifyall)() |  |
| [notifyAll](#notifyall_1)() |  |
| static [op_Equality](#op_equality)(Matrix, Matrix) | Implements the operator ==. |
| static [op_Inequality](#op_inequality)(Matrix, Matrix) | Implements the operator !=. |
| [reset](#reset)() | Resets this Matrix to have the elements of the identity matrix. |
| [rotate](#rotate)(float, MatrixOrder) | Applies a clockwise rotation of an amount specified in the angle parameter, around the origin (zero x and y coordinates) for this Matrix in the specified order. |
| [rotate](#rotate_1)(float) | Applies a clockwise rotation of an amount specified in the angle parameter, around the origin (zero x and y coordinates) for this Matrix in the default (Prepend) order. |
| [rotateAt](#rotateat)(float, PointF, MatrixOrder) | Applies a clockwise rotation about the specified point to this Matrix in the specified order. |
| [rotateAt](#rotateat_1)(float, PointF) | Applies a clockwise rotation about the specified point to this Matrix in the default (Prepend) order. |
| [scale](#scale)(float, float, MatrixOrder) | Applies the specified scale vector (scaleX and scaleY) to this `Matrix` using the specified order. |
| [scale](#scale_1)(float, float) | Applies the specified scale vector (scaleX and scaleY) to this Matrix using (default) Prepend order. |
| [setSid](#setsid)(String) | Sets the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element. Optional attribute. |
| [setText](#settext)(String) | Sets the value as float4x4 text. |
| [toString](#tostring)() | Returns a String that represents this instance. |
| [toString](#tostring_1)() |  |
| [transformPoints](#transformpoints)(PointF[]) | Applies the geometric transform represented by this `Matrix` to a specified array of points. |
| [translate](#translate)(float, float, MatrixOrder) | Applies the specified translation vector to this Matrix in the specified order. |
| [translate](#translate_1)(float, float) | Applies the specified translation vector to this `Matrix` using (default) Prepend order. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [wait](#wait_3)() |  |
| [wait](#wait_4)(long) |  |
| [wait](#wait_5)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static TYPE_FLIP | This flag bit indicates that the transform defined by this object performs a mirror image flip about some axis which changes the normally right handed coordinate system into a left handed system in addition to the conversions indicated by other flag bits. A right handed coordinate system is one where the positive X axis rotates counterclockwise to overlay the positive Y axis similar to the direction that the fingers on your right hand curl when you stare end on at your thumb. A left handed coordinate system is one where the positive X axis rotates clockwise to overlay the positive Y axis similar to the direction that the fingers on your left hand curl. There is no mathematical way to determine the angle of the original flipping or mirroring transformation since all angles of flip are identical given an appropriate adjusting rotation. NOTE: TypeFlip was added after GENERAL_TRANSFORM was in public circulation and the flag bits could no longer be conveniently renumbered without introducing binary incompatibility in outside code. |
| static TYPE_GENERAL_ROTATION | This flag bit indicates that the transform defined by this object performs a rotation by an arbitrary angle in addition to the conversions indicated by other flag bits. A rotation changes the angles of vectors by the same amount regardless of the original direction of the vector and without changing the length of the vector. This flag bit is mutually exclusive with the |
| static TYPE_GENERAL_SCALE | A general scale multiplies the length of vectors by different amounts in the x and y directions without changing the angle between perpendicular vectors. This flag bit is mutually exclusive with the TypeUniformScale flag. |
| static TYPE_GENERAL_TRANSFORM | This constant indicates that the transform defined by this object performs an arbitrary conversion of the input coordinates. If this transform can be classified by any of the above constants, the type will either be the constant TypeIdentity or a combination of the appropriate flag bits for the various coordinate conversions that this transform performs. |
| static TYPE_IDENTITY | An identity transform is one in which the output coordinates are always the same as the input coordinates. If this transform is anything other than the identity transform, the type will either be the constant GENERAL_TRANSFORM or a combination of the appropriate flag bits for the various coordinate conversions that this transform performs. |
| static TYPE_MASK_ROTATION | This constant is a bit mask for any of the rotation flag bits. |
| static TYPE_MASK_SCALE | This constant is a bit mask for any of the scale flag bits. |
| static TYPE_QUADRANT_ROTATION | This flag bit indicates that the transform defined by this object performs a quadrant rotation by some multiple of 90 degrees in addition to the conversions indicated by other flag bits. A rotation changes the angles of vectors by the same amount regardless of the original direction of the vector and without changing the length of the vector. This flag bit is mutually exclusive with the TypeGeneralRotation flag. |
| static TYPE_TRANSLATION | A translation moves the coordinates by a constant amount in x and y without changing the length or angle of vectors. |
| static TYPE_UNIFORM_SCALE | A uniform scale multiplies the length of vectors by the same amount in both the x and y directions without changing the angle between vectors. This flag bit is mutually exclusive with the TypeGeneralScale flag. |

### Matrix() {#constructor}

Initializes a new instance of the [`Matrix`](../../com.aspose.cad/matrix/) class to the geometric transform defined by the specified rectangle and array of points.

### Matrix(float, float, float, float, float, float) {#constructor_1}

Initializes a new instance of the `Matrix` class.

| Parameter | Type | Description |
| --- | --- | --- |
| m11 | float | m00 M11 Scale X |
| m12 | float | m10 M12 Shear Y |
| m21 | float | m01 M21 Shear X |
| m22 | float | m11 M22 Scale Y |
| m31 | float | m02 M31 Translate X |
| m32 | float | m12 M32 Translate Y |

### Matrix(RectangleF, PointF[]) {#constructor_2}

Initializes a new instance of the `com.aspose.cad.Matrix` class to the geometric transform defined by the specified rectangle and array of points.

| Parameter | Type | Description |
| --- | --- | --- |
| rect | RectangleF | A `com.aspose.cad.RectangleF` structure that represents the rectangle to be transformed. |
| plgpts | PointF[] | An array of three `com.aspose.cad.PointF` structures that represents the points of a parallelogram to which the upper-left, upper-right, and lower-left corners of the rectangle is to be transformed. The lower-right corner of the parallelogram is implied by the first three corners. |

### Matrix(Rectangle, Point[]) {#constructor_3}

Initializes a new instance of the `com.aspose.cad.Matrix` class to the geometric transform defined by the specified rectangle and array of points.

| Parameter | Type | Description |
| --- | --- | --- |
| rect | Rectangle | A `com.aspose.cad.Rectangle` structure that represents the rectangle to be transformed. |
| plgpts | Point[] | An array of three `com.aspose.cad.Point` structures that represents the points of a parallelogram to which the upper-left, upper-right, and lower-left corners of the rectangle is to be transformed. The lower-right corner of the parallelogram is implied by the first three corners. |

### Matrix() {#constructor_4}

Initializes a new instance of the Matrix class.

### equals(Object) {#equals}

Determines whether the specified `java.lang.Object` is equal to this instance.

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | The `java.lang.Object` to compare with this instance. |

**Returns:** `true` if the specified `java.lang.Object` is equal to this instance; otherwise, `false`.

| Exception | Condition |
| --- | --- |
| NullReferenceException | The `obj` parameter is null. |
| NullReferenceException | The `obj` parameter is null. |

### equals(Matrix, Matrix) {#equals_1}

Determines whether two matrixes are equal.

```java
public static boolean equals(Matrix a, Matrix b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | Matrix | The first matrix to compare. |
| b | Matrix | The second matrix to compare. |

**Returns:** `true` if matrixes are equal.

### equals(Object) {#equals_2}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getClass() {#getclass_1}

```java
public final Class getClass()
```

**Returns:** Class

### getElements() {#getelements}

Returns an array of floating-point values that represents the elements of this `Matrix`.

```java
public float[] getElements()
```

**Returns:** An array of floating-point values that represents the elements of this `Matrix`.

### getM11() {#getm11}

Returns the matrix element at first row first column. Represents scale along X axis.

```java
public float getM11()
```

**Returns:** the matrix element at first row first column. Represents scale along X axis.

### getM12() {#getm12}

Returns the matrix element at first row second column. Represents shear along Y axis.

```java
public float getM12()
```

**Returns:** the matrix element at first row second column. Represents shear along Y axis.

### getM21() {#getm21}

Returns the matrix element at second row first column. Represents shear along X axis.

```java
public float getM21()
```

**Returns:** the matrix element at second row first column. Represents shear along X axis.

### getM22() {#getm22}

Returns the matrix element at second row second column. Represents scale along Y axis.

```java
public float getM22()
```

**Returns:** the matrix element at second row second column. Represents scale along Y axis.

### getM31() {#getm31}

Returns the matrix element at third row first column. Represents translation along X axis.

```java
public float getM31()
```

**Returns:** the matrix element at third row first column. Represents translation along X axis.

### getM32() {#getm32}

Returns the matrix element at third row first column. Represents translation along Y axis.

```java
public float getM32()
```

**Returns:** the matrix element at third row first column. Represents translation along Y axis.

### getSid() {#getsid}

Returns the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element. Optional attribute.

```java
public final String getSid()
```

**Returns:** the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element. Optional attribute.

### getText() {#gettext}

Returns the value as float4x4 text.

```java
public final String getText()
```

**Returns:** the value as float4x4 text.

### hashCode() {#hashcode}

Returns a hash code for this instance.

```java
public int hashCode()
```

**Returns:** A hash code for this instance, suitable for use in hashing algorithms and data structures like a hash table.

### hashCode() {#hashcode_1}

```java
public int hashCode()
```

**Returns:** int

### multiply(Matrix, MatrixOrder) {#multiply}

Multiplies this Matrix by the matrix specified in the matrix parameter, and in the order specified in the order parameter.

```java
public void multiply(Matrix Tx, MatrixOrder order)
```

| Parameter | Type | Description |
| --- | --- | --- |
| Tx | Matrix | The tx. |
| order | MatrixOrder | The order. |

### multiply(Matrix) {#multiply_1}

Multiplies this Matrix by the matrix specified in the matrix parameter using (default) Prepend order.

```java
public void multiply(Matrix Tx)
```

| Parameter | Type | Description |
| --- | --- | --- |
| Tx | Matrix | The matrix to multiply with. |

### notify() {#notify}

```java
public final void notify()
```

### notify() {#notify_1}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### notifyAll() {#notifyall_1}

```java
public final void notifyAll()
```

### op_Equality(Matrix, Matrix) {#op_equality}

Implements the operator ==.

```java
public static boolean op_Equality(Matrix matrix1, Matrix matrix2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| matrix1 | Matrix | The first matrix to compare. |
| matrix2 | Matrix | The second matrix to compare. |

**Returns:** The result of the operator.

### op_Inequality(Matrix, Matrix) {#op_inequality}

Implements the operator !=.

```java
public static boolean op_Inequality(Matrix matrix1, Matrix matrix2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| matrix1 | Matrix | The first matrix to compare. |
| matrix2 | Matrix | The second matrix to compare. |

**Returns:** The result of the operator.

### reset() {#reset}

Resets this Matrix to have the elements of the identity matrix.

```java
public void reset()
```

### rotate(float, MatrixOrder) {#rotate}

Applies a clockwise rotation of an amount specified in the angle parameter, around the origin (zero x and y coordinates) for this Matrix in the specified order.

```java
public void rotate(float angle, MatrixOrder order)
```

| Parameter | Type | Description |
| --- | --- | --- |
| angle | float | The rotate angle. |
| order | MatrixOrder | The matrix order. |

### rotate(float) {#rotate_1}

Applies a clockwise rotation of an amount specified in the angle parameter, around the origin (zero x and y coordinates) for this Matrix in the default (Prepend) order.

```java
public void rotate(float angle)
```

| Parameter | Type | Description |
| --- | --- | --- |
| angle | float | The rotate angle. |

### rotateAt(float, PointF, MatrixOrder) {#rotateat}

Applies a clockwise rotation about the specified point to this Matrix in the specified order.

```java
public void rotateAt(float angle, PointF point, MatrixOrder order)
```

| Parameter | Type | Description |
| --- | --- | --- |
| angle | float | The angle. |
| point | PointF | The point. |
| order | MatrixOrder | The order. |

### rotateAt(float, PointF) {#rotateat_1}

Applies a clockwise rotation about the specified point to this Matrix in the default (Prepend) order.

```java
public void rotateAt(float angle, PointF point)
```

| Parameter | Type | Description |
| --- | --- | --- |
| angle | float | The angle. |
| point | PointF | The point. |

### scale(float, float, MatrixOrder) {#scale}

Applies the specified scale vector (scaleX and scaleY) to this `Matrix` using the specified order.

```java
public void scale(float scaleX, float scaleY, MatrixOrder order)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scaleX | float | The scale X. |
| scaleY | float | The scale Y. |
| order | MatrixOrder | The order. |

### scale(float, float) {#scale_1}

Applies the specified scale vector (scaleX and scaleY) to this Matrix using (default) Prepend order.

```java
public void scale(float sx, float sy)
```

| Parameter | Type | Description |
| --- | --- | --- |
| sx | float | The sx. |
| sy | float | The sy. |

### setSid(String) {#setsid}

Sets the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element. Optional attribute.

```java
public final void setSid(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element. Optional attribute. |

### setText(String) {#settext}

Sets the value as float4x4 text.

```java
public final void setText(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### toString() {#tostring}

Returns a [String](http://docs.oracle.com/javase/7/docs/api/java/lang/String.html?is-external=true) that represents this instance.

```java
public String toString()
```

**Returns:** A [String](http://docs.oracle.com/javase/7/docs/api/java/lang/String.html?is-external=true) that represents this instance.

### toString() {#tostring_1}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### transformPoints(PointF[]) {#transformpoints}

Applies the geometric transform represented by this `Matrix` to a specified array of points.

```java
public void transformPoints(PointF[] points)
```

| Parameter | Type | Description |
| --- | --- | --- |
| points | PointF[] | The points. |

### translate(float, float, MatrixOrder) {#translate}

Applies the specified translation vector to this Matrix in the specified order.

```java
public void translate(float offsetX, float offsetY, MatrixOrder order)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offsetX | float | The offset X. |
| offsetY | float | The offset Y. |
| order | MatrixOrder | The order. |

### translate(float, float) {#translate_1}

Applies the specified translation vector to this `Matrix` using (default) Prepend order.

```java
public void translate(float tx, float ty)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tx | float | The tx. |
| ty | float | The ty. |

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

### wait() {#wait_3}

```java
public final void wait()
```

### wait(long) {#wait_4}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_5}

```java
public final void wait(long arg0, int arg1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

### See Also

* class [ColladaElement](../colladaelement/)
* namespace [com.aspose.cad.fileformats.collada.fileparser.elements](../../com.aspose.cad.fileformats.collada.fileparser.elements/)
* assembly [Aspose.CAD](../../)

