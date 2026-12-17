---
title: "NodeBuilder Class"
linktitle: "NodeBuilder"
articleTitle: "NodeBuilder"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.scenes.NodeBuilder class. Defines a node object within an armature."
type: docs
weight: 130
url: "/java/com.aspose.cad.fileformats.glb.scenes/nodebuilder/"
keywords: "NodeBuilder, com.aspose.cad.fileformats.glb.scenes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## NodeBuilder class

Defines a node object within an armature.

```java
public class NodeBuilder extends BaseBuilder
```

## Constructors

| Name | Description |
| --- | --- |
| [NodeBuilder](#constructor)() | Initializes a new instance of the NodeBuilder class. |
| [NodeBuilder](#constructor_1)(String) | Initializes a new instance of the NodeBuilder class. |
| [NodeBuilder](#constructor_2)(String, JsonContent) | Initializes a new instance of the NodeBuilder class. |

## Methods

| Name | Description |
| --- | --- |
| [addNode](#addnode)(NodeBuilder) |  |
| [createNode](#createnode)() |  |
| [createNode](#createnode_1)(String) |  |
| [deepClone](#deepclone)() |  |
| [equals](#equals)(Object) |  |
| static [flatten](#flatten)(NodeBuilder) |  |
| [getAnimationTracksNames](#getanimationtracksnames)() |  |
| [getClass](#getclass)() |  |
| [getExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getextras)() | Returns the custom data of this object. |
| [getInverseBindMatrix](#getinversebindmatrix)() |  |
| [getInverseBindMatrix](#getinversebindmatrix_1)(Matrix4x4) |  |
| [getLocalMatrix](#getlocalmatrix)() | Returns the local transform `MATRIX` of this `NodeBuilder`. |
| [getLocalTransform](#getlocaltransform)() | Returns the local Scale, Rotation and Translation of this `NodeBuilder`. |
| [getLocalTransform](#getlocaltransform_1)(String, float) |  |
| [getName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getname)() | Returns the display text name, or null. |
| [getParent](#getparent)() |  |
| [getRoot](#getroot)() |  |
| [getRotation](#getrotation)() | Returns the current rotation transform, or null. |
| [getScale](#getscale)() | Returns the current Scale transform, or null. |
| [getTranslation](#gettranslation)() | Returns the current translation transform, or null. |
| [getVisualChildren](#getvisualchildren)() |  |
| [getWorldMatrix](#getworldmatrix)() | Returns the world transform `MATRIX` of this `NodeBuilder`. |
| [getWorldMatrix](#getworldmatrix_1)(String, float) |  |
| [hasAnimations](#hasanimations)() | Gets a value indicating whether this `NodeBuilder` has animations. |
| [hashCode](#hashcode)() |  |
| static [isValidArmature](#isvalidarmature)(IGenericEnumerable&lt;NodeBuilder&gt;) | Checks if the collection of joints can be used for skinning a mesh. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setextras)(JsonContent) | Sets the custom data of this object. |
| [setLocalMatrix](#setlocalmatrix)(Matrix4x4) | Sets the local transform `MATRIX` of this `NodeBuilder`. |
| [setLocalTransform](#setlocaltransform)(AffineTransform) | Sets the local Scale, Rotation and Translation of this `NodeBuilder`. |
| [setLocalTransform](#setlocaltransform_1)(AffineTransform, boolean) | Sets the local transform of this node. Optionally it is possible keep children from being affected by this node transformation change. |
| [setName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setname)(String) | Sets the display text name, or null. |
| [setRotationTrack](#setrotationtrack)(String, ICurveSampler&lt;Quaternion&gt;) |  |
| [setScaleTrack](#setscaletrack)(String, ICurveSampler&lt;Vector3&gt;) |  |
| [setTranslationTrack](#settranslationtrack)(String, ICurveSampler&lt;Vector3&gt;) |  |
| [setWorldMatrix](#setworldmatrix)(Matrix4x4) | Sets the world transform `MATRIX` of this `NodeBuilder`. |
| [toString](#tostring)() |  |
| [useRotation](#userotation)() |  |
| [useRotation](#userotation_1)(String) |  |
| [useScale](#usescale)() |  |
| [useScale](#usescale_1)(String) |  |
| [useTranslation](#usetranslation)() |  |
| [useTranslation](#usetranslation_1)(String) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [withLocalRotation](#withlocalrotation)(Quaternion) |  |
| [withLocalRotation](#withlocalrotation_1)(String, IGenericDictionary&lt;Float,Quaternion&gt;) |  |
| [withLocalScale](#withlocalscale)(Vector3) |  |
| [withLocalScale](#withlocalscale_1)(String, IGenericDictionary&lt;Float,Vector3&gt;) |  |
| [withLocalTranslation](#withlocaltranslation)(Vector3) |  |
| [withLocalTranslation](#withlocaltranslation_1)(String, IGenericDictionary&lt;Float,Vector3&gt;) |  |

### NodeBuilder() {#constructor}

Initializes a new instance of the NodeBuilder class.

### NodeBuilder(String) {#constructor_1}

Initializes a new instance of the NodeBuilder class.

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |

### NodeBuilder(String, JsonContent) {#constructor_2}

Initializes a new instance of the NodeBuilder class.

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |
| extras | JsonContent |  |

### addNode(NodeBuilder) {#addnode}

```java
public final void addNode(NodeBuilder node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | NodeBuilder |  |

### createNode() {#createnode}

```java
public final NodeBuilder createNode()
```

**Returns:** [NodeBuilder](../../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)

### createNode(String) {#createnode_1}

```java
public final NodeBuilder createNode(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |

**Returns:** [NodeBuilder](../../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)

### deepClone() {#deepclone}

```java
public final com.aspose.ms.System.Collections.Generic.Dictionary<NodeBuilder,NodeBuilder> deepClone()
```

**Returns:** Dictionary<[NodeBuilder](../../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/), [NodeBuilder](../../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)>

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### flatten(NodeBuilder) {#flatten}

```java
public static com.aspose.ms.System.Collections.Generic.IGenericEnumerable<NodeBuilder> flatten(NodeBuilder container)
```

| Parameter | Type | Description |
| --- | --- | --- |
| container | NodeBuilder |  |

**Returns:** IGenericEnumerable<[NodeBuilder](../../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)>

### getAnimationTracksNames() {#getanimationtracksnames}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerable<String> getAnimationTracksNames()
```

**Returns:** IGenericEnumerable<[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)>

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getInverseBindMatrix() {#getinversebindmatrix}

```java
public final Matrix4x4 getInverseBindMatrix()
```

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### getInverseBindMatrix(Matrix4x4) {#getinversebindmatrix_1}

```java
public final Matrix4x4 getInverseBindMatrix(Matrix4x4 meshWorldMatrix)
```

| Parameter | Type | Description |
| --- | --- | --- |
| meshWorldMatrix | Matrix4x4 |  |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### getLocalMatrix() {#getlocalmatrix}

Returns the local transform `MATRIX` of this [`NodeBuilder`](../nodebuilder/).

When setting the value, If there's no animations currently attached to this node,`
`
the transform is stored as a matrix. Otherwise, it's decomposed to a SRT chain.

```java
public final Matrix4x4 getLocalMatrix()
```

**Returns:** the local transform `MATRIX` of this [`NodeBuilder`](../nodebuilder/). When setting the value, If there's no animations currently attached to this node, the transform is stored as a matrix. Otherwise, it's decomposed to a SRT chain.

### getLocalTransform() {#getlocaltransform}

Returns the local Scale, Rotation and Translation of this [`NodeBuilder`](../nodebuilder/).

```java
public final AffineTransform getLocalTransform()
```

**Returns:** the local Scale, Rotation and Translation of this [`NodeBuilder`](../nodebuilder/).

### getLocalTransform(String, float) {#getlocaltransform_1}

```java
public final AffineTransform getLocalTransform(String animationTrack, float time)
```

| Parameter | Type | Description |
| --- | --- | --- |
| animationTrack | String |  |
| time | float |  |

**Returns:** [AffineTransform](../../../com.aspose.cad.fileformats.glb.transforms/affinetransform/)

### getParent() {#getparent}

```java
public final NodeBuilder getParent()
```

**Returns:** [NodeBuilder](../../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)

### getRoot() {#getroot}

```java
public final NodeBuilder getRoot()
```

**Returns:** [NodeBuilder](../../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)

### getRotation() {#getrotation}

Returns the current rotation transform, or null.

```java
public final AnimatableProperty<Quaternion> getRotation()
```

**Returns:** the current rotation transform, or null.

### getScale() {#getscale}

Returns the current Scale transform, or null.

```java
public final AnimatableProperty<Vector3> getScale()
```

**Returns:** the current Scale transform, or null.

### getTranslation() {#gettranslation}

Returns the current translation transform, or null.

```java
public final AnimatableProperty<Vector3> getTranslation()
```

**Returns:** the current translation transform, or null.

### getVisualChildren() {#getvisualchildren}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<NodeBuilder> getVisualChildren()
```

**Returns:** IGenericList<[NodeBuilder](../../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)>

### getWorldMatrix() {#getworldmatrix}

Returns the world transform `MATRIX` of this [`NodeBuilder`](../nodebuilder/).

```java
public final Matrix4x4 getWorldMatrix()
```

**Returns:** the world transform `MATRIX` of this [`NodeBuilder`](../nodebuilder/).

### getWorldMatrix(String, float) {#getworldmatrix_1}

```java
public final Matrix4x4 getWorldMatrix(String animationTrack, float time)
```

| Parameter | Type | Description |
| --- | --- | --- |
| animationTrack | String |  |
| time | float |  |

**Returns:** [Matrix4x4](../../../com.aspose.cad.math/matrix4x4/)

### hasAnimations() {#hasanimations}

Gets a value indicating whether this [`NodeBuilder`](../nodebuilder/) has animations.

```java
public final boolean hasAnimations()
```

**Returns:** boolean

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isValidArmature(IGenericEnumerable&lt;NodeBuilder&gt;) {#isvalidarmature}

Checks if the collection of joints can be used for skinning a mesh.

```java
public static boolean isValidArmature(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<NodeBuilder> joints)
```

| Parameter | Type | Description |
| --- | --- | --- |
| joints | IGenericEnumerable<NodeBuilder> | A collection of joints. |

**Returns:** `true` if the joints can be used for skinning.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setLocalMatrix(Matrix4x4) {#setlocalmatrix}

Sets the local transform `MATRIX` of this [`NodeBuilder`](../nodebuilder/).

When setting the value, If there's no animations currently attached to this node,`
`
the transform is stored as a matrix. Otherwise, it's decomposed to a SRT chain.

```java
public final void setLocalMatrix(Matrix4x4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Matrix4x4 | the local transform `MATRIX` of this `NodeBuilder`. When setting the value, If there's no animations currently attached to this node, the transform is stored as a matrix. Otherwise, it's decomposed to a SRT chain. |

### setLocalTransform(AffineTransform) {#setlocaltransform}

Sets the local Scale, Rotation and Translation of this [`NodeBuilder`](../nodebuilder/).

```java
public final void setLocalTransform(AffineTransform value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | AffineTransform | the local Scale, Rotation and Translation of this `NodeBuilder`. |

### setLocalTransform(AffineTransform, boolean) {#setlocaltransform_1}

Sets the local transform of this node.
Optionally it is possible keep children from being affected by this node transformation change.

```java
public final void setLocalTransform(AffineTransform newLocalTransform, boolean keepChildrenInPlace)
```

| Parameter | Type | Description |
| --- | --- | --- |
| newLocalTransform | AffineTransform | the new local transform |
| keepChildrenInPlace | boolean | true to keep children in their world positions. |

### setRotationTrack(String, ICurveSampler&lt;Quaternion&gt;) {#setrotationtrack}

```java
public final void setRotationTrack(String track, ICurveSampler<Quaternion> curve)
```

| Parameter | Type | Description |
| --- | --- | --- |
| track | String |  |
| curve | ICurveSampler<Quaternion> |  |

### setScaleTrack(String, ICurveSampler&lt;Vector3&gt;) {#setscaletrack}

```java
public final void setScaleTrack(String track, ICurveSampler<Vector3> curve)
```

| Parameter | Type | Description |
| --- | --- | --- |
| track | String |  |
| curve | ICurveSampler<Vector3> |  |

### setTranslationTrack(String, ICurveSampler&lt;Vector3&gt;) {#settranslationtrack}

```java
public final void setTranslationTrack(String track, ICurveSampler<Vector3> curve)
```

| Parameter | Type | Description |
| --- | --- | --- |
| track | String |  |
| curve | ICurveSampler<Vector3> |  |

### setWorldMatrix(Matrix4x4) {#setworldmatrix}

Sets the world transform `MATRIX` of this [`NodeBuilder`](../nodebuilder/).

```java
public final void setWorldMatrix(Matrix4x4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Matrix4x4 | the world transform `MATRIX` of this `NodeBuilder`. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### useRotation() {#userotation}

```java
public final AnimatableProperty<Quaternion> useRotation()
```

**Returns:** [AnimatableProperty](../../../com.aspose.cad.fileformats.glb.animations/animatableproperty/)<[Quaternion](../../../com.aspose.cad.math/quaternion/)>

### useRotation(String) {#userotation_1}

```java
public final CurveBuilder<Quaternion> useRotation(String animationTrack)
```

| Parameter | Type | Description |
| --- | --- | --- |
| animationTrack | String |  |

**Returns:** [CurveBuilder](../../../com.aspose.cad.fileformats.glb.animations/curvebuilder/)<[Quaternion](../../../com.aspose.cad.math/quaternion/)>

### useScale() {#usescale}

```java
public final AnimatableProperty<Vector3> useScale()
```

**Returns:** [AnimatableProperty](../../../com.aspose.cad.fileformats.glb.animations/animatableproperty/)<[Vector3](../../../com.aspose.cad.math/vector3/)>

### useScale(String) {#usescale_1}

```java
public final CurveBuilder<Vector3> useScale(String animationTrack)
```

| Parameter | Type | Description |
| --- | --- | --- |
| animationTrack | String |  |

**Returns:** [CurveBuilder](../../../com.aspose.cad.fileformats.glb.animations/curvebuilder/)<[Vector3](../../../com.aspose.cad.math/vector3/)>

### useTranslation() {#usetranslation}

```java
public final AnimatableProperty<Vector3> useTranslation()
```

**Returns:** [AnimatableProperty](../../../com.aspose.cad.fileformats.glb.animations/animatableproperty/)<[Vector3](../../../com.aspose.cad.math/vector3/)>

### useTranslation(String) {#usetranslation_1}

```java
public final CurveBuilder<Vector3> useTranslation(String animationTrack)
```

| Parameter | Type | Description |
| --- | --- | --- |
| animationTrack | String |  |

**Returns:** [CurveBuilder](../../../com.aspose.cad.fileformats.glb.animations/curvebuilder/)<[Vector3](../../../com.aspose.cad.math/vector3/)>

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

### withLocalRotation(Quaternion) {#withlocalrotation}

```java
public final NodeBuilder withLocalRotation(Quaternion rotation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rotation | Quaternion |  |

**Returns:** [NodeBuilder](../../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)

### withLocalRotation(String, IGenericDictionary&lt;Float,Quaternion&gt;) {#withlocalrotation_1}

```java
public final NodeBuilder withLocalRotation(String animTrack, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,Quaternion> keyframes)
```

| Parameter | Type | Description |
| --- | --- | --- |
| animTrack | String |  |
| keyframes | IGenericDictionary<Float,Quaternion> |  |

**Returns:** [NodeBuilder](../../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)

### withLocalScale(Vector3) {#withlocalscale}

```java
public final NodeBuilder withLocalScale(Vector3 scale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scale | Vector3 |  |

**Returns:** [NodeBuilder](../../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)

### withLocalScale(String, IGenericDictionary&lt;Float,Vector3&gt;) {#withlocalscale_1}

```java
public final NodeBuilder withLocalScale(String animTrack, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,Vector3> keyframes)
```

| Parameter | Type | Description |
| --- | --- | --- |
| animTrack | String |  |
| keyframes | IGenericDictionary<Float,Vector3> |  |

**Returns:** [NodeBuilder](../../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)

### withLocalTranslation(Vector3) {#withlocaltranslation}

```java
public final NodeBuilder withLocalTranslation(Vector3 translation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| translation | Vector3 |  |

**Returns:** [NodeBuilder](../../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)

### withLocalTranslation(String, IGenericDictionary&lt;Float,Vector3&gt;) {#withlocaltranslation_1}

```java
public final NodeBuilder withLocalTranslation(String animTrack, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,Vector3> keyframes)
```

| Parameter | Type | Description |
| --- | --- | --- |
| animTrack | String |  |
| keyframes | IGenericDictionary<Float,Vector3> |  |

**Returns:** [NodeBuilder](../../../com.aspose.cad.fileformats.glb.scenes/nodebuilder/)

### See Also

* class [BaseBuilder](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/)
* namespace [com.aspose.cad.fileformats.glb.scenes](../../com.aspose.cad.fileformats.glb.scenes/)
* assembly [Aspose.CAD](../../)

