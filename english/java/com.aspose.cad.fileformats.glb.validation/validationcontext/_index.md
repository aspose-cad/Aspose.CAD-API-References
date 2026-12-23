---
title: "ValidationContext Class"
linktitle: "ValidationContext"
articleTitle: "ValidationContext"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.validation.ValidationContext class. Utility class used in the process of model validation."
type: docs
weight: 80
url: "/java/com.aspose.cad.fileformats.glb.validation/validationcontext/"
keywords: "ValidationContext, com.aspose.cad.fileformats.glb.validation, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ValidationContext class

Utility class used in the process of model validation.

```java
public final class ValidationContext implements Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [ValidationContext](#constructor)() | Initializes a new instance of the ValidationContext class. |
| [ValidationContext](#constructor_1)(ValidationResult) | Initializes a new instance of the ValidationContext class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(ValidationContext) |  |
| [areEqual](#areequal)(ValueLocation, TValue, TValue) |  |
| [areJoints](#arejoints)(ValueLocation, IGenericList&lt;Vector4&gt;, int) |  |
| [areNormals](#arenormals)(ValueLocation, IGenericList&lt;Vector3&gt;) |  |
| [arePositions](#arepositions)(ValueLocation, IGenericList&lt;Vector3&gt;) |  |
| [areRotations](#arerotations)(ValueLocation, IGenericList&lt;Quaternion&gt;) |  |
| [areSameReference](#aresamereference)(ValueLocation, TRef, TRef) |  |
| [areTangents](#aretangents)(ValueLocation, IGenericList&lt;Vector4&gt;) |  |
| [clone](#clone)() |  |
| [enumsAreEqual](#enumsareequal)(ValueLocation, TValue, TValue) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getContext](#getcontext)(JsonSerializable) |  |
| [getRoot](#getroot)() |  |
| [getTryFix](#gettryfix)() |  |
| [hashCode](#hashcode)() |  |
| [isAnyOf](#isanyof)(ValueLocation, T, T...) |  |
| [isAnyOf](#isanyof_1)(ValueLocation, AttributeFormat, AttributeFormat...) |  |
| [isDefaultOrWithin](#isdefaultorwithin)(ValueLocation, Nullable&lt;TValue&gt;, TValue, TValue) |  |
| [isDefined](#isdefined)(ValueLocation, T) |  |
| [isDefined](#isdefined_1)(ValueLocation, Nullable&lt;T&gt;) |  |
| static [isEquals](#isequals)(ValidationContext, ValidationContext) |  |
| [isGreater](#isgreater)(ValueLocation, TValue, TValue) |  |
| [isGreaterOrEqual](#isgreaterorequal)(ValueLocation, TValue, TValue) |  |
| [isInRange](#isinrange)(ValueLocation, T, T, T) |  |
| [isJsonSerializable](#isjsonserializable)(ValueLocation, Object) |  |
| [isLess](#isless)(ValueLocation, TValue, TValue) |  |
| [isLessOrEqual](#islessorequal)(ValueLocation, TValue, TValue) |  |
| [isMatrix](#ismatrix)(ValueLocation, Matrix4x4) |  |
| [isMatrix](#ismatrix_1)(ValueLocation, Matrix4x4, boolean) |  |
| [isMatrix](#ismatrix_2)(ValueLocation, Matrix4x4, boolean, boolean) |  |
| [isMatrix4x3](#ismatrix4x3)(ValueLocation, Matrix4x4) |  |
| [isMatrix4x3](#ismatrix4x3_1)(ValueLocation, Matrix4x4, boolean) |  |
| [isMatrix4x3](#ismatrix4x3_2)(ValueLocation, Matrix4x4, boolean, boolean) |  |
| [isMultipleOf](#ismultipleof)(ValueLocation, int, int) |  |
| [isNormal](#isnormal)(ValueLocation, Vector3, ExceptionSeverity) |  |
| [isNullOrInRange](#isnullorinrange)(ValueLocation, Nullable&lt;Integer&gt;, int, IGenericList&lt;T&gt;) |  |
| [isNullOrInRange](#isnullorinrange_1)(ValueLocation, Nullable&lt;Integer&gt;, int, int) |  |
| [isNullOrIndex](#isnullorindex)(ValueLocation, Nullable&lt;Integer&gt;, IGenericList&lt;T&gt;) |  |
| [isNullOrMatrix](#isnullormatrix)(ValueLocation, Matrix4x4) |  |
| [isNullOrMatrix](#isnullormatrix_1)(ValueLocation, Matrix4x4, boolean) |  |
| [isNullOrMatrix](#isnullormatrix_2)(ValueLocation, Matrix4x4, boolean, boolean) |  |
| [isNullOrMatrix4x3](#isnullormatrix4x3)(ValueLocation, Matrix4x4) |  |
| [isNullOrMatrix4x3](#isnullormatrix4x3_1)(ValueLocation, Matrix4x4, boolean) |  |
| [isNullOrMatrix4x3](#isnullormatrix4x3_2)(ValueLocation, Matrix4x4, boolean, boolean) |  |
| [isNullOrValidURI](#isnullorvaliduri)(ValueLocation, String, String...) |  |
| [isPosition](#isposition)(ValueLocation, Vector3) |  |
| [isRotation](#isrotation)(ValueLocation, Quaternion) |  |
| [isSetCollection](#issetcollection)(ValueLocation, IGenericEnumerable&lt;T&gt;) |  |
| [isTrue](#istrue)(ValueLocation, boolean, String) |  |
| [isTrue](#istrue_1)(ValueLocation, boolean, String, ExceptionSeverity) |  |
| [isUndefined](#isundefined)(ValueLocation, T) |  |
| [isUndefined](#isundefined_1)(ValueLocation, Nullable&lt;T&gt;) |  |
| [isValidURI](#isvaliduri)(ValueLocation, String, String...) |  |
| [mustBeNull](#mustbenull)(ValueLocation, Object) |  |
| [nonNegative](#nonnegative)(ValueLocation, Nullable&lt;Integer&gt;) |  |
| [notNull](#notnull)(ValueLocation, Object) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [that](#that)(Action) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### ValidationContext() {#constructor}

Initializes a new instance of the ValidationContext class.

### ValidationContext(ValidationResult) {#constructor_1}

Initializes a new instance of the ValidationContext class.

| Parameter | Type | Description |
| --- | --- | --- |
| result | ValidationResult |  |

### Clone() {#clone}

```java
public ValidationContext Clone()
```

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### CloneTo(ValidationContext) {#cloneto}

```java
public void CloneTo(ValidationContext that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | ValidationContext |  |

### areEqual(ValueLocation, TValue, TValue) {#areequal}

```java
public final <TValue> ValidationContext areEqual(ValueLocation parameterName, TValue value, TValue expected)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | TValue |  |
| expected | TValue |  |

**Returns:** <TValue> ValidationContext

### areJoints(ValueLocation, IGenericList&lt;Vector4&gt;, int) {#arejoints}

```java
public final ValidationContext areJoints(ValueLocation pname, com.aspose.ms.System.Collections.Generic.IGenericList<Vector4> joints, int skinsMaxJointCount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| joints | IGenericList<Vector4> |  |
| skinsMaxJointCount | int |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### areNormals(ValueLocation, IGenericList&lt;Vector3&gt;) {#arenormals}

```java
public final ValidationContext areNormals(ValueLocation pname, com.aspose.ms.System.Collections.Generic.IGenericList<Vector3> normals)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| normals | IGenericList<Vector3> |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### arePositions(ValueLocation, IGenericList&lt;Vector3&gt;) {#arepositions}

```java
public final ValidationContext arePositions(ValueLocation pname, com.aspose.ms.System.Collections.Generic.IGenericList<Vector3> positions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| positions | IGenericList<Vector3> |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### areRotations(ValueLocation, IGenericList&lt;Quaternion&gt;) {#arerotations}

```java
public final ValidationContext areRotations(ValueLocation pname, com.aspose.ms.System.Collections.Generic.IGenericList<Quaternion> rotations)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| rotations | IGenericList<Quaternion> |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### areSameReference(ValueLocation, TRef, TRef) {#aresamereference}

```java
public final <TRef> ValidationContext areSameReference(ValueLocation parameterName, TRef value, TRef expected)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | TRef |  |
| expected | TRef |  |

**Returns:** <TRef> ValidationContext

### areTangents(ValueLocation, IGenericList&lt;Vector4&gt;) {#aretangents}

```java
public final ValidationContext areTangents(ValueLocation pname, com.aspose.ms.System.Collections.Generic.IGenericList<Vector4> tangents)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| tangents | IGenericList<Vector4> |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### enumsAreEqual(ValueLocation, TValue, TValue) {#enumsareequal}

```java
public final <TValue extends Enum<TValue>> ValidationContext enumsAreEqual(ValueLocation parameterName, TValue value, TValue expected)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | TValue |  |
| expected | TValue |  |

**Returns:** <TValue extends Enum<TValue>> ValidationContext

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

### getContext(JsonSerializable) {#getcontext}

```java
public final ValidationContext getContext(JsonSerializable target)
```

| Parameter | Type | Description |
| --- | --- | --- |
| target | JsonSerializable |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### getRoot() {#getroot}

```java
public final GlbData getRoot()
```

**Returns:** [GlbData](../../com.aspose.cad.fileformats.glb/glbdata/)

### getTryFix() {#gettryfix}

```java
public final boolean getTryFix()
```

**Returns:** boolean

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isAnyOf(ValueLocation, T, T...) {#isanyof}

```java
public final <T> ValidationContext isAnyOf(ValueLocation parameterName, T value, T... values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | T |  |
| values | T... |  |

**Returns:** <T> ValidationContext

### isAnyOf(ValueLocation, AttributeFormat, AttributeFormat...) {#isanyof_1}

```java
public final ValidationContext isAnyOf(ValueLocation parameterName, AttributeFormat value, AttributeFormat... values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | AttributeFormat |  |
| values | AttributeFormat... |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isDefaultOrWithin(ValueLocation, Nullable&lt;TValue&gt;, TValue, TValue) {#isdefaultorwithin}

```java
public final <TValue extends Comparable<TValue>> ValidationContext isDefaultOrWithin(ValueLocation parameterName, com.aspose.ms.System.Nullable<TValue> value, TValue minInclusive, TValue maxInclusive)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | Nullable<TValue> |  |
| minInclusive | TValue |  |
| maxInclusive | TValue |  |

**Returns:** <TValue extends Comparable<TValue>> ValidationContext

### isDefined(ValueLocation, T) {#isdefined}

```java
public final <T> ValidationContext isDefined(ValueLocation parameterName, T value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | T |  |

**Returns:** <T> ValidationContext

### isDefined(ValueLocation, Nullable&lt;T&gt;) {#isdefined_1}

```java
public final <T> ValidationContext isDefined(ValueLocation parameterName, com.aspose.ms.System.Nullable<T> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | Nullable<T> |  |

**Returns:** <T> ValidationContext

### isEquals(ValidationContext, ValidationContext) {#isequals}

```java
public static boolean isEquals(ValidationContext obj1, ValidationContext obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | ValidationContext |  |
| obj2 | ValidationContext |  |

**Returns:** boolean

### isGreater(ValueLocation, TValue, TValue) {#isgreater}

```java
public final <TValue extends Comparable<TValue>> ValidationContext isGreater(ValueLocation parameterName, TValue value, TValue min)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | TValue |  |
| min | TValue |  |

**Returns:** <TValue extends Comparable<TValue>> ValidationContext

### isGreaterOrEqual(ValueLocation, TValue, TValue) {#isgreaterorequal}

```java
public final <TValue extends Comparable<TValue>> ValidationContext isGreaterOrEqual(ValueLocation parameterName, TValue value, TValue min)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | TValue |  |
| min | TValue |  |

**Returns:** <TValue extends Comparable<TValue>> ValidationContext

### isInRange(ValueLocation, T, T, T) {#isinrange}

```java
public final <T extends Comparable<T>> ValidationContext isInRange(ValueLocation pname, T value, T minInclusive, T maxInclusive)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| value | T |  |
| minInclusive | T |  |
| maxInclusive | T |  |

**Returns:** <T extends Comparable<T>> ValidationContext

### isJsonSerializable(ValueLocation, Object) {#isjsonserializable}

```java
public final ValidationContext isJsonSerializable(ValueLocation parameterName, Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | Object |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isLess(ValueLocation, TValue, TValue) {#isless}

```java
public final <TValue extends Comparable<TValue>> ValidationContext isLess(ValueLocation parameterName, TValue value, TValue max)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | TValue |  |
| max | TValue |  |

**Returns:** <TValue extends Comparable<TValue>> ValidationContext

### isLessOrEqual(ValueLocation, TValue, TValue) {#islessorequal}

```java
public final <TValue extends Comparable<TValue>> ValidationContext isLessOrEqual(ValueLocation parameterName, TValue value, TValue max)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | TValue |  |
| max | TValue |  |

**Returns:** <TValue extends Comparable<TValue>> ValidationContext

### isMatrix(ValueLocation, Matrix4x4) {#ismatrix}

```java
public final ValidationContext isMatrix(ValueLocation pname, Matrix4x4 matrix)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| matrix | Matrix4x4 |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isMatrix(ValueLocation, Matrix4x4, boolean) {#ismatrix_1}

```java
public final ValidationContext isMatrix(ValueLocation pname, Matrix4x4 matrix, boolean mustInvert)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| matrix | Matrix4x4 |  |
| mustInvert | boolean |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isMatrix(ValueLocation, Matrix4x4, boolean, boolean) {#ismatrix_2}

```java
public final ValidationContext isMatrix(ValueLocation pname, Matrix4x4 matrix, boolean mustInvert, boolean mustDecompose)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| matrix | Matrix4x4 |  |
| mustInvert | boolean |  |
| mustDecompose | boolean |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isMatrix4x3(ValueLocation, Matrix4x4) {#ismatrix4x3}

```java
public final ValidationContext isMatrix4x3(ValueLocation pname, Matrix4x4 matrix)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| matrix | Matrix4x4 |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isMatrix4x3(ValueLocation, Matrix4x4, boolean) {#ismatrix4x3_1}

```java
public final ValidationContext isMatrix4x3(ValueLocation pname, Matrix4x4 matrix, boolean mustInvert)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| matrix | Matrix4x4 |  |
| mustInvert | boolean |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isMatrix4x3(ValueLocation, Matrix4x4, boolean, boolean) {#ismatrix4x3_2}

```java
public final ValidationContext isMatrix4x3(ValueLocation pname, Matrix4x4 matrix, boolean mustInvert, boolean mustDecompose)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| matrix | Matrix4x4 |  |
| mustInvert | boolean |  |
| mustDecompose | boolean |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isMultipleOf(ValueLocation, int, int) {#ismultipleof}

```java
public final ValidationContext isMultipleOf(ValueLocation parameterName, int value, int multiple)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | int |  |
| multiple | int |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isNormal(ValueLocation, Vector3, ExceptionSeverity) {#isnormal}

```java
public final ValidationContext isNormal(ValueLocation pname, Vector3 normal, ExceptionSeverity severity)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| normal | Vector3 |  |
| severity | ExceptionSeverity |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isNullOrInRange(ValueLocation, Nullable&lt;Integer&gt;, int, IGenericList&lt;T&gt;) {#isnullorinrange}

```java
public final <T> ValidationContext isNullOrInRange(ValueLocation parameterName, com.aspose.ms.System.Nullable<Integer> offset, int length, com.aspose.ms.System.Collections.Generic.IGenericList<T> array)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| offset | Nullable<Integer> |  |
| length | int |  |
| array | IGenericList<T> |  |

**Returns:** <T> ValidationContext

### isNullOrInRange(ValueLocation, Nullable&lt;Integer&gt;, int, int) {#isnullorinrange_1}

```java
public final ValidationContext isNullOrInRange(ValueLocation parameterName, com.aspose.ms.System.Nullable<Integer> offset, int length, int arrayLength)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| offset | Nullable<Integer> |  |
| length | int |  |
| arrayLength | int |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isNullOrIndex(ValueLocation, Nullable&lt;Integer&gt;, IGenericList&lt;T&gt;) {#isnullorindex}

```java
public final <T> ValidationContext isNullOrIndex(ValueLocation parameterName, com.aspose.ms.System.Nullable<Integer> index, com.aspose.ms.System.Collections.Generic.IGenericList<T> array)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| index | Nullable<Integer> |  |
| array | IGenericList<T> |  |

**Returns:** <T> ValidationContext

### isNullOrMatrix(ValueLocation, Matrix4x4) {#isnullormatrix}

```java
public final ValidationContext isNullOrMatrix(ValueLocation pname, Matrix4x4 matrix)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| matrix | Matrix4x4 |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isNullOrMatrix(ValueLocation, Matrix4x4, boolean) {#isnullormatrix_1}

```java
public final ValidationContext isNullOrMatrix(ValueLocation pname, Matrix4x4 matrix, boolean mustInvert)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| matrix | Matrix4x4 |  |
| mustInvert | boolean |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isNullOrMatrix(ValueLocation, Matrix4x4, boolean, boolean) {#isnullormatrix_2}

```java
public final ValidationContext isNullOrMatrix(ValueLocation pname, Matrix4x4 matrix, boolean mustInvert, boolean mustDecompose)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| matrix | Matrix4x4 |  |
| mustInvert | boolean |  |
| mustDecompose | boolean |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isNullOrMatrix4x3(ValueLocation, Matrix4x4) {#isnullormatrix4x3}

```java
public final ValidationContext isNullOrMatrix4x3(ValueLocation pname, Matrix4x4 matrix)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| matrix | Matrix4x4 |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isNullOrMatrix4x3(ValueLocation, Matrix4x4, boolean) {#isnullormatrix4x3_1}

```java
public final ValidationContext isNullOrMatrix4x3(ValueLocation pname, Matrix4x4 matrix, boolean mustInvert)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| matrix | Matrix4x4 |  |
| mustInvert | boolean |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isNullOrMatrix4x3(ValueLocation, Matrix4x4, boolean, boolean) {#isnullormatrix4x3_2}

```java
public final ValidationContext isNullOrMatrix4x3(ValueLocation pname, Matrix4x4 matrix, boolean mustInvert, boolean mustDecompose)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| matrix | Matrix4x4 |  |
| mustInvert | boolean |  |
| mustDecompose | boolean |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isNullOrValidURI(ValueLocation, String, String...) {#isnullorvaliduri}

```java
public final ValidationContext isNullOrValidURI(ValueLocation parameterName, String gltfURI, String... validHeaders)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| gltfURI | String |  |
| validHeaders | String... |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isPosition(ValueLocation, Vector3) {#isposition}

```java
public final ValidationContext isPosition(ValueLocation pname, Vector3 position)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| position | Vector3 |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isRotation(ValueLocation, Quaternion) {#isrotation}

```java
public final ValidationContext isRotation(ValueLocation pname, Quaternion rotation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pname | ValueLocation |  |
| rotation | Quaternion |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isSetCollection(ValueLocation, IGenericEnumerable&lt;T&gt;) {#issetcollection}

```java
public final <T> ValidationContext isSetCollection(ValueLocation parameterName, com.aspose.ms.System.Collections.Generic.IGenericEnumerable<T> collection)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| collection | IGenericEnumerable<T> |  |

**Returns:** <T> ValidationContext

### isTrue(ValueLocation, boolean, String) {#istrue}

```java
public final ValidationContext isTrue(ValueLocation parameterName, boolean value, String msg)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | boolean |  |
| msg | String |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isTrue(ValueLocation, boolean, String, ExceptionSeverity) {#istrue_1}

```java
public final ValidationContext isTrue(ValueLocation parameterName, boolean value, String msg, ExceptionSeverity severity)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | boolean |  |
| msg | String |  |
| severity | ExceptionSeverity |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### isUndefined(ValueLocation, T) {#isundefined}

```java
public final <T> ValidationContext isUndefined(ValueLocation parameterName, T value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | T |  |

**Returns:** <T> ValidationContext

### isUndefined(ValueLocation, Nullable&lt;T&gt;) {#isundefined_1}

```java
public final <T> ValidationContext isUndefined(ValueLocation parameterName, com.aspose.ms.System.Nullable<T> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | Nullable<T> |  |

**Returns:** <T> ValidationContext

### isValidURI(ValueLocation, String, String...) {#isvaliduri}

```java
public final ValidationContext isValidURI(ValueLocation parameterName, String gltfURI, String... validHeaders)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| gltfURI | String |  |
| validHeaders | String... |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### mustBeNull(ValueLocation, Object) {#mustbenull}

```java
public final ValidationContext mustBeNull(ValueLocation parameterName, Object target)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| target | Object |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### nonNegative(ValueLocation, Nullable&lt;Integer&gt;) {#nonnegative}

```java
public final ValidationContext nonNegative(ValueLocation parameterName, com.aspose.ms.System.Nullable<Integer> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| value | Nullable<Integer> |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### notNull(ValueLocation, Object) {#notnull}

```java
public final ValidationContext notNull(ValueLocation parameterName, Object target)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parameterName | ValueLocation |  |
| target | Object |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### that(Action) {#that}

```java
public final ValidationContext that(com.aspose.delegates.Action action)
```

| Parameter | Type | Description |
| --- | --- | --- |
| action | Action |  |

**Returns:** [ValidationContext](../../com.aspose.cad.fileformats.glb.validation/validationcontext/)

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

* namespace [com.aspose.cad.fileformats.glb.validation](../../com.aspose.cad.fileformats.glb.validation/)
* assembly [Aspose.CAD](../../)

