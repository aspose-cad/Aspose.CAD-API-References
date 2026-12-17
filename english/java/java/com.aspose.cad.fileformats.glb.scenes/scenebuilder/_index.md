---
title: "SceneBuilder Class"
linktitle: "SceneBuilder"
articleTitle: "SceneBuilder"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.scenes.SceneBuilder class. Represents the root scene for models, cameras and lights."
type: docs
weight: 150
url: "/java/com.aspose.cad.fileformats.glb.scenes/scenebuilder/"
keywords: "SceneBuilder, com.aspose.cad.fileformats.glb.scenes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## SceneBuilder class

Represents the root scene for models, cameras and lights.

```java
public class SceneBuilder extends BaseBuilder implements com.aspose.cad_internal.fileformats.glb.IConvertibleToGltf2
```

## Constructors

| Name | Description |
| --- | --- |
| [SceneBuilder](#constructor)() | Initializes a new instance of the SceneBuilder class. |
| [SceneBuilder](#constructor_1)(String) | Initializes a new instance of the SceneBuilder class. |

## Methods

| Name | Description |
| --- | --- |
| [addCamera](#addcamera)(CameraBuilder, NodeBuilder) |  |
| [addCamera](#addcamera_1)(CameraBuilder, Vector3, Vector3) |  |
| [addCamera](#addcamera_2)(CameraBuilder, AffineTransform) |  |
| [addLight](#addlight)(LightBuilder, AffineTransform) |  |
| [addLight](#addlight_1)(LightBuilder, NodeBuilder) |  |
| [addNode](#addnode)(NodeBuilder) |  |
| [addScene](#addscene)(SceneBuilder, Matrix4x4) | Copies the instances from `scene` to this `SceneBuilder` |
| [applyBasisTransform](#applybasistransform)(Matrix4x4) |  |
| [applyBasisTransform](#applybasistransform_1)(Matrix4x4, String) | Applies a tranform the this `SceneBuilder`. |
| static [createFrom](#createfrom)(GlbData) |  |
| static [createFrom](#createfrom_1)(Scene) |  |
| static [createFrom](#createfrom_2)(IGenericEnumerable&lt;Scene&gt;) |  |
| [deepClone](#deepclone)() |  |
| [deepClone](#deepclone_1)(boolean) |  |
| [equals](#equals)(Object) |  |
| [findArmatures](#findarmatures)() | Gets all the unique armatures used by this `SceneBuilder`. |
| [getClass](#getclass)() |  |
| [getExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getextras)() | Returns the custom data of this object. |
| [getInstances](#getinstances)() | Returns all the instances in this scene. |
| [getMaterials](#getmaterials)() | Returns all the unique material references shared by all the meshes in this scene. |
| [getName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getname)() | Returns the display text name, or null. |
| [hashCode](#hashcode)() |  |
| static [load](#load)(String) |  |
| static [load](#load_1)(String, ReadSettings) | Deprecated. Use LoadDefaultScene(...); or LoadAllScenes(...) instead. |
| static [loadAllScenes](#loadallscenes)(String) |  |
| static [loadAllScenes](#loadallscenes_1)(String, ReadSettings) |  |
| static [loadDefaultScene](#loaddefaultscene)(String) |  |
| static [loadDefaultScene](#loaddefaultscene_1)(String, ReadSettings) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setextras)(JsonContent) | Sets the custom data of this object. |
| [setName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setname)(String) | Sets the display text name, or null. |
| [toGltf2](#togltf2)() | Converts this `SceneBuilder` instance into a [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) instance. |
| [toGltf2](#togltf2_1)(SceneBuilderSchema2Settings) | Converts this `SceneBuilder` instance into a [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) instance. |
| static [toGltf2](#togltf2_2)(IGenericEnumerable&lt;SceneBuilder&gt;, SceneBuilderSchema2Settings) | Converts a collection of `SceneBuilder` instances to a single [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) instance. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### SceneBuilder() {#constructor}

Initializes a new instance of the SceneBuilder class.

### SceneBuilder(String) {#constructor_1}

Initializes a new instance of the SceneBuilder class.

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |

### addCamera(CameraBuilder, NodeBuilder) {#addcamera}

```java
public final InstanceBuilder addCamera(CameraBuilder camera, NodeBuilder node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| camera | CameraBuilder |  |
| node | NodeBuilder |  |

**Returns:** [InstanceBuilder](../../../com.aspose.cad.fileformats.glb.scenes/instancebuilder/)

### addCamera(CameraBuilder, Vector3, Vector3) {#addcamera_1}

```java
public final InstanceBuilder addCamera(CameraBuilder camera, Vector3 cameraPosition, Vector3 targetPosition)
```

| Parameter | Type | Description |
| --- | --- | --- |
| camera | CameraBuilder |  |
| cameraPosition | Vector3 |  |
| targetPosition | Vector3 |  |

**Returns:** [InstanceBuilder](../../../com.aspose.cad.fileformats.glb.scenes/instancebuilder/)

### addCamera(CameraBuilder, AffineTransform) {#addcamera_2}

```java
public final InstanceBuilder addCamera(CameraBuilder camera, AffineTransform cameraTransform)
```

| Parameter | Type | Description |
| --- | --- | --- |
| camera | CameraBuilder |  |
| cameraTransform | AffineTransform |  |

**Returns:** [InstanceBuilder](../../../com.aspose.cad.fileformats.glb.scenes/instancebuilder/)

### addLight(LightBuilder, AffineTransform) {#addlight}

```java
public final InstanceBuilder addLight(LightBuilder light, AffineTransform lightTransform)
```

| Parameter | Type | Description |
| --- | --- | --- |
| light | LightBuilder |  |
| lightTransform | AffineTransform |  |

**Returns:** [InstanceBuilder](../../../com.aspose.cad.fileformats.glb.scenes/instancebuilder/)

### addLight(LightBuilder, NodeBuilder) {#addlight_1}

```java
public final InstanceBuilder addLight(LightBuilder light, NodeBuilder node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| light | LightBuilder |  |
| node | NodeBuilder |  |

**Returns:** [InstanceBuilder](../../../com.aspose.cad.fileformats.glb.scenes/instancebuilder/)

### addNode(NodeBuilder) {#addnode}

```java
public final InstanceBuilder addNode(NodeBuilder node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | NodeBuilder |  |

**Returns:** [InstanceBuilder](../../../com.aspose.cad.fileformats.glb.scenes/instancebuilder/)

### addScene(SceneBuilder, Matrix4x4) {#addscene}

Copies the instances from `scene` to this [`SceneBuilder`](../scenebuilder/)

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<InstanceBuilder> addScene(SceneBuilder scene, Matrix4x4 sceneTransform)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scene | SceneBuilder | The source scene. |
| sceneTransform | Matrix4x4 | A transform to apply to `scene` before addition. |

**Returns:** The instances copied from `scene`.

### applyBasisTransform(Matrix4x4) {#applybasistransform}

```java
public final void applyBasisTransform(Matrix4x4 basisTransform)
```

| Parameter | Type | Description |
| --- | --- | --- |
| basisTransform | Matrix4x4 |  |

### applyBasisTransform(Matrix4x4, String) {#applybasistransform_1}

Applies a tranform the this [`SceneBuilder`](../scenebuilder/).

```java
public final void applyBasisTransform(Matrix4x4 basisTransform, String basisNodeName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| basisTransform | Matrix4x4 | The transform to apply. |
| basisNodeName | String | The name of the dummy root node. |

### createFrom(GlbData) {#createfrom}

```java
public static SceneBuilder[] createFrom(GlbData model)
```

| Parameter | Type | Description |
| --- | --- | --- |
| model | GlbData |  |

**Returns:** [SceneBuilder](../../../com.aspose.cad.fileformats.glb.scenes/scenebuilder/)[]

### createFrom(Scene) {#createfrom_1}

```java
public static SceneBuilder createFrom(Scene srcScene)
```

| Parameter | Type | Description |
| --- | --- | --- |
| srcScene | Scene |  |

**Returns:** [SceneBuilder](../../../com.aspose.cad.fileformats.glb.scenes/scenebuilder/)

### createFrom(IGenericEnumerable&lt;Scene&gt;) {#createfrom_2}

```java
public static com.aspose.ms.System.Collections.Generic.IGenericEnumerable<SceneBuilder> createFrom(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Scene> srcScenes)
```

| Parameter | Type | Description |
| --- | --- | --- |
| srcScenes | IGenericEnumerable<Scene> |  |

**Returns:** IGenericEnumerable<[SceneBuilder](../../../com.aspose.cad.fileformats.glb.scenes/scenebuilder/)>

### deepClone() {#deepclone}

```java
public final SceneBuilder deepClone()
```

**Returns:** [SceneBuilder](../../../com.aspose.cad.fileformats.glb.scenes/scenebuilder/)

### deepClone(boolean) {#deepclone_1}

```java
public final SceneBuilder deepClone(boolean cloneArmatures)
```

| Parameter | Type | Description |
| --- | --- | --- |
| cloneArmatures | boolean |  |

**Returns:** [SceneBuilder](../../../com.aspose.cad.fileformats.glb.scenes/scenebuilder/)

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### findArmatures() {#findarmatures}

Gets all the unique armatures used by this [`SceneBuilder`](../scenebuilder/).

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<NodeBuilder> findArmatures()
```

**Returns:** A collection of [`NodeBuilder`](../nodebuilder/) objects representing the root of each armature.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getInstances() {#getinstances}

Returns all the instances in this scene.

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<InstanceBuilder> getInstances()
```

**Returns:** all the instances in this scene.

### getMaterials() {#getmaterials}

Returns all the unique material references shared by all the meshes in this scene.

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerable<MaterialBuilder> getMaterials()
```

**Returns:** all the unique material references shared by all the meshes in this scene.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### load(String) {#load}

```java
public static SceneBuilder load(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String |  |

**Returns:** [SceneBuilder](../../../com.aspose.cad.fileformats.glb.scenes/scenebuilder/)

### load(String, ReadSettings) {#load_1}

Deprecated. Use LoadDefaultScene(...); or LoadAllScenes(...) instead.

```java
public static SceneBuilder load(String filePath, ReadSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String |  |
| settings | ReadSettings |  |

**Returns:** [SceneBuilder](../../../com.aspose.cad.fileformats.glb.scenes/scenebuilder/)

### loadAllScenes(String) {#loadallscenes}

```java
public static SceneBuilder[] loadAllScenes(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String |  |

**Returns:** [SceneBuilder](../../../com.aspose.cad.fileformats.glb.scenes/scenebuilder/)[]

### loadAllScenes(String, ReadSettings) {#loadallscenes_1}

```java
public static SceneBuilder[] loadAllScenes(String filePath, ReadSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String |  |
| settings | ReadSettings |  |

**Returns:** [SceneBuilder](../../../com.aspose.cad.fileformats.glb.scenes/scenebuilder/)[]

### loadDefaultScene(String) {#loaddefaultscene}

```java
public static SceneBuilder loadDefaultScene(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String |  |

**Returns:** [SceneBuilder](../../../com.aspose.cad.fileformats.glb.scenes/scenebuilder/)

### loadDefaultScene(String, ReadSettings) {#loaddefaultscene_1}

```java
public static SceneBuilder loadDefaultScene(String filePath, ReadSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String |  |
| settings | ReadSettings |  |

**Returns:** [SceneBuilder](../../../com.aspose.cad.fileformats.glb.scenes/scenebuilder/)

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### toGltf2() {#togltf2}

Converts this [`SceneBuilder`](../scenebuilder/) instance into a [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) instance.

```java
public final GlbData toGltf2()
```

**Returns:** A new [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) instance.

### toGltf2(SceneBuilderSchema2Settings) {#togltf2_1}

Converts this [`SceneBuilder`](../scenebuilder/) instance into a [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) instance.

```java
public final GlbData toGltf2(SceneBuilderSchema2Settings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| settings | SceneBuilderSchema2Settings | Conversion settings. |

**Returns:** A new [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) instance.

### toGltf2(IGenericEnumerable&lt;SceneBuilder&gt;, SceneBuilderSchema2Settings) {#togltf2_2}

Converts a collection of [`SceneBuilder`](../scenebuilder/) instances to a single [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) instance.

```java
public static GlbData toGltf2(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<SceneBuilder> srcScenes, SceneBuilderSchema2Settings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| srcScenes | IGenericEnumerable<SceneBuilder> | A collection of scenes |
| settings | SceneBuilderSchema2Settings | Conversion settings. |

**Returns:** A new [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) instance.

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

* class [BaseBuilder](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/)
* namespace [com.aspose.cad.fileformats.glb.scenes](../../com.aspose.cad.fileformats.glb.scenes/)
* assembly [Aspose.CAD](../../)

