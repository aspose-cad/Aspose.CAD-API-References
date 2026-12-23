---
title: "CurveBuilder Class"
linktitle: "CurveBuilder"
articleTitle: "CurveBuilder"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.animations.CurveBuilder class. Represents an editable curve of `T` elements. `T`: An element of the curve."
type: docs
weight: 30
url: "/java/com.aspose.cad.fileformats.glb.animations/curvebuilder/"
keywords: "CurveBuilder, com.aspose.cad.fileformats.glb.animations, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CurveBuilder class

Represents an editable curve of `T` elements.

`T`: An element of the curve.

```java
public abstract class CurveBuilder<T> implements ICurveSampler<T>, com.aspose.cad_internal.fileformats.glb.animations.IConvertibleCurve<T>
```

## Methods

| Name | Description |
| --- | --- |
| [clear](#clear)() |  |
| abstract [deepClone](#deepclone)() |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getKeys](#getkeys)() |  |
| [getMaxDegree](#getmaxdegree)() |  |
| abstract [getPoint](#getpoint)(float) | Samples the curve at a given `offset` |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeKey](#removekey)(float) |  |
| [setCurve](#setcurve)(ICurveSampler&lt;T&gt;) |  |
| [setIncomingTangent](#setincomingtangent)(float, T) | Sets the incoming tangent to an existing point. |
| [setOutgoingTangent](#setoutgoingtangent)(float, T) | Sets the outgoing tangent to an existing point. |
| [setPoint](#setpoint)(float, T) |  |
| [setPoint](#setpoint_1)(float, T, boolean) |  |
| [toLinearCurve](#tolinearcurve)() |  |
| [toSplineCurve](#tosplinecurve)() |  |
| [toStepCurve](#tostepcurve)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [withIncomingTangent](#withincomingtangent)(float, T) |  |
| [withIncomingTangent](#withincomingtangent_1)(float, float...) |  |
| [withOutgoingTangent](#withoutgoingtangent)(float, T) |  |
| [withOutgoingTangent](#withoutgoingtangent_1)(float, float...) |  |
| [withPoint](#withpoint)(float, T) |  |
| [withPoint](#withpoint_1)(float, T, boolean) |  |
| [withPoint](#withpoint_2)(float, float...) |  |

### clear() {#clear}

```java
public final void clear()
```

### deepClone() {#deepclone}

```java
public abstract CurveBuilder<T> deepClone()
```

**Returns:** [CurveBuilder](../../com.aspose.cad.fileformats.glb.animations/curvebuilder/)<T>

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

### getKeys() {#getkeys}

```java
public final float[] getKeys()
```

**Returns:** float[]

### getMaxDegree() {#getmaxdegree}

```java
public final int getMaxDegree()
```

**Returns:** int

### getPoint(float) {#getpoint}

Samples the curve at a given `offset`

```java
public abstract T getPoint(float offset)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | float | The curve offset to sample. |

**Returns:** A curve `T` point.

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

### removeKey(float) {#removekey}

```java
public final void removeKey(float offset)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | float |  |

### setCurve(ICurveSampler&lt;T&gt;) {#setcurve}

```java
public final void setCurve(ICurveSampler<T> curve)
```

| Parameter | Type | Description |
| --- | --- | --- |
| curve | ICurveSampler<T> |  |

### setIncomingTangent(float, T) {#setincomingtangent}

Sets the incoming tangent to an existing point.

```java
public final void setIncomingTangent(float offset, T tangent)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | float | The offset of the existing point. |
| tangent | T | The tangent value. |

### setOutgoingTangent(float, T) {#setoutgoingtangent}

Sets the outgoing tangent to an existing point.

```java
public final void setOutgoingTangent(float offset, T tangent)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | float | The offset of the existing point. |
| tangent | T | The tangent value. |

### setPoint(float, T) {#setpoint}

```java
public final void setPoint(float offset, T value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | float |  |
| value | T |  |

### setPoint(float, T, boolean) {#setpoint_1}

```java
public final void setPoint(float offset, T value, boolean isLinear)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | float |  |
| value | T |  |
| isLinear | boolean |  |

### toLinearCurve() {#tolinearcurve}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,T> toLinearCurve()
```

**Returns:** IGenericDictionary<Float, T>

### toSplineCurve() {#tosplinecurve}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,com.aspose.cad_internal.fileformats.glb.SplineCurveTuple<T>> toSplineCurve()
```

**Returns:** IGenericDictionary<Float, SplineCurveTuple<T>>

### toStepCurve() {#tostepcurve}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,T> toStepCurve()
```

**Returns:** IGenericDictionary<Float, T>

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

### withIncomingTangent(float, T) {#withincomingtangent}

```java
public final CurveBuilder<T> withIncomingTangent(float offset, T tangent)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | float |  |
| tangent | T |  |

**Returns:** [CurveBuilder](../../com.aspose.cad.fileformats.glb.animations/curvebuilder/)<T>

### withIncomingTangent(float, float...) {#withincomingtangent_1}

```java
public final CurveBuilder<T> withIncomingTangent(float offset, float... values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | float |  |
| values | float... |  |

**Returns:** [CurveBuilder](../../com.aspose.cad.fileformats.glb.animations/curvebuilder/)<T>

### withOutgoingTangent(float, T) {#withoutgoingtangent}

```java
public final CurveBuilder<T> withOutgoingTangent(float offset, T tangent)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | float |  |
| tangent | T |  |

**Returns:** [CurveBuilder](../../com.aspose.cad.fileformats.glb.animations/curvebuilder/)<T>

### withOutgoingTangent(float, float...) {#withoutgoingtangent_1}

```java
public final CurveBuilder<T> withOutgoingTangent(float offset, float... values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | float |  |
| values | float... |  |

**Returns:** [CurveBuilder](../../com.aspose.cad.fileformats.glb.animations/curvebuilder/)<T>

### withPoint(float, T) {#withpoint}

```java
public final CurveBuilder<T> withPoint(float offset, T value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | float |  |
| value | T |  |

**Returns:** [CurveBuilder](../../com.aspose.cad.fileformats.glb.animations/curvebuilder/)<T>

### withPoint(float, T, boolean) {#withpoint_1}

```java
public final CurveBuilder<T> withPoint(float offset, T value, boolean isLinear)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | float |  |
| value | T |  |
| isLinear | boolean |  |

**Returns:** [CurveBuilder](../../com.aspose.cad.fileformats.glb.animations/curvebuilder/)<T>

### withPoint(float, float...) {#withpoint_2}

```java
public final CurveBuilder<T> withPoint(float offset, float... values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | float |  |
| values | float... |  |

**Returns:** [CurveBuilder](../../com.aspose.cad.fileformats.glb.animations/curvebuilder/)<T>

### See Also

* interface [ICurveSampler](../icurvesampler/)
* namespace [com.aspose.cad.fileformats.glb.animations](../../com.aspose.cad.fileformats.glb.animations/)
* assembly [Aspose.CAD](../../)

