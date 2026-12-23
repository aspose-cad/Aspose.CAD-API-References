---
title: "SparseWeight8 Class"
linktitle: "SparseWeight8"
articleTitle: "SparseWeight8"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.transforms.SparseWeight8 class. Represents a sparse collection of non zero weight values, with a maximum of 8 weights. SparseW..."
type: docs
weight: 70
url: "/java/com.aspose.cad.fileformats.glb.transforms/sparseweight8/"
keywords: "SparseWeight8, com.aspose.cad.fileformats.glb.transforms, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## SparseWeight8 class

Represents a sparse collection of non zero weight values, with a maximum of 8 weights.

[`SparseWeight8`](../sparseweight8/) is being used in two different contexts:`
`

-
-

Constructors are designed so weightless values are not taken into account,`
`
and duplicated indices are merged, so indices are expected to be unique.

Use static Create* methods to construct instances of [`SparseWeight8`](../sparseweight8/).

```java
public final class SparseWeight8 extends com.aspose.ms.lang.Struct<SparseWeight8> implements com.aspose.ms.System.IEquatable<SparseWeight8>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [SparseWeight8](#constructor)() | Initializes a new instance of the SparseWeight8 class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(SparseWeight8) |  |
| [_GetPairs](#_getpairs)() |  |
| static [add](#add)(SparseWeight8, SparseWeight8) |  |
| static [blend](#blend)(SparseWeight8[], float[]) |  |
| [clone](#clone)() |  |
| [copyTo](#copyto)(IndexWeight[]) |  |
| static [create](#create)(float...) |  |
| static [create](#create_1)(IGenericEnumerable&lt;Float&gt;) |  |
| static [create](#create_2)(IndexWeight...) |  |
| static [create](#create_3)(Vector4, Vector4) |  |
| static [create](#create_4)(Vector4, Vector4, Vector4, Vector4) |  |
| static [createUnchecked](#createunchecked)(Vector4, Vector4, Vector4, Vector4) |  |
| [equals](#equals)(Object) | `` |
| [equals](#equals_1)(SparseWeight8) | `` |
| [expand](#expand)(int) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() |  |
| [getMaxIndex](#getmaxindex)() |  |
| [getNormalized](#getnormalized)() |  |
| [getTrimmed](#gettrimmed)(int) |  |
| [getWeightSum](#getweightsum)() |  |
| [get_Item](#get_item)(int) |  |
| [hashCode](#hashcode)() | `` |
| [insertTo](#insertto)(IndexWeight&gt;) |  |
| static [interpolateCubic](#interpolatecubic)(SparseWeight8, SparseWeight8, SparseWeight8, SparseWeight8, float) |  |
| static [interpolateLinear](#interpolatelinear)(SparseWeight8, SparseWeight8, float) |  |
| [isWeightless](#isweightless)() | Returns a value indicating whether all the weights in this `SparseWeight8` are zero. |
| static [multiply](#multiply)(SparseWeight8, SparseWeight8) |  |
| static [multiply](#multiply_1)(SparseWeight8, float) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](#op_equality)(SparseWeight8, SparseWeight8) |  |
| static [op_Inequality](#op_inequality)(SparseWeight8, SparseWeight8) |  |
| static [orderedByIndex](#orderedbyindex)(SparseWeight8) |  |
| static [orderedByWeight](#orderedbyweight)(SparseWeight8) |  |
| static [subtract](#subtract)(SparseWeight8, SparseWeight8) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| Index0 |  |
| Index1 |  |
| Index2 |  |
| Index3 |  |
| Index4 |  |
| Index5 |  |
| Index6 |  |
| Index7 |  |
| Weight0 |  |
| Weight1 |  |
| Weight2 |  |
| Weight3 |  |
| Weight4 |  |
| Weight5 |  |
| Weight6 |  |
| Weight7 |  |

### SparseWeight8() {#constructor}

Initializes a new instance of the SparseWeight8 class.

### Clone() {#clone}

```java
public SparseWeight8 Clone()
```

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### CloneTo(SparseWeight8) {#cloneto}

```java
public void CloneTo(SparseWeight8 that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | SparseWeight8 |  |

### _GetPairs() {#_getpairs}

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.cad_internal.fileformats.glb.transforms.IndexWeight> _GetPairs()
```

**Returns:** IGenericEnumerable<IndexWeight>

### add(SparseWeight8, SparseWeight8) {#add}

```java
public static SparseWeight8 add(SparseWeight8 left, SparseWeight8 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | SparseWeight8 |  |
| right | SparseWeight8 |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### blend(SparseWeight8[], float[]) {#blend}

```java
public static SparseWeight8 blend(SparseWeight8[] values, float[] weights)
```

| Parameter | Type | Description |
| --- | --- | --- |
| values | SparseWeight8[] |  |
| weights | float[] |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### copyTo(IndexWeight[]) {#copyto}

```java
public void copyTo(com.aspose.cad_internal.fileformats.glb.transforms.IndexWeight[] destination)
```

| Parameter | Type | Description |
| --- | --- | --- |
| destination | IndexWeight[] |  |

### create(float...) {#create}

```java
public static SparseWeight8 create(float... weights)
```

| Parameter | Type | Description |
| --- | --- | --- |
| weights | float... |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### create(IGenericEnumerable&lt;Float&gt;) {#create_1}

```java
public static SparseWeight8 create(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Float> weights)
```

| Parameter | Type | Description |
| --- | --- | --- |
| weights | IGenericEnumerable<Float> |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### create(IndexWeight...) {#create_2}

```java
public static SparseWeight8 create(com.aspose.cad_internal.fileformats.glb.transforms.IndexWeight... indexedWeights)
```

| Parameter | Type | Description |
| --- | --- | --- |
| indexedWeights | IndexWeight... |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### create(Vector4, Vector4) {#create_3}

```java
public static SparseWeight8 create(Vector4 indices, Vector4 weights)
```

| Parameter | Type | Description |
| --- | --- | --- |
| indices | Vector4 |  |
| weights | Vector4 |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### create(Vector4, Vector4, Vector4, Vector4) {#create_4}

```java
public static SparseWeight8 create(Vector4 indices0, Vector4 indices1, Vector4 weights0, Vector4 weights1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| indices0 | Vector4 |  |
| indices1 | Vector4 |  |
| weights0 | Vector4 |  |
| weights1 | Vector4 |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### createUnchecked(Vector4, Vector4, Vector4, Vector4) {#createunchecked}

```java
public static SparseWeight8 createUnchecked(Vector4 indices0, Vector4 indices1, Vector4 weights0, Vector4 weights1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| indices0 | Vector4 |  |
| indices1 | Vector4 |  |
| weights0 | Vector4 |  |
| weights1 | Vector4 |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### equals(Object) {#equals}

``

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### equals(SparseWeight8) {#equals_1}

``

```java
public final boolean equals(SparseWeight8 other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | SparseWeight8 |  |

**Returns:** boolean

### expand(int) {#expand}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Float> expand(int count)
```

| Parameter | Type | Description |
| --- | --- | --- |
| count | int |  |

**Returns:** IGenericEnumerable<Float>

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCount() {#getcount}

```java
public final int getCount()
```

**Returns:** int

### getMaxIndex() {#getmaxindex}

```java
public final int getMaxIndex()
```

**Returns:** int

### getNormalized() {#getnormalized}

```java
public final SparseWeight8 getNormalized()
```

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### getTrimmed(int) {#gettrimmed}

```java
public final SparseWeight8 getTrimmed(int maxWeights)
```

| Parameter | Type | Description |
| --- | --- | --- |
| maxWeights | int |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### getWeightSum() {#getweightsum}

```java
public final float getWeightSum()
```

**Returns:** float

### get_Item(int) {#get_item}

```java
public final float get_Item(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** float

### hashCode() {#hashcode}

``

```java
public int hashCode()
```

**Returns:** int

### insertTo(IndexWeight&gt;) {#insertto}

```java
public int insertTo(com.aspose.ms.System.ArraySegment<com.aspose.cad_internal.fileformats.glb.transforms.IndexWeight> destination)
```

| Parameter | Type | Description |
| --- | --- | --- |
| destination | IndexWeight> |  |

**Returns:** int

### interpolateCubic(SparseWeight8, SparseWeight8, SparseWeight8, SparseWeight8, float) {#interpolatecubic}

```java
public static SparseWeight8 interpolateCubic(SparseWeight8 start, SparseWeight8 outgoingTangent, SparseWeight8 end, SparseWeight8 incomingTangent, float amount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| start | SparseWeight8 |  |
| outgoingTangent | SparseWeight8 |  |
| end | SparseWeight8 |  |
| incomingTangent | SparseWeight8 |  |
| amount | float |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### interpolateLinear(SparseWeight8, SparseWeight8, float) {#interpolatelinear}

```java
public static SparseWeight8 interpolateLinear(SparseWeight8 left, SparseWeight8 right, float amount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | SparseWeight8 |  |
| right | SparseWeight8 |  |
| amount | float |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### isWeightless() {#isweightless}

Returns a value indicating whether all the weights in this [`SparseWeight8`](../sparseweight8/) are zero.

```java
public final boolean isWeightless()
```

**Returns:** a value indicating whether all the weights in this [`SparseWeight8`](../sparseweight8/) are zero.

### multiply(SparseWeight8, SparseWeight8) {#multiply}

```java
public static SparseWeight8 multiply(SparseWeight8 left, SparseWeight8 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | SparseWeight8 |  |
| right | SparseWeight8 |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### multiply(SparseWeight8, float) {#multiply_1}

```java
public static SparseWeight8 multiply(SparseWeight8 left, float right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | SparseWeight8 |  |
| right | float |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Equality(SparseWeight8, SparseWeight8) {#op_equality}

```java
public static boolean op_Equality(SparseWeight8 left, SparseWeight8 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | SparseWeight8 |  |
| right | SparseWeight8 |  |

**Returns:** boolean

### op_Inequality(SparseWeight8, SparseWeight8) {#op_inequality}

```java
public static boolean op_Inequality(SparseWeight8 left, SparseWeight8 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | SparseWeight8 |  |
| right | SparseWeight8 |  |

**Returns:** boolean

### orderedByIndex(SparseWeight8) {#orderedbyindex}

```java
public static SparseWeight8 orderedByIndex(SparseWeight8 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | SparseWeight8 |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### orderedByWeight(SparseWeight8) {#orderedbyweight}

```java
public static SparseWeight8 orderedByWeight(SparseWeight8 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | SparseWeight8 |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### subtract(SparseWeight8, SparseWeight8) {#subtract}

```java
public static SparseWeight8 subtract(SparseWeight8 left, SparseWeight8 right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | SparseWeight8 |  |
| right | SparseWeight8 |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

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

* namespace [com.aspose.cad.fileformats.glb.transforms](../../com.aspose.cad.fileformats.glb.transforms/)
* assembly [Aspose.CAD](../../)

