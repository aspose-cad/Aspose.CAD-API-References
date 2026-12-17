---
title: "CurveSampler Class"
linktitle: "CurveSampler"
articleTitle: "CurveSampler"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.animations.CurveSampler class. Utility class to create samplers from curve collections."
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.glb.animations/curvesampler/"
keywords: "CurveSampler, com.aspose.cad.fileformats.glb.animations, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CurveSampler class

Utility class to create samplers from curve collections.

```java
public final class CurveSampler
```

## Constructors

| Name | Description |
| --- | --- |
| [CurveSampler](#constructor)() | Initializes a new instance of the CurveSampler class. |

## Methods

| Name | Description |
| --- | --- |
| static [createTangent](#createtangent)(Vector3, Vector3) |  |
| static [createTangent](#createtangent_1)(Vector3, Vector3, float) |  |
| static [createTangent](#createtangent_2)(Quaternion, Quaternion) |  |
| static [createTangent](#createtangent_3)(Quaternion, Quaternion, float) |  |
| static [createTangent](#createtangent_4)(float[], float[]) |  |
| static [createTangent](#createtangent_5)(float[], float[], float) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| static [interpolateCubic](#interpolatecubic)(Vector3, Vector3, Vector3, Vector3, float) |  |
| static [interpolateCubic](#interpolatecubic_1)(Quaternion, Quaternion, Quaternion, Quaternion, float) |  |
| static [interpolateCubic](#interpolatecubic_2)(float[], float[], float[], float[], float) |  |
| static [interpolateCubic](#interpolatecubic_3)(ArraySegment&lt;Float&gt;, ArraySegment&lt;Float&gt;, ArraySegment&lt;Float&gt;, ArraySegment&lt;Float&gt;, float) |  |
| static [interpolateCubic](#interpolatecubic_4)(IGenericList&lt;Float&gt;, IGenericList&lt;Float&gt;, IGenericList&lt;Float&gt;, IGenericList&lt;Float&gt;, float) |  |
| static [interpolateLinear](#interpolatelinear)(float[], float[], float) |  |
| static [interpolateLinear](#interpolatelinear_1)(ArraySegment&lt;Float&gt;, ArraySegment&lt;Float&gt;, float) |  |
| static [interpolateLinear](#interpolatelinear_2)(IGenericList&lt;Float&gt;, IGenericList&lt;Float&gt;, float) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [subtract](#subtract)(float[], float[]) |  |
| static [subtract](#subtract_1)(ArraySegment&lt;Float&gt;, ArraySegment&lt;Float&gt;) |  |
| static [subtract](#subtract_2)(IGenericList&lt;Float&gt;, IGenericList&lt;Float&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CurveSampler() {#constructor}

Initializes a new instance of the CurveSampler class.

### createTangent(Vector3, Vector3) {#createtangent}

```java
public static Vector3 createTangent(Vector3 fromValue, Vector3 toValue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fromValue | Vector3 |  |
| toValue | Vector3 |  |

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### createTangent(Vector3, Vector3, float) {#createtangent_1}

```java
public static Vector3 createTangent(Vector3 fromValue, Vector3 toValue, float scale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fromValue | Vector3 |  |
| toValue | Vector3 |  |
| scale | float |  |

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### createTangent(Quaternion, Quaternion) {#createtangent_2}

```java
public static Quaternion createTangent(Quaternion fromValue, Quaternion toValue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fromValue | Quaternion |  |
| toValue | Quaternion |  |

**Returns:** [Quaternion](../../../com.aspose.cad.math/quaternion/)

### createTangent(Quaternion, Quaternion, float) {#createtangent_3}

```java
public static Quaternion createTangent(Quaternion fromValue, Quaternion toValue, float scale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fromValue | Quaternion |  |
| toValue | Quaternion |  |
| scale | float |  |

**Returns:** [Quaternion](../../../com.aspose.cad.math/quaternion/)

### createTangent(float[], float[]) {#createtangent_4}

```java
public static float[] createTangent(float[] fromValue, float[] toValue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fromValue | float[] |  |
| toValue | float[] |  |

**Returns:** float[]

### createTangent(float[], float[], float) {#createtangent_5}

```java
public static float[] createTangent(float[] fromValue, float[] toValue, float scale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fromValue | float[] |  |
| toValue | float[] |  |
| scale | float |  |

**Returns:** float[]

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

### interpolateCubic(Vector3, Vector3, Vector3, Vector3, float) {#interpolatecubic}

```java
public static Vector3 interpolateCubic(Vector3 start, Vector3 outgoingTangent, Vector3 end, Vector3 incomingTangent, float amount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| start | Vector3 |  |
| outgoingTangent | Vector3 |  |
| end | Vector3 |  |
| incomingTangent | Vector3 |  |
| amount | float |  |

**Returns:** [Vector3](../../../com.aspose.cad.math/vector3/)

### interpolateCubic(Quaternion, Quaternion, Quaternion, Quaternion, float) {#interpolatecubic_1}

```java
public static Quaternion interpolateCubic(Quaternion start, Quaternion outgoingTangent, Quaternion end, Quaternion incomingTangent, float amount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| start | Quaternion |  |
| outgoingTangent | Quaternion |  |
| end | Quaternion |  |
| incomingTangent | Quaternion |  |
| amount | float |  |

**Returns:** [Quaternion](../../../com.aspose.cad.math/quaternion/)

### interpolateCubic(float[], float[], float[], float[], float) {#interpolatecubic_2}

```java
public static float[] interpolateCubic(float[] start, float[] outgoingTangent, float[] end, float[] incomingTangent, float amount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| start | float[] |  |
| outgoingTangent | float[] |  |
| end | float[] |  |
| incomingTangent | float[] |  |
| amount | float |  |

**Returns:** float[]

### interpolateCubic(ArraySegment&lt;Float&gt;, ArraySegment&lt;Float&gt;, ArraySegment&lt;Float&gt;, ArraySegment&lt;Float&gt;, float) {#interpolatecubic_3}

```java
public static Float[] interpolateCubic(com.aspose.ms.System.ArraySegment<Float> start, com.aspose.ms.System.ArraySegment<Float> outgoingTangent, com.aspose.ms.System.ArraySegment<Float> end, com.aspose.ms.System.ArraySegment<Float> incomingTangent, float amount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| start | ArraySegment<Float> |  |
| outgoingTangent | ArraySegment<Float> |  |
| end | ArraySegment<Float> |  |
| incomingTangent | ArraySegment<Float> |  |
| amount | float |  |

**Returns:** Float[]

### interpolateCubic(IGenericList&lt;Float&gt;, IGenericList&lt;Float&gt;, IGenericList&lt;Float&gt;, IGenericList&lt;Float&gt;, float) {#interpolatecubic_4}

```java
public static float[] interpolateCubic(com.aspose.ms.System.Collections.Generic.IGenericList<Float> start, com.aspose.ms.System.Collections.Generic.IGenericList<Float> outgoingTangent, com.aspose.ms.System.Collections.Generic.IGenericList<Float> end, com.aspose.ms.System.Collections.Generic.IGenericList<Float> incomingTangent, float amount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| start | IGenericList<Float> |  |
| outgoingTangent | IGenericList<Float> |  |
| end | IGenericList<Float> |  |
| incomingTangent | IGenericList<Float> |  |
| amount | float |  |

**Returns:** float[]

### interpolateLinear(float[], float[], float) {#interpolatelinear}

```java
public static float[] interpolateLinear(float[] start, float[] end, float amount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| start | float[] |  |
| end | float[] |  |
| amount | float |  |

**Returns:** float[]

### interpolateLinear(ArraySegment&lt;Float&gt;, ArraySegment&lt;Float&gt;, float) {#interpolatelinear_1}

```java
public static Float[] interpolateLinear(com.aspose.ms.System.ArraySegment<Float> start, com.aspose.ms.System.ArraySegment<Float> end, float amount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| start | ArraySegment<Float> |  |
| end | ArraySegment<Float> |  |
| amount | float |  |

**Returns:** Float[]

### interpolateLinear(IGenericList&lt;Float&gt;, IGenericList&lt;Float&gt;, float) {#interpolatelinear_2}

```java
public static float[] interpolateLinear(com.aspose.ms.System.Collections.Generic.IGenericList<Float> start, com.aspose.ms.System.Collections.Generic.IGenericList<Float> end, float amount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| start | IGenericList<Float> |  |
| end | IGenericList<Float> |  |
| amount | float |  |

**Returns:** float[]

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### subtract(float[], float[]) {#subtract}

```java
public static float[] subtract(float[] left, float[] right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | float[] |  |
| right | float[] |  |

**Returns:** float[]

### subtract(ArraySegment&lt;Float&gt;, ArraySegment&lt;Float&gt;) {#subtract_1}

```java
public static Float[] subtract(com.aspose.ms.System.ArraySegment<Float> left, com.aspose.ms.System.ArraySegment<Float> right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | ArraySegment<Float> |  |
| right | ArraySegment<Float> |  |

**Returns:** Float[]

### subtract(IGenericList&lt;Float&gt;, IGenericList&lt;Float&gt;) {#subtract_2}

```java
public static float[] subtract(com.aspose.ms.System.Collections.Generic.IGenericList<Float> left, com.aspose.ms.System.Collections.Generic.IGenericList<Float> right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | IGenericList<Float> |  |
| right | IGenericList<Float> |  |

**Returns:** float[]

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

* namespace [com.aspose.cad.fileformats.glb.animations](../../com.aspose.cad.fileformats.glb.animations/)
* assembly [Aspose.CAD](../../)

