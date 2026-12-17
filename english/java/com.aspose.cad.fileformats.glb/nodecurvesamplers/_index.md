---
title: "NodeCurveSamplers Class"
linktitle: "NodeCurveSamplers"
articleTitle: "NodeCurveSamplers"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.NodeCurveSamplers class. Represents an proxy to acccess the animation curves of a Node. Use Node.getCurveSamplers(Animation) f..."
type: docs
weight: 400
url: "/java/com.aspose.cad.fileformats.glb/nodecurvesamplers/"
keywords: "NodeCurveSamplers, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## NodeCurveSamplers class

Represents an proxy to acccess the animation curves of a [`Node`](../node/).
Use [`Node.getCurveSamplers([Animation](../animation/))`](../node/#getcurvesamplers) for access.

```java
public final class NodeCurveSamplers extends com.aspose.ms.lang.Struct<NodeCurveSamplers> implements com.aspose.ms.System.IEquatable<NodeCurveSamplers>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [NodeCurveSamplers](#constructor)() | Initializes a new instance of the NodeCurveSamplers class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(NodeCurveSamplers) |  |
| [clone](#clone)() |  |
| [equals](#equals)(Object) | `` |
| [equals](#equals_1)(NodeCurveSamplers) | `` |
| [getClass](#getclass)() |  |
| [getLocalTransform](#getlocaltransform)(float) |  |
| [getMorphingWeights](#getmorphingweights)(float) |  |
| [getSparseMorphingWeights](#getsparsemorphingweights)(float) |  |
| [hasMorphingCurves](#hasmorphingcurves)() | `true` if there's a morphing curve. |
| [hasTransformCurves](#hastransformcurves)() | `true` if any of `Scale`([`NodeCurveSamplers.getScale_internalized()`](./)), `Rotation`([`NodeCurveSamplers.getRotation_internalized()`](./)) or `Translation`([`NodeCurveSamplers.getTranslation_internalized()`](./)) is defined. |
| [hashCode](#hashcode)() | `` |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](#op_equality)(NodeCurveSamplers, NodeCurveSamplers) |  |
| static [op_Inequality](#op_inequality)(NodeCurveSamplers, NodeCurveSamplers) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| Animation |  |
| TargetNode |  |

### NodeCurveSamplers() {#constructor}

Initializes a new instance of the NodeCurveSamplers class.

### Clone() {#clone}

```java
public NodeCurveSamplers Clone()
```

**Returns:** [NodeCurveSamplers](../../com.aspose.cad.fileformats.glb/nodecurvesamplers/)

### CloneTo(NodeCurveSamplers) {#cloneto}

```java
public void CloneTo(NodeCurveSamplers that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | NodeCurveSamplers |  |

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### equals(Object) {#equals}

``

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### equals(NodeCurveSamplers) {#equals_1}

``

```java
public final boolean equals(NodeCurveSamplers other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | NodeCurveSamplers |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getLocalTransform(float) {#getlocaltransform}

```java
public final AffineTransform getLocalTransform(float time)
```

| Parameter | Type | Description |
| --- | --- | --- |
| time | float |  |

**Returns:** [AffineTransform](../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)

### getMorphingWeights(float) {#getmorphingweights}

```java
public final <TWeight> com.aspose.ms.System.Collections.Generic.IGenericList<Float> getMorphingWeights(float time)
```

| Parameter | Type | Description |
| --- | --- | --- |
| time | float |  |

**Returns:** IGenericList<Float>

### getSparseMorphingWeights(float) {#getsparsemorphingweights}

```java
public final SparseWeight8 getSparseMorphingWeights(float time)
```

| Parameter | Type | Description |
| --- | --- | --- |
| time | float |  |

**Returns:** [SparseWeight8](../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### hasMorphingCurves() {#hasmorphingcurves}

`true` if there's a morphing curve.

```java
public final boolean hasMorphingCurves()
```

**Returns:** boolean

### hasTransformCurves() {#hastransformcurves}

`true` if any of `Scale`([`NodeCurveSamplers.getScale_internalized()`](./)), `Rotation`([`NodeCurveSamplers.getRotation_internalized()`](./)) or `Translation`([`NodeCurveSamplers.getTranslation_internalized()`](./)) is defined.

```java
public final boolean hasTransformCurves()
```

**Returns:** boolean

### hashCode() {#hashcode}

``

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

### op_Equality(NodeCurveSamplers, NodeCurveSamplers) {#op_equality}

```java
public static boolean op_Equality(NodeCurveSamplers a, NodeCurveSamplers b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | NodeCurveSamplers |  |
| b | NodeCurveSamplers |  |

**Returns:** boolean

### op_Inequality(NodeCurveSamplers, NodeCurveSamplers) {#op_inequality}

```java
public static boolean op_Inequality(NodeCurveSamplers a, NodeCurveSamplers b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | NodeCurveSamplers |  |
| b | NodeCurveSamplers |  |

**Returns:** boolean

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

* namespace [com.aspose.cad.fileformats.glb](../../com.aspose.cad.fileformats.glb/)
* assembly [Aspose.CAD](../../)

