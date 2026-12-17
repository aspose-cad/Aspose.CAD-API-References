---
title: "NodeInstance Class"
linktitle: "NodeInstance"
articleTitle: "NodeInstance"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.runtime.NodeInstance class. Defines a node of a scene graph in SceneInstance"
type: docs
weight: 70
url: "/java/com.aspose.cad.fileformats.glb.runtime/nodeinstance/"
keywords: "NodeInstance, com.aspose.cad.fileformats.glb.runtime, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## NodeInstance class

Defines a node of a scene graph in [`SceneInstance`](../sceneinstance/)

```java
public final class NodeInstance
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getExtras](#getextras)() |  |
| [getLocalMatrix](#getlocalmatrix)() | Returns the transform matrix of this node in Local Space. |
| [getModelMatrix](#getmodelmatrix)() | Returns the transform matrix of this node in Model Space. |
| [getMorphWeights](#getmorphweights)() |  |
| [getName](#getname)() |  |
| [getVisualParent](#getvisualparent)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAnimationFrame](#setanimationframe)(int, float) |  |
| [setAnimationFrame](#setanimationframe_1)(int[], float[], float[]) |  |
| [setLocalMatrix](#setlocalmatrix)(Matrix4x4) | Sets the transform matrix of this node in Local Space. |
| [setModelMatrix](#setmodelmatrix)(Matrix4x4) | Sets the transform matrix of this node in Model Space. |
| [setMorphWeights](#setmorphweights)(SparseWeight8) |  |
| [setPoseTransform](#setposetransform)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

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

### getExtras() {#getextras}

```java
public Object getExtras()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### getLocalMatrix() {#getlocalmatrix}

Returns the transform matrix of this node in Local Space.

```java
public Matrix4x4 getLocalMatrix()
```

**Returns:** the transform matrix of this node in Local Space.

### getModelMatrix() {#getmodelmatrix}

Returns the transform matrix of this node in Model Space.

```java
public Matrix4x4 getModelMatrix()
```

**Returns:** the transform matrix of this node in Model Space.

### getMorphWeights() {#getmorphweights}

```java
public SparseWeight8 getMorphWeights()
```

**Returns:** [SparseWeight8](../../../com.aspose.cad.fileformats.glb.transforms/sparseweight8/)

### getName() {#getname}

```java
public String getName()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getVisualParent() {#getvisualparent}

```java
public NodeInstance getVisualParent()
```

**Returns:** [NodeInstance](../../../com.aspose.cad.fileformats.glb.runtime/nodeinstance/)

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

### setAnimationFrame(int, float) {#setanimationframe}

```java
public void setAnimationFrame(int trackLogicalIndex, float time)
```

| Parameter | Type | Description |
| --- | --- | --- |
| trackLogicalIndex | int |  |
| time | float |  |

### setAnimationFrame(int[], float[], float[]) {#setanimationframe_1}

```java
public void setAnimationFrame(int[] track, float[] time, float[] weight)
```

| Parameter | Type | Description |
| --- | --- | --- |
| track | int[] |  |
| time | float[] |  |
| weight | float[] |  |

### setLocalMatrix(Matrix4x4) {#setlocalmatrix}

Sets the transform matrix of this node in Local Space.

```java
public void setLocalMatrix(Matrix4x4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Matrix4x4 | the transform matrix of this node in Local Space. |

### setModelMatrix(Matrix4x4) {#setmodelmatrix}

Sets the transform matrix of this node in Model Space.

```java
public void setModelMatrix(Matrix4x4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Matrix4x4 | the transform matrix of this node in Model Space. |

### setMorphWeights(SparseWeight8) {#setmorphweights}

```java
public void setMorphWeights(SparseWeight8 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | SparseWeight8 |  |

### setPoseTransform() {#setposetransform}

```java
public void setPoseTransform()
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

* namespace [com.aspose.cad.fileformats.glb.runtime](../../com.aspose.cad.fileformats.glb.runtime/)
* assembly [Aspose.CAD](../../)

