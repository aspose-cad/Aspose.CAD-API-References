---
title: "AffineTransform Class"
linktitle: "AffineTransform"
articleTitle: "AffineTransform"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.transforms.AffineTransform class. Represents an affine transform in 3D space, with two mutually exclusive representantions:` `..."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.glb.transforms/affinetransform/"
keywords: "AffineTransform, com.aspose.cad.fileformats.glb.transforms, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## AffineTransform class

Represents an affine transform in 3D space, with two mutually exclusive representantions:`
`

-
-

Depending on how [`AffineTransform`](../affinetransform/) structures are created, the underlaying`
`
fields must be interpreted as a Matrix4x3 or a Scale/Rotation/Translation chain.

This approach allows [`AffineTransform`](../affinetransform/) preserving the source transform, avoiding loosing`
`
precission when decomposing a matrix, or creating a matrix from a SRT chain.

Decomposing matrices is tricky because not all valid matrices can be decomposed; in particular`
`
squewed matrices will fail to decompose.

```java
public final class AffineTransform extends com.aspose.ms.lang.Struct<AffineTransform> implements com.aspose.ms.System.IEquatable<AffineTransform>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [AffineTransform](#constructor)() | Initializes a new instance of the AffineTransform class. |
| [AffineTransform](#constructor_1)(Nullable&lt;Vector3&gt;, Nullable&lt;Quaternion&gt;, Nullable&lt;Vector3&gt;) | Initializes a new instance of the AffineTransform class. |
| [AffineTransform](#constructor_2)(Quaternion) | Initializes a new instance of the AffineTransform class. |
| [AffineTransform](#constructor_3)(Quaternion, Vector3) | Initializes a new instance of the AffineTransform class. |
| [AffineTransform](#constructor_4)(Vector3, Quaternion, Vector3) | Initializes a new instance of the AffineTransform class. |
| [AffineTransform](#constructor_5)(Matrix4x4) | Initializes a new instance of the AffineTransform class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(AffineTransform) |  |
| static [areGeometricallyEquivalent](#aregeometricallyequivalent)(AffineTransform, AffineTransform, float) | Checks whether two transform represent the same geometric spatial transformation. |
| static [blend](#blend)(AffineTransform[], float[]) |  |
| [clone](#clone)() |  |
| static [createDecomposed](#createdecomposed)(Matrix4x4) |  |
| static [createFromAny](#createfromany)(Matrix4x4, Nullable&lt;Vector3&gt;, Nullable&lt;Quaternion&gt;, Nullable&lt;Vector3&gt;) |  |
| [equals](#equals)(Object) | `` |
| [equals](#equals_1)(AffineTransform) | `` |
| [getClass](#getclass)() |  |
| [getDecomposed](#getdecomposed)() | If this object represents a `Matrix4x4`, it returns a decomposed representation. |
| [getMatrix](#getmatrix)() | Returns the `Matrix4x4` transform of the current `AffineTransform` |
| [getRotation](#getrotation)() | Returns the rotation. |
| [getScale](#getscale)() | Returns the scale. |
| [getTranslation](#gettranslation)() | Returns the translation |
| [hashCode](#hashcode)() | `` |
| [isIdentity](#isidentity)() |  |
| [isLosslessDecomposable](#islosslessdecomposable)() | Returns a value indicating whether this transform can be decomposed to SRT without precission loss. |
| [isMatrix](#ismatrix)() | Returns a value indicating whether this `AffineTransform` represents a `Matrix4x4`. |
| [isSRT](#issrt)() | Returns a value indicating whether this `AffineTransform` represents a SRT chain. |
| [isValid](#isvalid)() |  |
| static [multiply](#multiply)(AffineTransform, AffineTransform) | Multiplies `a` by `b`. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](#op_equality)(AffineTransform, AffineTransform) |  |
| static [op_Inequality](#op_inequality)(AffineTransform, AffineTransform) |  |
| static [op_Multiply](#op_multiply)(AffineTransform, AffineTransform) |  |
| [toString](#tostring)() |  |
| static [to_AffineTransform](#to_affinetransform)(Matrix4x4) |  |
| static [to_AffineTransform](#to_affinetransform_1)(Quaternion) |  |
| static [transformNormal](#transformnormal)(Vector3, AffineTransform) |  |
| [tryDecompose](#trydecompose)(AffineTransform[]) |  |
| [tryDecompose](#trydecompose_1)(Vector3[], Quaternion[], Vector3[]) |  |
| static [tryInvert](#tryinvert)(AffineTransform, AffineTransform[]) | Inverts the specified transform. The return value indicates whether the operation succeeded. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [withRotation](#withrotation)(Quaternion) |  |
| [withScale](#withscale)(Vector3) |  |
| [withTranslation](#withtranslation)(Vector3) |  |

## Fields

| Name | Description |
| --- | --- |
| static IDENTITY |  |

### AffineTransform() {#constructor}

Initializes a new instance of the AffineTransform class.

### AffineTransform(Nullable&lt;Vector3&gt;, Nullable&lt;Quaternion&gt;, Nullable&lt;Vector3&gt;) {#constructor_1}

Initializes a new instance of the AffineTransform class.

| Parameter | Type | Description |
| --- | --- | --- |
| scale | Nullable<Vector3> |  |
| rotation | Nullable<Quaternion> |  |
| translation | Nullable<Vector3> |  |

### AffineTransform(Quaternion) {#constructor_2}

Initializes a new instance of the AffineTransform class.

| Parameter | Type | Description |
| --- | --- | --- |
| rotation | Quaternion |  |

### AffineTransform(Quaternion, Vector3) {#constructor_3}

Initializes a new instance of the AffineTransform class.

| Parameter | Type | Description |
| --- | --- | --- |
| rotation | Quaternion |  |
| translation | Vector3 |  |

### AffineTransform(Vector3, Quaternion, Vector3) {#constructor_4}

Initializes a new instance of the AffineTransform class.

| Parameter | Type | Description |
| --- | --- | --- |
| scale | Vector3 |  |
| rotation | Quaternion |  |
| translation | Vector3 |  |

### AffineTransform(Matrix4x4) {#constructor_5}

Initializes a new instance of the AffineTransform class.

| Parameter | Type | Description |
| --- | --- | --- |
| matrix | Matrix4x4 |  |

### Clone() {#clone}

```java
public AffineTransform Clone()
```

**Returns:** [AffineTransform](../../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)

### CloneTo(AffineTransform) {#cloneto}

```java
public void CloneTo(AffineTransform that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | AffineTransform |  |

### areGeometricallyEquivalent(AffineTransform, AffineTransform, float) {#aregeometricallyequivalent}

Checks whether two transform represent the same geometric spatial transformation.

```java
public static boolean areGeometricallyEquivalent(AffineTransform a, AffineTransform b, float tolerance)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | AffineTransform | the first transform to check. |
| b | AffineTransform | the second transform to check. |
| tolerance | float | the tolerance to handle floating point error. |

**Returns:** true if both transforms can be considered geometryically equivalent.

### blend(AffineTransform[], float[]) {#blend}

```java
public static AffineTransform blend(AffineTransform[] transforms, float[] weights)
```

| Parameter | Type | Description |
| --- | --- | --- |
| transforms | AffineTransform[] |  |
| weights | float[] |  |

**Returns:** [AffineTransform](../../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### createDecomposed(Matrix4x4) {#createdecomposed}

```java
public static AffineTransform createDecomposed(Matrix4x4 matrix)
```

| Parameter | Type | Description |
| --- | --- | --- |
| matrix | Matrix4x4 |  |

**Returns:** [AffineTransform](../../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)

### createFromAny(Matrix4x4, Nullable&lt;Vector3&gt;, Nullable&lt;Quaternion&gt;, Nullable&lt;Vector3&gt;) {#createfromany}

```java
public static AffineTransform createFromAny(Matrix4x4 matrix, com.aspose.ms.System.Nullable<Vector3> scale, com.aspose.ms.System.Nullable<Quaternion> rotation, com.aspose.ms.System.Nullable<Vector3> translation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| matrix | Matrix4x4 |  |
| scale | Nullable<Vector3> |  |
| rotation | Nullable<Quaternion> |  |
| translation | Nullable<Vector3> |  |

**Returns:** [AffineTransform](../../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)

### equals(Object) {#equals}

``

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### equals(AffineTransform) {#equals_1}

``

```java
public final boolean equals(AffineTransform other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | AffineTransform |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDecomposed() {#getdecomposed}

If this object represents a `Matrix4x4`, it returns a decomposed representation.

```java
public final AffineTransform getDecomposed()
```

**Returns:** a decomposed scale-rotation-translation representation

| Exception | Condition |
| --- | --- |
| InvalidOperationException | The matrix cannot be decomposed. |

### getMatrix() {#getmatrix}

Returns the `Matrix4x4` transform of the current [`AffineTransform`](../affinetransform/)

```java
public final Matrix4x4 getMatrix()
```

**Returns:** the `Matrix4x4` transform of the current [`AffineTransform`](../affinetransform/).

### getRotation() {#getrotation}

Returns the rotation.

```java
public final Quaternion getRotation()
```

**Returns:** the rotation. When the internal representation is a Matrix and cannot be decomposed.

| Exception | Condition |
| --- | --- |
| InvalidOperationException | When the internal representation is a Matrix and cannot be decomposed. |

### getScale() {#getscale}

Returns the scale.

```java
public final Vector3 getScale()
```

**Returns:** the scale. When the internal representation is a Matrix and cannot be decomposed.

| Exception | Condition |
| --- | --- |
| InvalidOperationException | When the internal representation is a Matrix and cannot be decomposed. |

### getTranslation() {#gettranslation}

Returns the translation

```java
public final Vector3 getTranslation()
```

**Returns:** the translation.

### hashCode() {#hashcode}

``

```java
public int hashCode()
```

**Returns:** int

### isIdentity() {#isidentity}

```java
public final boolean isIdentity()
```

**Returns:** boolean

### isLosslessDecomposable() {#islosslessdecomposable}

Returns a value indicating whether this transform can be decomposed to SRT without precission loss.

```java
public final boolean isLosslessDecomposable()
```

**Returns:** a value indicating whether this transform can be decomposed to SRT without precission loss.

### isMatrix() {#ismatrix}

Returns a value indicating whether this [`AffineTransform`](../affinetransform/) represents a `Matrix4x4`.

```java
public final boolean isMatrix()
```

**Returns:** a value indicating whether this [`AffineTransform`](../affinetransform/) represents a `Matrix4x4`.

### isSRT() {#issrt}

Returns a value indicating whether this [`AffineTransform`](../affinetransform/) represents a SRT chain.

```java
public final boolean isSRT()
```

**Returns:** a value indicating whether this [`AffineTransform`](../affinetransform/) represents a SRT chain.

### isValid() {#isvalid}

```java
public final boolean isValid()
```

**Returns:** boolean

### multiply(AffineTransform, AffineTransform) {#multiply}

Multiplies `a` by `b`.

```java
public static AffineTransform multiply(AffineTransform a, AffineTransform b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | AffineTransform | The left transform. |
| b | AffineTransform | The right transform. |

**Returns:** A new [`AffineTransform`](../affinetransform/) structure.

The returned value will use a decomposed`
`
representation it these two conditions are met:`
`

-
-

Otherwise the returned value will use a Matrix representation.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Equality(AffineTransform, AffineTransform) {#op_equality}

```java
public static boolean op_Equality(AffineTransform a, AffineTransform b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | AffineTransform |  |
| b | AffineTransform |  |

**Returns:** boolean

### op_Inequality(AffineTransform, AffineTransform) {#op_inequality}

```java
public static boolean op_Inequality(AffineTransform a, AffineTransform b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | AffineTransform |  |
| b | AffineTransform |  |

**Returns:** boolean

### op_Multiply(AffineTransform, AffineTransform) {#op_multiply}

```java
public static AffineTransform op_Multiply(AffineTransform a, AffineTransform b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | AffineTransform |  |
| b | AffineTransform |  |

**Returns:** [AffineTransform](../../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### to_AffineTransform(Matrix4x4) {#to_affinetransform}

```java
public static AffineTransform to_AffineTransform(Matrix4x4 matrix)
```

| Parameter | Type | Description |
| --- | --- | --- |
| matrix | Matrix4x4 |  |

**Returns:** [AffineTransform](../../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)

### to_AffineTransform(Quaternion) {#to_affinetransform_1}

```java
public static AffineTransform to_AffineTransform(Quaternion rotation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rotation | Quaternion |  |

**Returns:** [AffineTransform](../../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)

### transformNormal(Vector3, AffineTransform) {#transformnormal}

```java
public static Vector3 transformNormal(Vector3 vector, AffineTransform xform)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vector | Vector3 |  |
| xform | AffineTransform |  |

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### tryDecompose(AffineTransform[]) {#trydecompose}

```java
public final boolean tryDecompose(AffineTransform[] transform)
```

| Parameter | Type | Description |
| --- | --- | --- |
| transform | AffineTransform[] |  |

**Returns:** boolean

### tryDecompose(Vector3[], Quaternion[], Vector3[]) {#trydecompose_1}

```java
public final boolean tryDecompose(Vector3[] scale, Quaternion[] rotation, Vector3[] translation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scale | Vector3[] |  |
| rotation | Quaternion[] |  |
| translation | Vector3[] |  |

**Returns:** boolean

### tryInvert(AffineTransform, AffineTransform[]) {#tryinvert}

Inverts the specified transform. The return value indicates whether the operation succeeded.

```java
public static boolean tryInvert(AffineTransform xform, AffineTransform[] inverse)
```

| Parameter | Type | Description |
| --- | --- | --- |
| xform | AffineTransform | The transform to invert. |
| inverse | AffineTransform[] | The inverted result. |

**Returns:** `true` if the operation succeeds.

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

### withRotation(Quaternion) {#withrotation}

```java
public final AffineTransform withRotation(Quaternion rotation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rotation | Quaternion |  |

**Returns:** [AffineTransform](../../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)

### withScale(Vector3) {#withscale}

```java
public final AffineTransform withScale(Vector3 scale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scale | Vector3 |  |

**Returns:** [AffineTransform](../../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)

### withTranslation(Vector3) {#withtranslation}

```java
public final AffineTransform withTranslation(Vector3 translation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| translation | Vector3 |  |

**Returns:** [AffineTransform](../../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)

### See Also

* namespace [com.aspose.cad.fileformats.glb.transforms](../../com.aspose.cad.fileformats.glb.transforms/)
* assembly [Aspose.CAD](../../)

