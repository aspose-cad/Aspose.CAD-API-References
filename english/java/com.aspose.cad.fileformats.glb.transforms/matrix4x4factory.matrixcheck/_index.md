---
title: "Matrix4x4Factory.MatrixCheck Class"
linktitle: "Matrix4x4Factory.MatrixCheck"
articleTitle: "Matrix4x4Factory.MatrixCheck"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.transforms.Matrix4x4Factory.MatrixCheck class."
type: docs
weight: 50
url: "/java/com.aspose.cad.fileformats.glb.transforms/matrix4x4factory.matrixcheck/"
keywords: "Matrix4x4Factory.MatrixCheck, com.aspose.cad.fileformats.glb.transforms, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Matrix4x4Factory.MatrixCheck class



```java
public static final class Matrix4x4Factory.MatrixCheck extends com.aspose.ms.System.Enum
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static Decomposable | The matrix must be decomposable as in `Matrix4x4.Decompose(Matrix4x4, out Vector3, out Quaternion, out Vector3)`. |
| static Finite | All members of the matrix must be finite numbers. |
| static Identity | The matrix must be the identity matrix. |
| static IdentityColumn4 | The forth column of the matrix must be defined with EXACT values: [0,0,0,1]. |
| static InverseBindMatrix | Since an inverse bind matrix is built from the inverse of a WorldMatrix, the same rules apply. |
| static Invertible | The matrix must be invertible as in `Matrix4x4.Invert(Matrix4x4, out Matrix4x4)`. |
| static LocalTransform | A local matrix must be invertible and decomposable to Scale-Rotation-Translation. |
| static NonZero | the matrix must not be all zeros. |
| static None |  |
| static PositiveDeterminant | The matrix must have a positive determinant. |
| static WorldTransform | A world matrix can be built from a concatenation of local tranforms.` ` Which means it can be a squeezed matrix, and not decomposable. |

### equals(Object) {#equals}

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

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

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

* class [Matrix4x4Factory](../matrix4x4factory/)
* namespace [com.aspose.cad.fileformats.glb.transforms](../../com.aspose.cad.fileformats.glb.transforms/)
* assembly [Aspose.CAD](../../)

