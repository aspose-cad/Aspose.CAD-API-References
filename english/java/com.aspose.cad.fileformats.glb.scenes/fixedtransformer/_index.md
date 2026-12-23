---
title: "FixedTransformer Class"
linktitle: "FixedTransformer"
articleTitle: "FixedTransformer"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.scenes.FixedTransformer class. Represents the transform of a `InstanceBuilder.Content`(InstanceBuilder.getContent()/InstanceBu..."
type: docs
weight: 70
url: "/java/com.aspose.cad.fileformats.glb.scenes/fixedtransformer/"
keywords: "FixedTransformer, com.aspose.cad.fileformats.glb.scenes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## FixedTransformer class

Represents the transform of a `InstanceBuilder.Content`([`InstanceBuilder.getContent()`](../instancebuilder/#getcontent)/[`InstanceBuilder.setContent([ContentTransformer](../contenttransformer/))`](../instancebuilder/#setcontent)).`
`
Applies a fixed `Matrix4x4` transform to the underlaying content.

```java
public class FixedTransformer extends ContentTransformer
```

## Methods

| Name | Description |
| --- | --- |
| [deepClone](#deepclone)(DeepCloneContext) |  |
| [equals](#equals)(Object) |  |
| [getArmatureRoot](#getarmatureroot)() | If this [`ContentTransformer`](../contenttransformer/) uses a [`NodeBuilder`](../nodebuilder/) armature, it returns the root of the armature. |
| [getCameraAsset](../../com.aspose.cad.fileformats.glb.scenes/contenttransformer/#getcameraasset)() | It this [`ContentTransformer`](../contenttransformer/) contains a [`CameraBuilder`](../camerabuilder/) |
| [getChildTransform](#getchildtransform)() |  |
| [getClass](#getclass)() |  |
| [getExtras](#getextras)() | `` |
| [getLightAsset](../../com.aspose.cad.fileformats.glb.scenes/contenttransformer/#getlightasset)() | It this [`ContentTransformer`](../contenttransformer/) contains a [`LightBuilder`](../lightbuilder/) |
| [getMorphings](../../com.aspose.cad.fileformats.glb.scenes/contenttransformer/#getmorphings)() |  |
| [getName](#getname)() | `` |
| [getParentNode](#getparentnode)() |  |
| [getPoseWorldMatrix](#getposeworldmatrix)() |  |
| [hasRenderableContent](../../com.aspose.cad.fileformats.glb.scenes/contenttransformer/#hasrenderablecontent)() | Gets a value indicating whether `Content`([`ContentTransformer.getContent_internalized()`](../contenttransformer/)) implements `IRenderableContent` |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setChildTransform](#setchildtransform)(AffineTransform) |  |
| [setExtras](#setextras)(JsonContent) | `` |
| [setName](#setname)(String) | `` |
| [toString](#tostring)() |  |
| [useMorphing](../../com.aspose.cad.fileformats.glb.scenes/contenttransformer/#usemorphing)() |  |
| [useMorphing](../../com.aspose.cad.fileformats.glb.scenes/contenttransformer/#usemorphing)(String) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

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

### getChildTransform() {#getchildtransform}

```java
public final AffineTransform getChildTransform()
```

**Returns:** [AffineTransform](../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)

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

### getParentNode() {#getparentnode}

```java
public final NodeBuilder getParentNode()
```

**Returns:** [NodeBuilder](../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)

### getPoseWorldMatrix() {#getposeworldmatrix}

```java
public Matrix4x4 getPoseWorldMatrix()
```

**Returns:** [Matrix4x4](../../com.aspose.cad.math/matrix4x4/)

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

### setChildTransform(AffineTransform) {#setchildtransform}

```java
public final void setChildTransform(AffineTransform value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | AffineTransform |  |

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

