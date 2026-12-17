---
title: "ContentTransformer Class"
linktitle: "ContentTransformer"
articleTitle: "ContentTransformer"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.scenes.ContentTransformer class. Represents the transform of a `InstanceBuilder.Content`(InstanceBuilder.getContent()/Instance..."
type: docs
weight: 50
url: "/java/com.aspose.cad.fileformats.glb.scenes/contenttransformer/"
keywords: "ContentTransformer, com.aspose.cad.fileformats.glb.scenes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ContentTransformer class

Represents the transform of a `InstanceBuilder.Content`([`InstanceBuilder.getContent()`](../instancebuilder/getcontent/)/[`InstanceBuilder.setContent(ContentTransformer)`](../instancebuilder/setcontent/)).`
`
Applies a transform to the underlaying content object (usually a Mesh, a Camera or a light)

Base class of:`
`
[`FixedTransformer`](../fixedtransformer/)`
`
[`RigidTransformer`](../rigidtransformer/)`
`
[`SkinnedTransformer`](../skinnedtransformer/)`
`

```java
public abstract class ContentTransformer
```

## Methods

| Name | Description |
| --- | --- |
| abstract [deepClone](#deepclone)(DeepCloneContext) |  |
| [equals](#equals)(Object) |  |
| abstract [getArmatureRoot](#getarmatureroot)() | If this `ContentTransformer` uses a [`NodeBuilder`](../nodebuilder/) armature, it returns the root of the armature. |
| [getCameraAsset](#getcameraasset)() | It this `ContentTransformer` contains a [`CameraBuilder`](../camerabuilder/) |
| [getClass](#getclass)() |  |
| abstract [getExtras](#getextras)() | Returns the custom data of this object. |
| [getLightAsset](#getlightasset)() | It this `ContentTransformer` contains a [`LightBuilder`](../lightbuilder/) |
| [getMorphings](#getmorphings)() |  |
| abstract [getName](#getname)() | Returns the display text name, or null. |
| abstract [getPoseWorldMatrix](#getposeworldmatrix)() |  |
| [hasRenderableContent](#hasrenderablecontent)() | Gets a value indicating whether `Content`(ContentTransformer.getContent_internalized()) implements `IRenderableContent` |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| abstract [setExtras](#setextras)(JsonContent) | Sets the custom data of this object. |
| abstract [setName](#setname)(String) | Sets the display text name, or null. |
| [toString](#tostring)() |  |
| [useMorphing](#usemorphing)() |  |
| [useMorphing](#usemorphing_1)(String) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Other Members

| Name | Description |
| --- | --- |
| class [DeepCloneContext](../../com.aspose.cad.fileformats.glb.scenes/contenttransformer.deepclonecontext) |  |

### deepClone(DeepCloneContext) {#deepclone}

```java
public abstract ContentTransformer deepClone(ContentTransformer.DeepCloneContext args)
```

| Parameter | Type | Description |
| --- | --- | --- |
| args | DeepCloneContext |  |

**Returns:** [ContentTransformer](../../../com.aspose.cad.fileformats.glb.scenes/contenttransformer/)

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
public abstract NodeBuilder getArmatureRoot()
```

**Returns:** A [`NodeBuilder`](../nodebuilder/) instance, or NULL.

### getCameraAsset() {#getcameraasset}

It this [`ContentTransformer`](../contenttransformer/) contains a [`CameraBuilder`](../camerabuilder/)

```java
public final CameraBuilder getCameraAsset()
```

**Returns:** A [`CameraBuilder`](../camerabuilder/) instance, or NULL.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getExtras() {#getextras}

Returns the custom data of this object.

```java
public abstract JsonContent getExtras()
```

**Returns:** the custom data of this object.

### getLightAsset() {#getlightasset}

It this [`ContentTransformer`](../contenttransformer/) contains a [`LightBuilder`](../lightbuilder/)

```java
public final LightBuilder getLightAsset()
```

**Returns:** A [`LightBuilder`](../lightbuilder/) instance, or NULL.

### getMorphings() {#getmorphings}

```java
public final AnimatableProperty<com.aspose.ms.System.ArraySegment<Float>> getMorphings()
```

**Returns:** [AnimatableProperty](../../../com.aspose.cad.fileformats.glb.animations/animatableproperty/)<ArraySegment<Float>>

### getName() {#getname}

Returns the display text name, or null.

`**⚠️ DO NOT USE AS AN OBJECT ID ⚠️**` see remarks.

glTF does not define any rule for object names.`
`
This means that names can be null or non unique.`
`
So don't use `Name`([`ContentTransformer.getName()`](./getname/)/[`ContentTransformer.setName(String)`](./setname/)) for anything other than object name display.`
`
If you need to reference objects by some ID, use lookup tables instead.

```java
public abstract String getName()
```

**Returns:** the display text name, or null. `⚠️ DO NOT USE AS AN OBJECT ID ⚠️ ` see remarks. glTF does not define any rule for object names. This means that names can be null or non unique. So don't use `Name`([`ContentTransformer.getName()`](./getname/)/[`ContentTransformer.setName(String)`](./setname/)) for anything other than object name display. If you need to reference objects by some ID, use lookup tables instead.

### getPoseWorldMatrix() {#getposeworldmatrix}

```java
public abstract Matrix4x4 getPoseWorldMatrix()
```

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### hasRenderableContent() {#hasrenderablecontent}

Gets a value indicating whether `Content`(`ContentTransformer.getContent_internalized()`) implements `IRenderableContent`

```java
public final boolean hasRenderableContent()
```

**Returns:** boolean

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

Sets the custom data of this object.

```java
public abstract void setExtras(JsonContent value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | JsonContent | the custom data of this object. |

### setName(String) {#setname}

Sets the display text name, or null.

`**⚠️ DO NOT USE AS AN OBJECT ID ⚠️**` see remarks.

glTF does not define any rule for object names.`
`
This means that names can be null or non unique.`
`
So don't use `Name`([`ContentTransformer.getName()`](./getname/)/[`ContentTransformer.setName(String)`](./setname/)) for anything other than object name display.`
`
If you need to reference objects by some ID, use lookup tables instead.

```java
public abstract void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the display text name, or null. `⚠️ DO NOT USE AS AN OBJECT ID ⚠️ ` see remarks. glTF does not define any rule for object names. This means that names can be null or non unique. So don't use `Name`([`ContentTransformer.getName()`](./getname/)/[`ContentTransformer.setName(String)`](./setname/)) for anything other than object name display. If you need to reference objects by some ID, use lookup tables instead. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### useMorphing() {#usemorphing}

```java
public final AnimatableProperty<com.aspose.ms.System.ArraySegment<Float>> useMorphing()
```

**Returns:** [AnimatableProperty](../../../com.aspose.cad.fileformats.glb.animations/animatableproperty/)<ArraySegment<Float>>

### useMorphing(String) {#usemorphing_1}

```java
public final CurveBuilder<com.aspose.ms.System.ArraySegment<Float>> useMorphing(String animationTrack)
```

| Parameter | Type | Description |
| --- | --- | --- |
| animationTrack | String |  |

**Returns:** [CurveBuilder](../../../com.aspose.cad.fileformats.glb.animations/curvebuilder/)<ArraySegment<Float>>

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

* namespace [com.aspose.cad.fileformats.glb.scenes](../../com.aspose.cad.fileformats.glb.scenes/)
* assembly [Aspose.CAD](../../)

