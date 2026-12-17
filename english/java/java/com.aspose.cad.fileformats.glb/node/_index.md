---
title: "Node Class"
linktitle: "Node"
articleTitle: "Node"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.Node class. A node in the node hierarchy. When the node contains `skin`, all `mesh.primitives` MUST contain `JOINTS_0` and `WE..."
type: docs
weight: 390
url: "/java/com.aspose.cad.fileformats.glb/node/"
keywords: "Node, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Node class

A node in the node hierarchy.
When the node contains `skin`, all `mesh.primitives` **MUST** contain `JOINTS_0` and `WEIGHTS_0` attributes.
A node **MAY** have either a `matrix` or any combination of `translation`/`rotation`/`scale` (TRS) properties. TRS properties are converted to matrices and postmultiplied in the `T * R * S` order to compose the transformation matrix; first the scale is applied to the vertices, then the rotation, and then the translation. If none are provided, the transform is the identity. When a node is targeted for animation (referenced by an animation.channel.target), `matrix` **MUST NOT** be present.

```java
public final class Node extends LogicalChildOfRoot implements IVisualNodeContainer
```

## Constructors

| Name | Description |
| --- | --- |
| [Node](#constructor)() | Initializes a new instance of the `Node` class. |

## Methods

| Name | Description |
| --- | --- |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#_setlogicalparent)(GlbData, int) |  |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb.collections/ichildof/#_setlogicalparent)(TParent, int) |  |
| [createNode](#createnode)() |  |
| [createNode](#createnode_1)(String) | Creates a new `Node` instance, adds it to `GlbData.LogicalNodes`([`GlbData.getLogicalNodes()`](../glbdata/getlogicalnodes/)) and references it as a child in the current graph. |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(Object) |  |
| static [findNodesUsingMesh](#findnodesusingmesh)(Mesh) | Gets a collection of `Node` instances using `mesh`. |
| static [findNodesUsingSkin](#findnodesusingskin)(Skin) | Gets a collection of `Node` instances using `skin`. |
| static [flatten](#flatten)(IVisualNodeContainer) | Returns all the `Node` instances of a visual hierarchy as a flattened list. |
| [getAsset](#getasset)() | Returns the asset. The node element may contain an asset element. |
| [getCamera](#getcamera)() | Returns the [`Camera`](../camera/) of this `Node`. |
| [getClass](#getclass)() |  |
| [getClass](#getclass_1)() |  |
| [getCurveSamplers](#getcurvesamplers)(Animation) |  |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtra](#getextra)() | Returns the extra. The extra element may appear any number of times. |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getGpuInstancing](#getgpuinstancing)() |  |
| [getId](#getid)() | Returns the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute. |
| [getInstanceCamera](#getinstancecamera)() | Returns the instance camera. The node element may instance any number of camera objects. |
| [getInstanceGeometry](#getinstancegeometry)() | Returns the instance geometry. The node element may instance any number of geometry objects. |
| [getInstanceLight](#getinstancelight)() | Returns the instance light. The node element may instance any number of light objects. |
| [getInstanceNode](#getinstancenode)() | Returns the instance node. The node element may instance any number of node elements or hierarchies objects. |
| [getLayer](#getlayer)() | Returns the layer. The layer attribute indicates the names of the layers to which this node belongs. For example, a value of "foreground glowing" indicates that this node belongs to both the 'foreground' layer and the 'glowing' layer. The default value is empty, indicating that the node doesn't belong to any layer. Optional attribute. |
| [getLocalMatrix](#getlocalmatrix)() | Returns the local transform `Matrix4x4` of this `Node`. |
| [getLocalTransform](#getlocaltransform)() | Returns the local Scale, Rotation and Translation of this `Node`. |
| [getLocalTransform](#getlocaltransform_1)(Animation, float) | Returns the local transform of this node in a given animation at a given time. |
| [getLogicalIndex](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalindex)() | Returns the zero-based index of this object in the Logical resources of [`GlbData`](../glbdata/). |
| [getLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalparent)() | Returns the [`GlbData`](../glbdata/) instance that owns this object. |
| [getMesh](#getmesh)() | Returns the [`Mesh`](../mesh/) of this `Node`. |
| [getMorphWeights](#getmorphweights)() |  |
| [getMorphWeights_Rename_Namesake](#getmorphweights_rename_namesake)() | Returns the Morph Weights of this `Node`. |
| [getName](#getname)() | Returns the name. The name attribute is the text string name of this element. Optional attribute. |
| [getNodes](#getnodes)() | Returns the nodes. The node element may be hierarchical and be the parent of any number of other node elements. |
| [getPunctualLight](#getpunctuallight)() | Returns the [`PunctualLight`](../punctuallight/) of this `Node`. |
| [getSid](#getsid)() | Returns the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute. |
| [getSkin](#getskin)() | Returns the [`Skin`](../skin/) of this `Node`. |
| [getTransformItems](#gettransformitems)() | Returns the transformation items. |
| [getType](#gettype)() | Returns the node type. The type attribute indicates the type of the node element. The default value is "NODE". Optional attribute. |
| [getVisualChildren](#getvisualchildren)() | Returns the visual children `Node` instances contained in this `Node`. |
| [getVisualParent](#getvisualparent)() | Returns the visual parent `Node` instance that contains this `Node`. |
| [getVisualRoot](#getvisualroot)() | Returns the visual root `Node` instance that contains this `Node`. |
| [getVisualScenes](#getvisualscenes)() | Returns the collection of [`Scene`](../scene/) instances that reference this `Node`. |
| [getWorldMatrix](#getworldmatrix)() | Returns the world `Matrix4x4` of this `Node`. |
| [getWorldMatrix](#getworldmatrix_1)(Animation, float) | Returns the world matrix of this node in a given animation at a given time. |
| [hashCode](#hashcode)() |  |
| [hashCode](#hashcode_1)() |  |
| [isSkinJoint](#isskinjoint)() | Returns a value indicating whether this node is used as a Bone joint in a `Skin`([`Node.getSkin()`](./getskin/)/[`Node.setSkin(Skin)`](./setskin/)). |
| [isSkinSkeleton](#isskinskeleton)() | Returns a value indicating whether this node is used as a Skeleton node in a `Skin`([`Node.getSkin()`](./getskin/)/[`Node.setSkin(Skin)`](./setskin/)). |
| [isTransformAnimated](#istransformanimated)() | Returns a value indicating whether this transform is affected by any animation. |
| [notify](#notify)() |  |
| [notify](#notify_1)() |  |
| [notifyAll](#notifyall)() |  |
| [notifyAll](#notifyall_1)() |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| [removeGpuInstancing](#removegpuinstancing)() |  |
| static [renameLogicalElements](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#renamelogicalelements)(IGenericEnumerable&lt;T&gt;, String) | Renames all the unnamed and duplicate name items in the collection so all the items have a unique valid name. |
| [setAsset](#setasset)(Asset) | Sets the asset. The node element may contain an asset element. |
| [setCamera](#setcamera)(Camera) | Sets the [`Camera`](../camera/) of this `Node`. |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtra](#setextra)(Extra[]) | Sets the extra. The extra element may appear any number of times. |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [setId](#setid)(String) | Sets the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute. |
| [setInstanceCamera](#setinstancecamera)(InstanceCamera[]) | Sets the instance camera. The node element may instance any number of camera objects. |
| [setInstanceGeometry](#setinstancegeometry)(InstanceGeometry[]) | Sets the instance geometry. The node element may instance any number of geometry objects. |
| [setInstanceLight](#setinstancelight)(InstanceLight[]) | Sets the instance light. The node element may instance any number of light objects. |
| [setInstanceNode](#setinstancenode)(InstanceNode[]) | Sets the instance node. The node element may instance any number of node elements or hierarchies objects. |
| [setLayer](#setlayer)(String[]) | Sets the layer. The layer attribute indicates the names of the layers to which this node belongs. For example, a value of "foreground glowing" indicates that this node belongs to both the 'foreground' layer and the 'glowing' layer. The default value is empty, indicating that the node doesn't belong to any layer. Optional attribute. |
| [setLocalMatrix](#setlocalmatrix)(Matrix4x4) | Sets the local transform `Matrix4x4` of this `Node`. |
| [setLocalTransform](#setlocaltransform)(AffineTransform) | Sets the local Scale, Rotation and Translation of this `Node`. |
| [setMesh](#setmesh)(Mesh) | Sets the [`Mesh`](../mesh/) of this `Node`. |
| [setMorphWeights](#setmorphweights)(SparseWeight8) |  |
| [setName](#setname)(String) | Sets the name. The name attribute is the text string name of this element. Optional attribute. |
| [setNodes](#setnodes)(Node[]) | Sets the nodes. The node element may be hierarchical and be the parent of any number of other node elements. |
| [setPunctualLight](#setpunctuallight)(PunctualLight) | Sets the [`PunctualLight`](../punctuallight/) of this `Node`. |
| [setSid](#setsid)(String) | Sets the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute. |
| [setSkin](#setskin)(Skin) | Sets the [`Skin`](../skin/) of this `Node`. |
| [setTransformItems](#settransformitems)(Object[]) | Sets the transformation items. |
| [setType](#settype)(String) | Sets the node type. The type attribute indicates the type of the node element. The default value is "NODE". Optional attribute. |
| [setWorldMatrix](#setworldmatrix)(Matrix4x4) | Sets the world `Matrix4x4` of this `Node`. |
| [toString](#tostring)() |  |
| [toString](#tostring_1)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [useGpuInstancing](#usegpuinstancing)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [wait](#wait_3)() |  |
| [wait](#wait_4)(long) |  |
| [wait](#wait_5)(long, int) |  |

### Node() {#constructor}

Initializes a new instance of the [`Node`](../../com.aspose.cad.fileformats.collada.fileparser.elements/node/) class.

### createNode() {#createnode}

```java
public Node createNode()
```

**Returns:** [Node](../../../com.aspose.cad.fileformats.glb/node/)

### createNode(String) {#createnode_1}

Creates a new [`Node`](../node/) instance,
adds it to `GlbData.LogicalNodes`([`GlbData.getLogicalNodes()`](../glbdata/getlogicalnodes/))
and references it as a child in the current graph.

```java
public Node createNode(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of the instance. |

**Returns:** A [`Node`](../node/) instance.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### equals(Object) {#equals_1}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### findNodesUsingMesh(Mesh) {#findnodesusingmesh}

Gets a collection of [`Node`](../node/) instances using `mesh`.

```java
public static com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Node> findNodesUsingMesh(Mesh mesh)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mesh | Mesh | A `Mesh`([`Node.getMesh()`](./getmesh/)/[`Node.setMesh(Mesh)`](./setmesh/)) instance. |

**Returns:** A collection of [`Node`](../node/) instances.

### findNodesUsingSkin(Skin) {#findnodesusingskin}

Gets a collection of [`Node`](../node/) instances using `skin`.

```java
public static com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Node> findNodesUsingSkin(Skin skin)
```

| Parameter | Type | Description |
| --- | --- | --- |
| skin | Skin | A `Skin`([`Node.getSkin()`](./getskin/)/[`Node.setSkin(Skin)`](./setskin/)) instance. |

**Returns:** A collection of [`Node`](../node/) instances.

### flatten(IVisualNodeContainer) {#flatten}

Returns all the [`Node`](../node/) instances of a visual hierarchy as a flattened list.

```java
public static com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Node> flatten(IVisualNodeContainer container)
```

| Parameter | Type | Description |
| --- | --- | --- |
| container | IVisualNodeContainer | A [`IVisualNodeContainer`](../ivisualnodecontainer/) instance. |

**Returns:** A collection of [`Node`](../node/) instances.

### getAsset() {#getasset}

Returns the asset. The node element may contain an asset element.

```java
public final Asset getAsset()
```

**Returns:** the asset. The node element may contain an asset element.

### getCamera() {#getcamera}

Returns the [`Camera`](../camera/) of this [`Node`](../node/).

```java
public Camera getCamera()
```

**Returns:** the [`Camera`](../camera/) of this [`Node`](../node/).

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getClass() {#getclass_1}

```java
public final Class getClass()
```

**Returns:** Class

### getCurveSamplers(Animation) {#getcurvesamplers}

```java
public NodeCurveSamplers getCurveSamplers(Animation animation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| animation | Animation |  |

**Returns:** [NodeCurveSamplers](../../../com.aspose.cad.fileformats.glb/nodecurvesamplers/)

### getExtra() {#getextra}

Returns the extra. The extra element may appear any number of times.

```java
public final Extra[] getExtra()
```

**Returns:** the extra. The extra element may appear any number of times.

### getGpuInstancing() {#getgpuinstancing}

```java
public MeshGpuInstancing getGpuInstancing()
```

**Returns:** [MeshGpuInstancing](../../../com.aspose.cad.fileformats.glb/meshgpuinstancing/)

### getId() {#getid}

Returns the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute.

```java
public final String getId()
```

**Returns:** the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute.

### getInstanceCamera() {#getinstancecamera}

Returns the instance camera. The node element may instance any number of camera objects.

```java
public final InstanceCamera[] getInstanceCamera()
```

**Returns:** the instance camera. The node element may instance any number of camera objects.

### getInstanceGeometry() {#getinstancegeometry}

Returns the instance geometry. The node element may instance any number of geometry objects.

```java
public final InstanceGeometry[] getInstanceGeometry()
```

**Returns:** the instance geometry. The node element may instance any number of geometry objects.

### getInstanceLight() {#getinstancelight}

Returns the instance light. The node element may instance any number of light objects.

```java
public final InstanceLight[] getInstanceLight()
```

**Returns:** the instance light. The node element may instance any number of light objects.

### getInstanceNode() {#getinstancenode}

Returns the instance node. The node element may instance any number of node elements or hierarchies objects.

```java
public final InstanceNode[] getInstanceNode()
```

**Returns:** the instance node. The node element may instance any number of node elements or hierarchies objects.

### getLayer() {#getlayer}

Returns the layer. The layer attribute indicates the names of the layers to which this node belongs. For example, a value of "foreground glowing" indicates that this node belongs to both the 'foreground' layer and the 'glowing' layer. The default value is empty, indicating that the node doesn't belong to any layer. Optional attribute.

```java
public final String[] getLayer()
```

**Returns:** the layer. The layer attribute indicates the names of the layers to which this node belongs. For example, a value of "foreground glowing" indicates that this node belongs to both the 'foreground' layer and the 'glowing' layer. The default value is empty, indicating that the node doesn't belong to any layer. Optional attribute.

### getLocalMatrix() {#getlocalmatrix}

Returns the local transform `Matrix4x4` of this [`Node`](../node/).

```java
public Matrix4x4 getLocalMatrix()
```

**Returns:** the local transform `Matrix4x4` of this [`Node`](../node/).

### getLocalTransform() {#getlocaltransform}

Returns the local Scale, Rotation and Translation of this [`Node`](../node/).

```java
public AffineTransform getLocalTransform()
```

**Returns:** the local Scale, Rotation and Translation of this [`Node`](../node/).

### getLocalTransform(Animation, float) {#getlocaltransform_1}

Returns the local transform of this node in a given animation at a given time.

```java
public AffineTransform getLocalTransform(Animation animation, float time)
```

| Parameter | Type | Description |
| --- | --- | --- |
| animation | Animation | the animation to sample. |
| time | float | the time offset within the animation. |

**Returns:** the sampled transform.

### getMesh() {#getmesh}

Returns the [`Mesh`](../mesh/) of this [`Node`](../node/).

```java
public Mesh getMesh()
```

**Returns:** the [`Mesh`](../mesh/) of this [`Node`](../node/).

### getMorphWeights() {#getmorphweights}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Float> getMorphWeights()
```

**Returns:** IGenericList<Float>

### getMorphWeights_Rename_Namesake() {#getmorphweights_rename_namesake}

Returns the Morph Weights of this [`Node`](../node/).

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Float> getMorphWeights_Rename_Namesake()
```

**Returns:** the Morph Weights of this [`Node`](../node/).

### getName() {#getname}

Returns the name. The name attribute is the text string name of this element. Optional attribute.

```java
public final String getName()
```

**Returns:** the name. The name attribute is the text string name of this element. Optional attribute.

### getNodes() {#getnodes}

Returns the nodes. The node element may be hierarchical and be the parent of any number of other node elements.

```java
public final Node[] getNodes()
```

**Returns:** the nodes. The node element may be hierarchical and be the parent of any number of other node elements.

### getPunctualLight() {#getpunctuallight}

Returns the [`PunctualLight`](../punctuallight/) of this [`Node`](../node/).

```java
public PunctualLight getPunctualLight()
```

**Returns:** the [`PunctualLight`](../punctuallight/) of this [`Node`](../node/).

### getSid() {#getsid}

Returns the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute.

```java
public final String getSid()
```

**Returns:** the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute.

### getSkin() {#getskin}

Returns the [`Skin`](../skin/) of this [`Node`](../node/).

```java
public Skin getSkin()
```

**Returns:** the [`Skin`](../skin/) of this [`Node`](../node/).

### getTransformItems() {#gettransformitems}

Returns the transformation items.

```java
public final Object[] getTransformItems()
```

**Returns:** the transformation items.

### getType() {#gettype}

Returns the node type. The type attribute indicates the type of the node element. The default value is "NODE". Optional attribute.

```java
public final String getType()
```

**Returns:** the node type. The type attribute indicates the type of the node element. The default value is "NODE". Optional attribute.

### getVisualChildren() {#getvisualchildren}

Returns the visual children [`Node`](../node/) instances contained in this [`Node`](../node/).

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Node> getVisualChildren()
```

**Returns:** the visual children [`Node`](../node/) instances contained in this [`Node`](../node/).

### getVisualParent() {#getvisualparent}

Returns the visual parent [`Node`](../node/) instance that contains this [`Node`](../node/).

```java
public Node getVisualParent()
```

**Returns:** the visual parent [`Node`](../node/) instance that contains this [`Node`](../node/).

### getVisualRoot() {#getvisualroot}

Returns the visual root [`Node`](../node/) instance that contains this [`Node`](../node/).

```java
public Node getVisualRoot()
```

**Returns:** the visual root [`Node`](../node/) instance that contains this [`Node`](../node/).

### getVisualScenes() {#getvisualscenes}

Returns the collection of [`Scene`](../scene/) instances that reference this [`Node`](../node/).

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Scene> getVisualScenes()
```

**Returns:** the collection of [`Scene`](../scene/) instances that reference this [`Node`](../node/).

### getWorldMatrix() {#getworldmatrix}

Returns the world `Matrix4x4` of this [`Node`](../node/).

```java
public Matrix4x4 getWorldMatrix()
```

**Returns:** the world `Matrix4x4` of this [`Node`](../node/).

### getWorldMatrix(Animation, float) {#getworldmatrix_1}

Returns the world matrix of this node in a given animation at a given time.

```java
public Matrix4x4 getWorldMatrix(Animation animation, float time)
```

| Parameter | Type | Description |
| --- | --- | --- |
| animation | Animation | the animation to sample. |
| time | float | the time offset within the animation. |

**Returns:** the sampled transform.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### hashCode() {#hashcode_1}

```java
public int hashCode()
```

**Returns:** int

### isSkinJoint() {#isskinjoint}

Returns a value indicating whether this node is used as a Bone joint in a `Skin`([`Node.getSkin()`](./getskin/)/[`Node.setSkin(Skin)`](./setskin/)).

```java
public boolean isSkinJoint()
```

**Returns:** a value indicating whether this node is used as a Bone joint in a `Skin`([`Node.getSkin()`](./getskin/)/[`Node.setSkin(Skin)`](./setskin/)).

### isSkinSkeleton() {#isskinskeleton}

Returns a value indicating whether this node is used as a Skeleton node in a `Skin`([`Node.getSkin()`](./getskin/)/[`Node.setSkin(Skin)`](./setskin/)).

```java
public boolean isSkinSkeleton()
```

**Returns:** a value indicating whether this node is used as a Skeleton node in a `Skin`([`Node.getSkin()`](./getskin/)/[`Node.setSkin(Skin)`](./setskin/)).

### isTransformAnimated() {#istransformanimated}

Returns a value indicating whether this transform is affected by any animation.

```java
public boolean isTransformAnimated()
```

**Returns:** a value indicating whether this transform is affected by any animation.

### notify() {#notify}

```java
public final void notify()
```

### notify() {#notify_1}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### notifyAll() {#notifyall_1}

```java
public final void notifyAll()
```

### removeGpuInstancing() {#removegpuinstancing}

```java
public void removeGpuInstancing()
```

### setAsset(Asset) {#setasset}

Sets the asset. The node element may contain an asset element.

```java
public final void setAsset(Asset value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Asset | The value to set. |

### setCamera(Camera) {#setcamera}

Sets the [`Camera`](../camera/) of this [`Node`](../node/).

```java
public void setCamera(Camera value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Camera | the [`Camera`](../camera/) of this `Node`. |

### setExtra(Extra[]) {#setextra}

Sets the extra. The extra element may appear any number of times.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | The value to set. |

### setId(String) {#setid}

Sets the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute.

```java
public final void setId(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setInstanceCamera(InstanceCamera[]) {#setinstancecamera}

Sets the instance camera. The node element may instance any number of camera objects.

```java
public final void setInstanceCamera(InstanceCamera[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InstanceCamera[] | The value to set. |

### setInstanceGeometry(InstanceGeometry[]) {#setinstancegeometry}

Sets the instance geometry. The node element may instance any number of geometry objects.

```java
public final void setInstanceGeometry(InstanceGeometry[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InstanceGeometry[] | The value to set. |

### setInstanceLight(InstanceLight[]) {#setinstancelight}

Sets the instance light. The node element may instance any number of light objects.

```java
public final void setInstanceLight(InstanceLight[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InstanceLight[] | The value to set. |

### setInstanceNode(InstanceNode[]) {#setinstancenode}

Sets the instance node. The node element may instance any number of node elements or hierarchies objects.

```java
public final void setInstanceNode(InstanceNode[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InstanceNode[] | The value to set. |

### setLayer(String[]) {#setlayer}

Sets the layer. The layer attribute indicates the names of the layers to which this node belongs. For example, a value of "foreground glowing" indicates that this node belongs to both the 'foreground' layer and the 'glowing' layer. The default value is empty, indicating that the node doesn't belong to any layer. Optional attribute.

```java
public final void setLayer(String[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String[] | The value to set. |

### setLocalMatrix(Matrix4x4) {#setlocalmatrix}

Sets the local transform `Matrix4x4` of this [`Node`](../node/).

```java
public void setLocalMatrix(Matrix4x4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Matrix4x4 | the local transform `Matrix4x4` of this `Node`. |

### setLocalTransform(AffineTransform) {#setlocaltransform}

Sets the local Scale, Rotation and Translation of this [`Node`](../node/).

```java
public void setLocalTransform(AffineTransform value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | AffineTransform | the local Scale, Rotation and Translation of this `Node`. |

### setMesh(Mesh) {#setmesh}

Sets the [`Mesh`](../mesh/) of this [`Node`](../node/).

```java
public void setMesh(Mesh value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Mesh | the [`Mesh`](../mesh/) of this `Node`. |

### setMorphWeights(SparseWeight8) {#setmorphweights}

```java
public void setMorphWeights(SparseWeight8 weights)
```

| Parameter | Type | Description |
| --- | --- | --- |
| weights | SparseWeight8 |  |

### setName(String) {#setname}

Sets the name. The name attribute is the text string name of this element. Optional attribute.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setNodes(Node[]) {#setnodes}

Sets the nodes. The node element may be hierarchical and be the parent of any number of other node elements.

```java
public final void setNodes(Node[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Node[] | The value to set. |

### setPunctualLight(PunctualLight) {#setpunctuallight}

Sets the [`PunctualLight`](../punctuallight/) of this [`Node`](../node/).

```java
public void setPunctualLight(PunctualLight value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | PunctualLight | the [`PunctualLight`](../punctuallight/) of this `Node`. |

### setSid(String) {#setsid}

Sets the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute.

```java
public final void setSid(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setSkin(Skin) {#setskin}

Sets the [`Skin`](../skin/) of this [`Node`](../node/).

```java
public void setSkin(Skin value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Skin | the [`Skin`](../skin/) of this `Node`. |

### setTransformItems(Object[]) {#settransformitems}

Sets the transformation items.

```java
public final void setTransformItems(Object[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object[] | The value to set. |

### setType(String) {#settype}

Sets the node type. The type attribute indicates the type of the node element. The default value is "NODE". Optional attribute.

```java
public final void setType(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setWorldMatrix(Matrix4x4) {#setworldmatrix}

Sets the world `Matrix4x4` of this [`Node`](../node/).

```java
public void setWorldMatrix(Matrix4x4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Matrix4x4 | the world `Matrix4x4` of this `Node`. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toString() {#tostring_1}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### useGpuInstancing() {#usegpuinstancing}

```java
public MeshGpuInstancing useGpuInstancing()
```

**Returns:** [MeshGpuInstancing](../../../com.aspose.cad.fileformats.glb/meshgpuinstancing/)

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

### wait() {#wait_3}

```java
public final void wait()
```

### wait(long) {#wait_4}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_5}

```java
public final void wait(long arg0, int arg1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

### See Also

* class [LogicalChildOfRoot](../logicalchildofroot/)
* interface [IVisualNodeContainer](../ivisualnodecontainer/)
* namespace [com.aspose.cad.fileformats.glb](../../com.aspose.cad.fileformats.glb/)
* assembly [Aspose.CAD](../../)

