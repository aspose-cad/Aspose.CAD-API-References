---
title: "RigidTransformer Class"
linktitle: "RigidTransformer"
articleTitle: "RigidTransformer"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.scenes.RigidTransformer class. Represents the transform of a `InstanceBuilder.Content`(InstanceBuilder.getContent()/InstanceBu..."
type: docs
weight: 140
url: "/java/com.aspose.cad.fileformats.glb.scenes/rigidtransformer/"
keywords: "RigidTransformer, com.aspose.cad.fileformats.glb.scenes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## RigidTransformer class

Represents the transform of a `InstanceBuilder.Content`([`InstanceBuilder.getContent()`](../instancebuilder/#getcontent)/[`InstanceBuilder.setContent([ContentTransformer](../contenttransformer/))`](../instancebuilder/#setcontent)).`
`
Applies the transform of a single [`NodeBuilder`](../nodebuilder/) to the underlaying content.

```java
public class RigidTransformer extends ContentTransformer implements com.aspose.cad_internal.fileformats.glb.scenes.Schema2SceneBuilder.IOperator<Scene>
```

## Methods

| Name | Description |
| --- | --- |
| [applyTo](#applyto)(Scene, Schema2SceneBuilder) |  |
| [deepClone](#deepclone)(DeepCloneContext) |  |
| [equals](#equals)(Object) |  |
| [getArmatureRoot](#getarmatureroot)() | If this [`ContentTransformer`](../contenttransformer/) uses a [`NodeBuilder`](../nodebuilder/) armature, it returns the root of the armature. |
| [getCameraAsset](../../com.aspose.cad.fileformats.glb.scenes/contenttransformer/#getcameraasset)() | It this [`ContentTransformer`](../contenttransformer/) contains a [`CameraBuilder`](../camerabuilder/) |
| [getClass](#getclass)() |  |
| [getExtras](#getextras)() | `` |
| [getLightAsset](../../com.aspose.cad.fileformats.glb.scenes/contenttransformer/#getlightasset)() | It this [`ContentTransformer`](../contenttransformer/) contains a [`LightBuilder`](../lightbuilder/) |
| [getMorphings](../../com.aspose.cad.fileformats.glb.scenes/contenttransformer/#getmorphings)() |  |
| [getName](#getname)() | `` |
| [getPoseWorldMatrix](#getposeworldmatrix)() |  |
| [getTransform](#gettransform)() |  |
| [hasRenderableContent](../../com.aspose.cad.fileformats.glb.scenes/contenttransformer/#hasrenderablecontent)() | Gets a value indicating whether `Content`([`ContentTransformer.getContent_internalized()`](../contenttransformer/)) implements `IRenderableContent` |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setExtras](#setextras)(JsonContent) | `` |
| [setName](#setname)(String) | `` |
| [setTransform](#settransform)(NodeBuilder) |  |
| [toString](#tostring)() |  |
| [useMorphing](../../com.aspose.cad.fileformats.glb.scenes/contenttransformer/#usemorphing)() |  |
| [useMorphing](../../com.aspose.cad.fileformats.glb.scenes/contenttransformer/#usemorphing)(String) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### applyTo(Scene, Schema2SceneBuilder) {#applyto}

```java
public final void applyTo(Scene dstScene, com.aspose.cad_internal.fileformats.glb.scenes.Schema2SceneBuilder context)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dstScene | Scene |  |
| context | Schema2SceneBuilder |  |

### deepClone(DeepCloneContext) {#deepclone}

```java
public ContentTransformer deepClone(ContentTransformer.DeepCloneContext args)
```

| Parameter | Type | Description |
| --- | --- | --- |
| args | DeepCloneContext |  |

**Returns:** [ContentTransformer](../../com.aspose.cad.fileformats.glb.scenes/contenttransformer/)

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getArmatureRoot() {#getarmatureroot}

If this [`ContentTransformer`](../contenttransformer/) uses a [`NodeBuilder`](../nodebuilder/) armature, it returns the root of the armature.

```java
public NodeBuilder getArmatureRoot()
```

**Returns:** A [`NodeBuilder`](../nodebuilder/) instance, or NULL.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getExtras() {#getextras}

``

```java
public JsonContent getExtras()
```

**Returns:** .

### getName() {#getname}

``

```java
public String getName()
```

**Returns:** .

### getPoseWorldMatrix() {#getposeworldmatrix}

```java
public Matrix4x4 getPoseWorldMatrix()
```

**Returns:** [Matrix4x4](../../com.aspose.cad.math/matrix4x4/)

### getTransform() {#gettransform}

```java
public final NodeBuilder getTransform()
```

**Returns:** [NodeBuilder](../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)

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

### setExtras(JsonContent) {#setextras}

``

```java
public void setExtras(JsonContent value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | JsonContent | . |

### setName(String) {#setname}

``

```java
public void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | . |

### setTransform(NodeBuilder) {#settransform}

```java
public final void setTransform(NodeBuilder value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | NodeBuilder |  |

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

* class [ContentTransformer](../contenttransformer/)
* namespace [com.aspose.cad.fileformats.glb.scenes](../../com.aspose.cad.fileformats.glb.scenes/)
* assembly [Aspose.CAD](../../)

