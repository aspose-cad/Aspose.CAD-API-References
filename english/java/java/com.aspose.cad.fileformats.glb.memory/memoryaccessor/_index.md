---
title: "MemoryAccessor Class"
linktitle: "MemoryAccessor"
articleTitle: "MemoryAccessor"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.memory.MemoryAccessor class. Wraps a `com.aspose.ms.System.ArraySegment` decoding it and exposing its content as arrays of dif..."
type: docs
weight: 90
url: "/java/com.aspose.cad.fileformats.glb.memory/memoryaccessor/"
keywords: "MemoryAccessor, com.aspose.cad.fileformats.glb.memory, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## MemoryAccessor class

Wraps a `com.aspose.ms.System.ArraySegment` decoding it and exposing its content as arrays of different types.

```java
public final class MemoryAccessor
```

## Constructors

| Name | Description |
| --- | --- |
| [MemoryAccessor](#constructor)(ArraySegment&lt;Byte&gt;, MemoryAccessInfo) | Initializes a new instance of the MemoryAccessor class. |
| [MemoryAccessor](#constructor_1)(MemoryAccessInfo) | Initializes a new instance of the MemoryAccessor class. |

## Methods

| Name | Description |
| --- | --- |
| [asMatrix2x2Array](#asmatrix2x2array)() |  |
| [asMatrix3x3Array](#asmatrix3x3array)() |  |
| [asMatrix4x4Array](#asmatrix4x4array)() |  |
| [asMultiArray](#asmultiarray)(int) |  |
| [asQuaternionArray](#asquaternionarray)() |  |
| [asVector2Array](#asvector2array)() |  |
| [asVector3Array](#asvector3array)() |  |
| [asVector4Array](#asvector4array)() |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getData](#getdata)() |  |
| [getItemsAsRawBytes](#getitemsasrawbytes)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [sanitizeWeightsSum](#sanitizeweightssum)(MemoryAccessor, MemoryAccessor) |  |
| [toString](#tostring)() |  |
| static [verifyAccessorBounds](#verifyaccessorbounds)(MemoryAccessor, IGenericList&lt;Double&gt;, IGenericList&lt;Double&gt;) |  |
| static [verifyVertexIndices](#verifyvertexindices)(MemoryAccessor, long) |  |
| static [verifyWeightsSum](#verifyweightssum)(MemoryAccessor, MemoryAccessor) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### MemoryAccessor(ArraySegment&lt;Byte&gt;, MemoryAccessInfo) {#constructor}

Initializes a new instance of the MemoryAccessor class.

| Parameter | Type | Description |
| --- | --- | --- |
| data | ArraySegment<Byte> |  |
| info | MemoryAccessInfo |  |

### MemoryAccessor(MemoryAccessInfo) {#constructor_1}

Initializes a new instance of the MemoryAccessor class.

| Parameter | Type | Description |
| --- | --- | --- |
| info | MemoryAccessInfo |  |

### asMatrix2x2Array() {#asmatrix2x2array}

```java
public Matrix2x2Array asMatrix2x2Array()
```

**Returns:** [Matrix2x2Array](../../../com.aspose.cad.fileformats.glb.memory/matrix2x2array/)

### asMatrix3x3Array() {#asmatrix3x3array}

```java
public Matrix3x3Array asMatrix3x3Array()
```

**Returns:** [Matrix3x3Array](../../../com.aspose.cad.fileformats.glb.memory/matrix3x3array/)

### asMatrix4x4Array() {#asmatrix4x4array}

```java
public Matrix4x4Array asMatrix4x4Array()
```

**Returns:** [Matrix4x4Array](../../../com.aspose.cad.fileformats.glb.memory/matrix4x4array/)

### asMultiArray(int) {#asmultiarray}

```java
public MultiArray asMultiArray(int dimensions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dimensions | int |  |

**Returns:** [MultiArray](../../../com.aspose.cad.fileformats.glb.memory/multiarray/)

### asQuaternionArray() {#asquaternionarray}

```java
public QuaternionArray asQuaternionArray()
```

**Returns:** [QuaternionArray](../../../com.aspose.cad.fileformats.glb.memory/quaternionarray/)

### asVector2Array() {#asvector2array}

```java
public Vector2Array asVector2Array()
```

**Returns:** [Vector2Array](../../../com.aspose.cad.fileformats.glb.memory/vector2array/)

### asVector3Array() {#asvector3array}

```java
public Vector3Array asVector3Array()
```

**Returns:** [Vector3Array](../../../com.aspose.cad.fileformats.glb.memory/vector3array/)

### asVector4Array() {#asvector4array}

```java
public Vector4Array asVector4Array()
```

**Returns:** [Vector4Array](../../../com.aspose.cad.fileformats.glb.memory/vector4array/)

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

### getData() {#getdata}

```java
public com.aspose.ms.System.ArraySegment<Byte> getData()
```

**Returns:** ArraySegment<Byte>

### getItemsAsRawBytes() {#getitemsasrawbytes}

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.ms.System.ArraySegment<Byte>> getItemsAsRawBytes()
```

**Returns:** IGenericEnumerable<ArraySegment<Byte>>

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

### sanitizeWeightsSum(MemoryAccessor, MemoryAccessor) {#sanitizeweightssum}

```java
public static void sanitizeWeightsSum(MemoryAccessor weights0, MemoryAccessor weights1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| weights0 | MemoryAccessor |  |
| weights1 | MemoryAccessor |  |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### verifyAccessorBounds(MemoryAccessor, IGenericList&lt;Double&gt;, IGenericList&lt;Double&gt;) {#verifyaccessorbounds}

```java
public static void verifyAccessorBounds(MemoryAccessor memory, com.aspose.ms.System.Collections.Generic.IGenericList<Double> min, com.aspose.ms.System.Collections.Generic.IGenericList<Double> max)
```

| Parameter | Type | Description |
| --- | --- | --- |
| memory | MemoryAccessor |  |
| min | IGenericList<Double> |  |
| max | IGenericList<Double> |  |

### verifyVertexIndices(MemoryAccessor, long) {#verifyvertexindices}

```java
public static void verifyVertexIndices(MemoryAccessor memory, long vertexCount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| memory | MemoryAccessor |  |
| vertexCount | long |  |

### verifyWeightsSum(MemoryAccessor, MemoryAccessor) {#verifyweightssum}

```java
public static void verifyWeightsSum(MemoryAccessor weights0, MemoryAccessor weights1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| weights0 | MemoryAccessor |  |
| weights1 | MemoryAccessor |  |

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

* namespace [com.aspose.cad.fileformats.glb.memory](../../com.aspose.cad.fileformats.glb.memory/)
* assembly [Aspose.CAD](../../)

