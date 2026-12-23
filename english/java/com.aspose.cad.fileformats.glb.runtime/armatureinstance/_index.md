---
title: "ArmatureInstance Class"
linktitle: "ArmatureInstance"
articleTitle: "ArmatureInstance"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.runtime.ArmatureInstance class. Represents the transform states of a collection of bones."
type: docs
weight: 30
url: "/java/com.aspose.cad.fileformats.glb.runtime/armatureinstance/"
keywords: "ArmatureInstance, com.aspose.cad.fileformats.glb.runtime, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ArmatureInstance class

Represents the transform states of a collection of bones.

```java
public class ArmatureInstance
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAnimationTracks](#getanimationtracks)() | Returns the total number of animation tracks for this instance. |
| [getClass](#getclass)() |  |
| [getLogicalNodes](#getlogicalnodes)() | Returns a flattened collection of all the nodes of this armature. |
| [getVisualNodes](#getvisualnodes)() | Returns all the [`NodeInstance`](../nodeinstance/) roots used by this [`SceneInstance`](../sceneinstance/). |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAnimationFrame](#setanimationframe)(int, float) |  |
| [setAnimationFrame](#setanimationframe_1)(int, float, boolean) | Sets the bone transforms from an animation frame. |
| [setLocalMatrix](#setlocalmatrix)(String, Matrix4x4) | Sets the matrix of a bone. |
| [setModelMatrix](#setmodelmatrix)(String, Matrix4x4) | Sets the matrix of a bone. |
| [setPoseTransforms](#setposetransforms)() | Resets the bone transforms to their default positions. |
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

### getAnimationTracks() {#getanimationtracks}

Returns the total number of animation tracks for this instance.

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<AnimationTrackInfo> getAnimationTracks()
```

**Returns:** the total number of animation tracks for this instance.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getLogicalNodes() {#getlogicalnodes}

Returns a flattened collection of all the nodes of this armature.

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<NodeInstance> getLogicalNodes()
```

**Returns:** a flattened collection of all the nodes of this armature.

### getVisualNodes() {#getvisualnodes}

Returns all the [`NodeInstance`](../nodeinstance/) roots used by this [`SceneInstance`](../sceneinstance/).

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerable<NodeInstance> getVisualNodes()
```

**Returns:** all the [`NodeInstance`](../nodeinstance/) roots used by this [`SceneInstance`](../sceneinstance/).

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
public final void setAnimationFrame(int trackLogicalIndex, float time)
```

| Parameter | Type | Description |
| --- | --- | --- |
| trackLogicalIndex | int |  |
| time | float |  |

### setAnimationFrame(int, float, boolean) {#setanimationframe_1}

Sets the bone transforms from an animation frame.

```java
public final void setAnimationFrame(int trackLogicalIndex, float time, boolean looped)
```

| Parameter | Type | Description |
| --- | --- | --- |
| trackLogicalIndex | int | The animation track index. |
| time | float | The animation time frame. |
| looped | boolean | `true` to use the animation as a looped animation. |

### setLocalMatrix(String, Matrix4x4) {#setlocalmatrix}

Sets the matrix of a bone.

```java
public final void setLocalMatrix(String name, Matrix4x4 localMatrix)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of the node to be set. |
| localMatrix | Matrix4x4 | A matrix relative to its parent bone. |

### setModelMatrix(String, Matrix4x4) {#setmodelmatrix}

Sets the matrix of a bone.

```java
public final void setModelMatrix(String name, Matrix4x4 modelMatrix)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of the node to be set. |
| modelMatrix | Matrix4x4 | A matrix relative to the model. |

### setPoseTransforms() {#setposetransforms}

Resets the bone transforms to their default positions.

```java
public final void setPoseTransforms()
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

