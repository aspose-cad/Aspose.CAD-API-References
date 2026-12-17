---
title: "Matrix4x4Factory Class"
linktitle: "Matrix4x4Factory"
articleTitle: "Matrix4x4Factory"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.transforms.Matrix4x4Factory class."
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.glb.transforms/matrix4x4factory/"
keywords: "Matrix4x4Factory, com.aspose.cad.fileformats.glb.transforms, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Matrix4x4Factory class



```java
public final class Matrix4x4Factory
```

## Constructors

| Name | Description |
| --- | --- |
| [Matrix4x4Factory](#constructor)() | Initializes a new instance of the Matrix4x4Factory class. |

## Methods

| Name | Description |
| --- | --- |
| static [createFrom](#createfrom)(Matrix4x4, Nullable&lt;Vector3&gt;, Nullable&lt;Quaternion&gt;, Nullable&lt;Vector3&gt;) | Evaluates a `Matrix4x4` transform based on the available parameters. |
| static [createFromRows](#createfromrows)(Vector3, Vector3, Vector3) |  |
| static [createFromRows](#createfromrows_1)(Vector3, Vector3, Vector3, Vector3) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| static [guardMatrix](#guardmatrix)(String, Matrix4x4, int) |  |
| static [guardMatrix](#guardmatrix_1)(String, Matrix4x4, int, float) |  |
| [hashCode](#hashcode)() |  |
| static [isValid](#isvalid)(Matrix4x4, int, float) |  |
| static [localToWorld](#localtoworld)(Matrix4x4, Matrix4x4) |  |
| static [normalizeMatrix](#normalizematrix)(Matrix4x4[]) | Normalizes the axis of the given matrix, to make it orthogonal. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| static [worldToLocal](#worldtolocal)(Matrix4x4, Matrix4x4) |  |

## Other Members

| Name | Description |
| --- | --- |
| class [MatrixCheck](../../com.aspose.cad.fileformats.glb.transforms/matrix4x4factory.matrixcheck) |  |

### Matrix4x4Factory() {#constructor}

Initializes a new instance of the Matrix4x4Factory class.

### createFrom(Matrix4x4, Nullable&lt;Vector3&gt;, Nullable&lt;Quaternion&gt;, Nullable&lt;Vector3&gt;) {#createfrom}

Evaluates a `Matrix4x4` transform based on the available parameters.

```java
public static Matrix4x4 createFrom(Matrix4x4 transform, com.aspose.ms.System.Nullable<Vector3> scale, com.aspose.ms.System.Nullable<Quaternion> rotation, com.aspose.ms.System.Nullable<Vector3> translation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| transform | Matrix4x4 | A `Matrix4x4` instance, or null. |
| scale | Nullable<Vector3> | A [`Vector3`](../../com.aspose.cad.math/vector3/) instance, or null. |
| rotation | Nullable<Quaternion> | A [`Quaternion`](../../com.aspose.cad.math/quaternion/) instance, or null. |
| translation | Nullable<Vector3> | A [`Vector3`](../../com.aspose.cad.math/vector3/) instance, or null. |

**Returns:** A `Matrix4x4` transform.

### createFromRows(Vector3, Vector3, Vector3) {#createfromrows}

```java
public static Matrix4x4 createFromRows(Vector3 rowX, Vector3 rowY, Vector3 rowZ)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowX | Vector3 |  |
| rowY | Vector3 |  |
| rowZ | Vector3 |  |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### createFromRows(Vector3, Vector3, Vector3, Vector3) {#createfromrows_1}

```java
public static Matrix4x4 createFromRows(Vector3 rowX, Vector3 rowY, Vector3 rowZ, Vector3 translation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rowX | Vector3 |  |
| rowY | Vector3 |  |
| rowZ | Vector3 |  |
| translation | Vector3 |  |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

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

### guardMatrix(String, Matrix4x4, int) {#guardmatrix}

```java
public static void guardMatrix(String argName, Matrix4x4 matrix, int check)
```

| Parameter | Type | Description |
| --- | --- | --- |
| argName | String |  |
| matrix | Matrix4x4 |  |
| check | int |  |

### guardMatrix(String, Matrix4x4, int, float) {#guardmatrix_1}

```java
public static void guardMatrix(String argName, Matrix4x4 matrix, int check, float tolerance)
```

| Parameter | Type | Description |
| --- | --- | --- |
| argName | String |  |
| matrix | Matrix4x4 |  |
| check | int |  |
| tolerance | float |  |

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isValid(Matrix4x4, int, float) {#isvalid}

```java
public static boolean isValid(Matrix4x4 matrix, int check, float tolerance)
```

| Parameter | Type | Description |
| --- | --- | --- |
| matrix | Matrix4x4 |  |
| check | int |  |
| tolerance | float |  |

**Returns:** boolean

### localToWorld(Matrix4x4, Matrix4x4) {#localtoworld}

```java
public static Matrix4x4 localToWorld(Matrix4x4 parentWorld, Matrix4x4 childLocal)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parentWorld | Matrix4x4 |  |
| childLocal | Matrix4x4 |  |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### normalizeMatrix(Matrix4x4[]) {#normalizematrix}

Normalizes the axis of the given matrix, to make it orthogonal.

```java
public static void normalizeMatrix(Matrix4x4[] xform)
```

| Parameter | Type | Description |
| --- | --- | --- |
| xform | Matrix4x4[] | The `Matrix4x4` to normalize. |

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

### worldToLocal(Matrix4x4, Matrix4x4) {#worldtolocal}

```java
public static Matrix4x4 worldToLocal(Matrix4x4 parentWorld, Matrix4x4 childWorld)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parentWorld | Matrix4x4 |  |
| childWorld | Matrix4x4 |  |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### See Also

* namespace [com.aspose.cad.fileformats.glb.transforms](../../com.aspose.cad.fileformats.glb.transforms/)
* assembly [Aspose.CAD](../../)

