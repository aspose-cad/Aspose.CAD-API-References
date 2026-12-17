---
title: "GlbData Class"
linktitle: "GlbData"
articleTitle: "GlbData"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.GlbData class. The root object for a glTF asset."
type: docs
weight: 200
url: "/java/com.aspose.cad.fileformats.glb/glbdata/"
keywords: "GlbData, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## GlbData class

The root object for a glTF asset.

```java
public class GlbData extends ExtraProperties implements com.aspose.cad_internal.fileformats.glb.IConvertibleToGltf2
```

## Methods

| Name | Description |
| --- | --- |
| [applyBasisTransform](#applybasistransform)(Matrix4x4) |  |
| [applyBasisTransform](#applybasistransform_1)(Matrix4x4, String) | Applies a world transform to all the scenes of the model. |
| [calcMinMaxPoints](#calcminmaxpoints)(Vector3[], Vector3[]) |  |
| [createAccessor](#createaccessor)() |  |
| [createAccessor](#createaccessor_1)(String) | Creates a new [`Accessor`](../accessor/) instance and adds it to `GLTF.Schema2.ModelRoot.LogicalAccessors`. |
| [createAnimation](#createanimation)() |  |
| [createAnimation](#createanimation_1)(String) | Creates a new [`Animation`](../animation/) instance and adds it to `GlbData.LogicalAnimations`([`GlbData.getLogicalAnimations()`](./getlogicalanimations/)). |
| [createBuffer](#createbuffer)(int) | Creates a new [`Buffer`](../buffer/) instance and adds it to `GlbData.LogicalBuffers`([`GlbData.getLogicalBuffers()`](./getlogicalbuffers/)). |
| [createBufferView](#createbufferview)(int) |  |
| [createBufferView](#createbufferview_1)(int, int) |  |
| [createBufferView](#createbufferview_2)(int, int, Nullable&lt;BufferMode&gt;) |  |
| [createCamera](#createcamera)() |  |
| [createCamera](#createcamera_1)(String) | Creates a new [`Camera`](../camera/) instance. and appends it to `GlbData.LogicalCameras`([`GlbData.getLogicalCameras()`](./getlogicalcameras/)). |
| [createImage](#createimage)() |  |
| [createImage](#createimage_1)(String) | Creates a new `Image` instance. and appends it to `GlbData.LogicalImages`([`GlbData.getLogicalImages()`](./getlogicalimages/)). |
| [createLogicalNode](#createlogicalnode)() |  |
| [createMaterial](#creatematerial)() |  |
| [createMaterial](#creatematerial_1)(String) | Creates a new [`Material`](../material/) instance and appends it to `GlbData.LogicalMaterials`([`GlbData.getLogicalMaterials()`](./getlogicalmaterials/)). |
| [createMesh](#createmesh)() |  |
| [createMesh](#createmesh_1)(String) | Creates a new [`Mesh`](../mesh/) instance and appends it to `GlbData.LogicalMeshes`([`GlbData.getLogicalMeshes()`](./getlogicalmeshes/)). |
| static [createModel](#createmodel)() | Creates a new `GlbData` instance. |
| [createPunctualLight](#createpunctuallight)(PunctualLightType) | Creates a new [`PunctualLight`](../punctuallight/) instance and adds it to `GlbData.LogicalPunctualLights`([`GlbData.getLogicalPunctualLights()`](./getlogicalpunctuallights/)). |
| [createPunctualLight](#createpunctuallight_1)(String, PunctualLightType) | Creates a new [`PunctualLight`](../punctuallight/) instance. and adds it to `GlbData.LogicalPunctualLights`([`GlbData.getLogicalPunctualLights()`](./getlogicalpunctuallights/)). |
| [createSkin](#createskin)() |  |
| [createSkin](#createskin_1)(String) | Creates a new [`Skin`](../skin/) instance and adds it to `GlbData.LogicalSkins`([`GlbData.getLogicalSkins()`](./getlogicalskins/)). |
| [deepClone](#deepclone)() | Creates a complete clone of this `GlbData` instance. |
| [equals](#equals)(Object) |  |
| [getAsset](#getasset)() |  |
| [getClass](#getclass)() |  |
| [getDefaultScene](#getdefaultscene)() |  |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtensionsRequired](#getextensionsrequired)() |  |
| [getExtensionsUsed](#getextensionsused)() |  |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getIncompatibleExtensions](#getincompatibleextensions)() |  |
| [getJSON](#getjson)(boolean) | Deprecated. Use GetJsonPreview |
| [getJsonPreview](#getjsonpreview)() | Returns the JSON document of this `GlbData`. |
| [getLogicalAccessors](#getlogicalaccessors)() |  |
| [getLogicalAnimations](#getlogicalanimations)() |  |
| [getLogicalBufferViews](#getlogicalbufferviews)() |  |
| [getLogicalBuffers](#getlogicalbuffers)() |  |
| [getLogicalCameras](#getlogicalcameras)() |  |
| [getLogicalImages](#getlogicalimages)() |  |
| [getLogicalMaterials](#getlogicalmaterials)() |  |
| [getLogicalMeshes](#getlogicalmeshes)() |  |
| [getLogicalNodes](#getlogicalnodes)() |  |
| [getLogicalPunctualLights](#getlogicalpunctuallights)() | Returns A collection of [`PunctualLight`](../punctuallight/) instances. |
| [getLogicalScenes](#getlogicalscenes)() |  |
| [getLogicalSkins](#getlogicalskins)() |  |
| [getLogicalTextureSamplers](#getlogicaltexturesamplers)() |  |
| [getLogicalTextures](#getlogicaltextures)() |  |
| [getMeshQuantizationAllowed](#getmeshquantizationallowed)() |  |
| static [getSatellitePaths](#getsatellitepaths)(String) | Returns the list of satellite / dependency files for a given glTF file. This includes binary blobs and texture images. |
| [hashCode](#hashcode)() |  |
| [isolateMemory](#isolatememory)() | Refreshes all internal memory buffers. |
| static [load](#load)(InputStream, ReadSettings) |  |
| static [loadGlbImage](#loadglbimage)(String) |  |
| static [loadGlbImage](#loadglbimage_1)(String, ReadSettings) | Reads a `GlbData` instance from a path pointing to a GLB or a GLTF file |
| [mergeBuffers](#mergebuffers)() | Merges all the `GlbData.LogicalBuffers`([`GlbData.getLogicalBuffers()`](./getlogicalbuffers/)) instances into a single big one. |
| [mergeBuffers](#mergebuffers_1)(int) | Merges all the `GlbData.LogicalBuffers`([`GlbData.getLogicalBuffers()`](./getlogicalbuffers/)) instances into buffers of `maxSize` size. |
| [mergeImages](#mergeimages)() | Transfers all the `GlbData.LogicalImages`([`GlbData.getLogicalImages()`](./getlogicalimages/)) content into [`BufferView`](../bufferview/) instances |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [parseGLB](#parseglb)(ArraySegment&lt;Byte&gt;) |  |
| static [parseGLB](#parseglb_1)(ArraySegment&lt;Byte&gt;, ReadSettings) | Parses a `GlbData` instance from a `byte` array representing a GLB file |
| static [readGLB](#readglb)(InputStream, ReadSettings) | Reads a `GlbData` instance from a InputStream representing a GLB file |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| [save](#save)(String) |  |
| [save](#save_1)(String, WriteSettings) | Writes this `GlbData` to a file in GLTF or GLB based on the extension of `filePath`. |
| [saveGLB](#saveglb)(String) |  |
| [saveGLB](#saveglb_1)(String, WriteSettings) | Writes this `GlbData` to a file in GLB format. |
| [saveGLTF](#savegltf)(String) |  |
| [saveGLTF](#savegltf_1)(String, WriteSettings) | Writes this `GlbData` to a file in GLTF format. |
| [saveGLTF](#savegltf_2)(OutputStream, OutputStream, OutputStream, String, WriteSettings) |  |
| [saveGlbImage](#saveglbimage)(OutputStream, WriteSettings) |  |
| [saveGltfImage](#savegltfimage)(OutputStream, WriteSettings) |  |
| [setDefaultScene](#setdefaultscene)(Scene) |  |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [toGltf2](#togltf2)() |  |
| [toString](#tostring)() |  |
| [useBuffer](#usebuffer)(byte[]) | Creates or reuses a [`Buffer`](../buffer/) instance at `GlbData.LogicalBuffers`([`GlbData.getLogicalBuffers()`](./getlogicalbuffers/)). |
| [useBuffer](#usebuffer_1)(Byte[]) |  |
| [useBufferView](#usebufferview)(ArraySegment&lt;Byte&gt;) |  |
| [useBufferView](#usebufferview_1)(ArraySegment&lt;Byte&gt;, int) |  |
| [useBufferView](#usebufferview_2)(ArraySegment&lt;Byte&gt;, int, Nullable&lt;BufferMode&gt;) | Creates or reuses a [`BufferView`](../bufferview/) instance at `GlbData.LogicalBufferViews`([`GlbData.getLogicalBufferViews()`](./getlogicalbufferviews/)). |
| [useBufferView](#usebufferview_3)(byte[]) |  |
| [useBufferView](#usebufferview_4)(byte[], int) |  |
| [useBufferView](#usebufferview_5)(byte[], int, Nullable&lt;Integer&gt;) |  |
| [useBufferView](#usebufferview_6)(byte[], int, Nullable&lt;Integer&gt;, int) |  |
| [useBufferView](#usebufferview_7)(byte[], int, Nullable&lt;Integer&gt;, int, Nullable&lt;BufferMode&gt;) | Creates or reuses a [`BufferView`](../bufferview/) instance at `GlbData.LogicalBufferViews`([`GlbData.getLogicalBufferViews()`](./getlogicalbufferviews/)). |
| [useBufferView](#usebufferview_8)(Buffer) |  |
| [useBufferView](#usebufferview_9)(Buffer, int) |  |
| [useBufferView](#usebufferview_10)(Buffer, int, Nullable&lt;Integer&gt;) |  |
| [useBufferView](#usebufferview_11)(Buffer, int, Nullable&lt;Integer&gt;, int) |  |
| [useBufferView](#usebufferview_12)(Buffer, int, Nullable&lt;Integer&gt;, int, Nullable&lt;BufferMode&gt;) | Creates or reuses a [`BufferView`](../bufferview/) instance at `GlbData.LogicalBufferViews`([`GlbData.getLogicalBufferViews()`](./getlogicalbufferviews/)). |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [useImage](#useimage)(MemoryImage) | Creates or reuses a `Image` instance. |
| [useScene](#usescene)(int) | Creates or reuses a [`Scene`](../scene/) instance at `GlbData.LogicalScenes`([`GlbData.getLogicalScenes()`](./getlogicalscenes/)). |
| [useScene](#usescene_1)(String) | Creates or reuses a [`Scene`](../scene/) instance that has the same `name` at `GlbData.LogicalScenes`([`GlbData.getLogicalScenes()`](./getlogicalscenes/)). |
| [useTexture](#usetexture)(ImageGlb) |  |
| [useTexture](#usetexture_1)(ImageGlb, TextureSampler) | Creates or reuses a [`Texture`](../texture/) instance at `GlbData.LogicalTextures`([`GlbData.getLogicalTextures()`](./getlogicaltextures/)). |
| [useTexture](#usetexture_2)(ImageGlb, ImageGlb) |  |
| [useTexture](#usetexture_3)(ImageGlb, ImageGlb, TextureSampler) | Creates or reuses a [`Texture`](../texture/) instance at `GlbData.LogicalTextures`([`GlbData.getLogicalTextures()`](./getlogicaltextures/)). |
| [useTextureSampler](#usetexturesampler)(TextureWrapMode, TextureWrapMode, TextureMipMapFilter, TextureInterpolationFilter) | Creates or reuses a [`TextureSampler`](../texturesampler/) instance at `GlbData.LogicalTextureSamplers`([`GlbData.getLogicalTextureSamplers()`](./getlogicaltexturesamplers/)). |
| static [validate](#validate)(String) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeGLB](#writeglb)() |  |
| [writeGLB](#writeglb_1)(WriteSettings) | Writes this `GlbData` to a `byte` array in GLB format. |
| [writeGLB](#writeglb_2)(OutputStream, WriteSettings) | Writes this `GlbData` to a InputStream in GLB format. |

### applyBasisTransform(Matrix4x4) {#applybasistransform}

```java
public final void applyBasisTransform(Matrix4x4 basisTransform)
```

| Parameter | Type | Description |
| --- | --- | --- |
| basisTransform | Matrix4x4 |  |

### applyBasisTransform(Matrix4x4, String) {#applybasistransform_1}

Applies a world transform to all the scenes of the model.

```java
public final void applyBasisTransform(Matrix4x4 basisTransform, String basisNodeName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| basisTransform | Matrix4x4 | The transform to apply. |
| basisNodeName | String | The name of the new root node, if it needs to be created. |

### calcMinMaxPoints(Vector3[], Vector3[]) {#calcminmaxpoints}

```java
public final void calcMinMaxPoints(Vector3[] min, Vector3[] max)
```

| Parameter | Type | Description |
| --- | --- | --- |
| min | Vector3[] |  |
| max | Vector3[] |  |

### createAccessor() {#createaccessor}

```java
public final Accessor createAccessor()
```

**Returns:** [Accessor](../../../com.aspose.cad.fileformats.glb/accessor/)

### createAccessor(String) {#createaccessor_1}

Creates a new [`Accessor`](../accessor/) instance
and adds it to `GLTF.Schema2.ModelRoot.LogicalAccessors`.

```java
public final Accessor createAccessor(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of the instance. |

**Returns:** A [`Accessor`](../accessor/) instance.

### createAnimation() {#createanimation}

```java
public final Animation createAnimation()
```

**Returns:** [Animation](../../../com.aspose.cad.fileformats.glb/animation/)

### createAnimation(String) {#createanimation_1}

Creates a new [`Animation`](../animation/) instance and adds it to `GlbData.LogicalAnimations`([`GlbData.getLogicalAnimations()`](./getlogicalanimations/)).

```java
public final Animation createAnimation(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of the instance. |

**Returns:** A [`Animation`](../animation/) instance.

### createBuffer(int) {#createbuffer}

Creates a new [`Buffer`](../buffer/) instance
and adds it to `GlbData.LogicalBuffers`([`GlbData.getLogicalBuffers()`](./getlogicalbuffers/)).

```java
public final Buffer createBuffer(int byteCount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| byteCount | int | the size of the buffer, in bytes. |

**Returns:** A [`Buffer`](../buffer/) instance.

### createBufferView(int) {#createbufferview}

```java
public final BufferView createBufferView(int byteSize)
```

| Parameter | Type | Description |
| --- | --- | --- |
| byteSize | int |  |

**Returns:** [BufferView](../../../com.aspose.cad.fileformats.glb/bufferview/)

### createBufferView(int, int) {#createbufferview_1}

```java
public final BufferView createBufferView(int byteSize, int byteStride)
```

| Parameter | Type | Description |
| --- | --- | --- |
| byteSize | int |  |
| byteStride | int |  |

**Returns:** [BufferView](../../../com.aspose.cad.fileformats.glb/bufferview/)

### createBufferView(int, int, Nullable&lt;BufferMode&gt;) {#createbufferview_2}

```java
public final BufferView createBufferView(int byteSize, int byteStride, com.aspose.ms.System.Nullable<BufferMode> target)
```

| Parameter | Type | Description |
| --- | --- | --- |
| byteSize | int |  |
| byteStride | int |  |
| target | Nullable<BufferMode> |  |

**Returns:** [BufferView](../../../com.aspose.cad.fileformats.glb/bufferview/)

### createCamera() {#createcamera}

```java
public final Camera createCamera()
```

**Returns:** [Camera](../../../com.aspose.cad.fileformats.glb/camera/)

### createCamera(String) {#createcamera_1}

Creates a new [`Camera`](../camera/) instance.
and appends it to `GlbData.LogicalCameras`([`GlbData.getLogicalCameras()`](./getlogicalcameras/)).

```java
public final Camera createCamera(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of the instance. |

**Returns:** A [`Camera`](../camera/) instance.

### createImage() {#createimage}

```java
public final ImageGlb createImage()
```

**Returns:** [ImageGlb](../../../com.aspose.cad.fileformats.glb/imageglb/)

### createImage(String) {#createimage_1}

Creates a new `Image` instance.
and appends it to `GlbData.LogicalImages`([`GlbData.getLogicalImages()`](./getlogicalimages/)).

```java
public final ImageGlb createImage(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of the instance. |

**Returns:** A `Image` instance.

### createLogicalNode() {#createlogicalnode}

```java
public final Node createLogicalNode()
```

**Returns:** [Node](../../../com.aspose.cad.fileformats.glb/node/)

### createMaterial() {#creatematerial}

```java
public final Material createMaterial()
```

**Returns:** [Material](../../../com.aspose.cad.fileformats.glb/material/)

### createMaterial(String) {#creatematerial_1}

Creates a new [`Material`](../material/) instance and appends it to `GlbData.LogicalMaterials`([`GlbData.getLogicalMaterials()`](./getlogicalmaterials/)).

```java
public final Material createMaterial(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of the instance. |

**Returns:** A [`Material`](../material/) instance.

### createMesh() {#createmesh}

```java
public final Mesh createMesh()
```

**Returns:** [Mesh](../../../com.aspose.cad.fileformats.glb/mesh/)

### createMesh(String) {#createmesh_1}

Creates a new [`Mesh`](../mesh/) instance
and appends it to `GlbData.LogicalMeshes`([`GlbData.getLogicalMeshes()`](./getlogicalmeshes/)).

```java
public final Mesh createMesh(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of the instance. |

**Returns:** A [`Mesh`](../mesh/) instance.

### createModel() {#createmodel}

Creates a new [`GlbData`](../glbdata/) instance.

```java
public static GlbData createModel()
```

**Returns:** A [`GlbData`](../glbdata/) instance.

### createPunctualLight(PunctualLightType) {#createpunctuallight}

Creates a new [`PunctualLight`](../punctuallight/) instance and
adds it to `GlbData.LogicalPunctualLights`([`GlbData.getLogicalPunctualLights()`](./getlogicalpunctuallights/)).

```java
public final PunctualLight createPunctualLight(PunctualLightType lightType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| lightType | PunctualLightType | A value of [`PunctualLightType`](../punctuallighttype/) describing the type of light to create. |

**Returns:** A [`PunctualLight`](../punctuallight/) instance.

### createPunctualLight(String, PunctualLightType) {#createpunctuallight_1}

Creates a new [`PunctualLight`](../punctuallight/) instance.
and adds it to `GlbData.LogicalPunctualLights`([`GlbData.getLogicalPunctualLights()`](./getlogicalpunctuallights/)).

```java
public final PunctualLight createPunctualLight(String name, PunctualLightType lightType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of the instance. |
| lightType | PunctualLightType | A value of [`PunctualLightType`](../punctuallighttype/) describing the type of light to create. |

**Returns:** A [`PunctualLight`](../punctuallight/) instance.

### createSkin() {#createskin}

```java
public final Skin createSkin()
```

**Returns:** [Skin](../../../com.aspose.cad.fileformats.glb/skin/)

### createSkin(String) {#createskin_1}

Creates a new [`Skin`](../skin/) instance
and adds it to `GlbData.LogicalSkins`([`GlbData.getLogicalSkins()`](./getlogicalskins/)).

```java
public final Skin createSkin(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of the instance. |

**Returns:** A [`Skin`](../skin/) instance.

### deepClone() {#deepclone}

Creates a complete clone of this [`GlbData`](../glbdata/) instance.

```java
public final GlbData deepClone()
```

**Returns:** A new [`GlbData`](../glbdata/) instance.

Deep cloning is performed as a brute force operation; by serializing
the whole model to GLTF into memory, and then deserializing it back to DOM.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAsset() {#getasset}

```java
public final Asset getAsset()
```

**Returns:** [Asset](../../../com.aspose.cad.fileformats.glb/asset/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDefaultScene() {#getdefaultscene}

```java
public final Scene getDefaultScene()
```

**Returns:** [Scene](../../../com.aspose.cad.fileformats.glb/scene/)

### getExtensionsRequired() {#getextensionsrequired}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerable<String> getExtensionsRequired()
```

**Returns:** IGenericEnumerable<[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)>

### getExtensionsUsed() {#getextensionsused}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerable<String> getExtensionsUsed()
```

**Returns:** IGenericEnumerable<[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)>

### getIncompatibleExtensions() {#getincompatibleextensions}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericEnumerable<String> getIncompatibleExtensions()
```

**Returns:** IGenericEnumerable<[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)>

### getJSON(boolean) {#getjson}

Deprecated. Use GetJsonPreview

```java
public final String getJSON(boolean indented)
```

| Parameter | Type | Description |
| --- | --- | --- |
| indented | boolean |  |

**Returns:** the value returned by this method.

### getJsonPreview() {#getjsonpreview}

Returns the JSON document of this [`GlbData`](../glbdata/).

```java
public final String getJsonPreview()
```

**Returns:** A JSON content.

⚠ Beware: this method serializes the current model into a json, without taking care of the binary buffers,
so the produced json might not be usable!

### getLogicalAccessors() {#getlogicalaccessors}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<Accessor> getLogicalAccessors()
```

**Returns:** IGenericList<[Accessor](../../../com.aspose.cad.fileformats.glb/accessor/)>

### getLogicalAnimations() {#getlogicalanimations}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<Animation> getLogicalAnimations()
```

**Returns:** IGenericList<[Animation](../../../com.aspose.cad.fileformats.glb/animation/)>

### getLogicalBufferViews() {#getlogicalbufferviews}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<BufferView> getLogicalBufferViews()
```

**Returns:** IGenericList<[BufferView](../../../com.aspose.cad.fileformats.glb/bufferview/)>

### getLogicalBuffers() {#getlogicalbuffers}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<Buffer> getLogicalBuffers()
```

**Returns:** IGenericList<[Buffer](../../../com.aspose.cad.fileformats.glb/buffer/)>

### getLogicalCameras() {#getlogicalcameras}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<Camera> getLogicalCameras()
```

**Returns:** IGenericList<[Camera](../../../com.aspose.cad.fileformats.glb/camera/)>

### getLogicalImages() {#getlogicalimages}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<ImageGlb> getLogicalImages()
```

**Returns:** IGenericList<[ImageGlb](../../../com.aspose.cad.fileformats.glb/imageglb/)>

### getLogicalMaterials() {#getlogicalmaterials}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<Material> getLogicalMaterials()
```

**Returns:** IGenericList<[Material](../../../com.aspose.cad.fileformats.glb/material/)>

### getLogicalMeshes() {#getlogicalmeshes}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<Mesh> getLogicalMeshes()
```

**Returns:** IGenericList<[Mesh](../../../com.aspose.cad.fileformats.glb/mesh/)>

### getLogicalNodes() {#getlogicalnodes}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<Node> getLogicalNodes()
```

**Returns:** IGenericList<[Node](../../../com.aspose.cad.fileformats.glb/node/)>

### getLogicalPunctualLights() {#getlogicalpunctuallights}

Returns A collection of [`PunctualLight`](../punctuallight/) instances.

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<PunctualLight> getLogicalPunctualLights()
```

**Returns:** a collection of [`PunctualLight`](../punctuallight/) instances.

### getLogicalScenes() {#getlogicalscenes}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<Scene> getLogicalScenes()
```

**Returns:** IGenericList<[Scene](../../../com.aspose.cad.fileformats.glb/scene/)>

### getLogicalSkins() {#getlogicalskins}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<Skin> getLogicalSkins()
```

**Returns:** IGenericList<[Skin](../../../com.aspose.cad.fileformats.glb/skin/)>

### getLogicalTextureSamplers() {#getlogicaltexturesamplers}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<TextureSampler> getLogicalTextureSamplers()
```

**Returns:** IGenericList<[TextureSampler](../../../com.aspose.cad.fileformats.glb/texturesampler/)>

### getLogicalTextures() {#getlogicaltextures}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<Texture> getLogicalTextures()
```

**Returns:** IGenericList<[Texture](../../../com.aspose.cad.fileformats.glb/texture/)>

### getMeshQuantizationAllowed() {#getmeshquantizationallowed}

```java
public final boolean getMeshQuantizationAllowed()
```

**Returns:** boolean

### getSatellitePaths(String) {#getsatellitepaths}

Returns the list of satellite / dependency files for a given glTF file.
This includes binary blobs and texture images.

```java
public static String[] getSatellitePaths(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A valid file path. |

**Returns:** A list of relative file paths, as found in the file.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isolateMemory() {#isolatememory}

Refreshes all internal memory buffers.

[`Buffer`](../buffer/) instances can be created using external `byte` arrays, which
can potentially be shared with other instances. Editing these arrays directly can lead to data
corruption.
This method refreshes all internal memory buffers, by copying the data into newly allocated
buffers. This ensures that at this point, all memory buffers are not shared and of exclusive
use of this [`GlbData`](../glbdata/) instance.

```java
public final void isolateMemory()
```

### load(InputStream, ReadSettings) {#load}

```java
public static GlbData load(InputStream stream, ReadSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream |  |
| settings | ReadSettings |  |

**Returns:** [GlbData](../../../com.aspose.cad.fileformats.glb/glbdata/)

### loadGlbImage(String) {#loadglbimage}

```java
public static GlbData loadGlbImage(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String |  |

**Returns:** [GlbData](../../../com.aspose.cad.fileformats.glb/glbdata/)

### loadGlbImage(String, ReadSettings) {#loadglbimage_1}

Reads a [`GlbData`](../glbdata/) instance from a path pointing to a GLB or a GLTF file

```java
public static GlbData loadGlbImage(String filePath, ReadSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A valid file path. |
| settings | ReadSettings | Optional settings. |

**Returns:** A [`GlbData`](../glbdata/) instance.

### mergeBuffers() {#mergebuffers}

Merges all the `GlbData.LogicalBuffers`([`GlbData.getLogicalBuffers()`](./getlogicalbuffers/)) instances into a single big one.

```java
public final void mergeBuffers()
```

| Exception | Condition |
| --- | --- |
| InvalidOperationException | .Net arrays have an upper limit of 2Gb, so this is the biggest a buffer can normally grow, so attempting to merge buffers that sum more than 2Gb will throw this exception. |

### mergeBuffers(int) {#mergebuffers_1}

Merges all the `GlbData.LogicalBuffers`([`GlbData.getLogicalBuffers()`](./getlogicalbuffers/)) instances into buffers of `maxSize` size.

```java
public final void mergeBuffers(int maxSize)
```

| Parameter | Type | Description |
| --- | --- | --- |
| maxSize | int | The maximum size of each buffer. Notice that if a single BufferView is larger than `maxSize`, that buffer will be also larger. |

### mergeImages() {#mergeimages}

Transfers all the `GlbData.LogicalImages`([`GlbData.getLogicalImages()`](./getlogicalimages/)) content into [`BufferView`](../bufferview/) instances

Images can be stored in three different ways:
- As satellite files.
- Embedded as MIME64 into the JSON document
- Referenced with [`BufferView`](../bufferview/)
This call ensures all images will be internalized as [`BufferView`](../bufferview/) instances.
This action cannot be reversed.

```java
public final void mergeImages()
```

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### parseGLB(ArraySegment&lt;Byte&gt;) {#parseglb}

```java
public static GlbData parseGLB(com.aspose.ms.System.ArraySegment<Byte> glb)
```

| Parameter | Type | Description |
| --- | --- | --- |
| glb | ArraySegment<Byte> |  |

**Returns:** [GlbData](../../../com.aspose.cad.fileformats.glb/glbdata/)

### parseGLB(ArraySegment&lt;Byte&gt;, ReadSettings) {#parseglb_1}

Parses a [`GlbData`](../glbdata/) instance from a `byte` array representing a GLB file

```java
public static GlbData parseGLB(com.aspose.ms.System.ArraySegment<Byte> glb, ReadSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| glb | ArraySegment<Byte> | A `byte` array representing a GLB file |
| settings | ReadSettings | Optional settings. |

**Returns:** A [`GlbData`](../glbdata/) instance.

### readGLB(InputStream, ReadSettings) {#readglb}

Reads a [`GlbData`](../glbdata/) instance from a [InputStream](http://docs.oracle.com/javase/7/docs/api/java/io/InputStream.html?is-external=true) representing a GLB file

```java
public static GlbData readGLB(InputStream stream, ReadSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | The source InputStream . |
| settings | ReadSettings | Optional settings. |

**Returns:** A [`GlbData`](../glbdata/) instance.

### save(String) {#save}

```java
public final void save(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String |  |

### save(String, WriteSettings) {#save_1}

Writes this [`GlbData`](../glbdata/) to a file in GLTF or GLB based on the extension of `filePath`.

```java
public final void save(String filePath, WriteSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A valid file path to write to. |
| settings | WriteSettings | Optional settings. |

### saveGLB(String) {#saveglb}

```java
public final void saveGLB(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String |  |

### saveGLB(String, WriteSettings) {#saveglb_1}

Writes this [`GlbData`](../glbdata/) to a file in GLB format.

```java
public final void saveGLB(String filePath, WriteSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A valid file path to write to. |
| settings | WriteSettings | Optional settings. |

### saveGLTF(String) {#savegltf}

```java
public final void saveGLTF(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String |  |

### saveGLTF(String, WriteSettings) {#savegltf_1}

Writes this [`GlbData`](../glbdata/) to a file in GLTF format.

```java
public final void saveGLTF(String filePath, WriteSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A valid file path to write to. |
| settings | WriteSettings | Optional settings. |

### saveGLTF(OutputStream, OutputStream, OutputStream, String, WriteSettings) {#savegltf_2}

```java
public final void saveGLTF(OutputStream stream, OutputStream gltfStream, OutputStream binStream, String name, WriteSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | OutputStream |  |
| gltfStream | OutputStream |  |
| binStream | OutputStream |  |
| name | String |  |
| settings | WriteSettings |  |

### saveGlbImage(OutputStream, WriteSettings) {#saveglbimage}

```java
public final void saveGlbImage(OutputStream stream, WriteSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | OutputStream |  |
| settings | WriteSettings |  |

### saveGltfImage(OutputStream, WriteSettings) {#savegltfimage}

```java
public final void saveGltfImage(OutputStream stream, WriteSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | OutputStream |  |
| settings | WriteSettings |  |

### setDefaultScene(Scene) {#setdefaultscene}

```java
public final void setDefaultScene(Scene value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Scene |  |

### toGltf2() {#togltf2}

```java
public final GlbData toGltf2()
```

**Returns:** [GlbData](../../../com.aspose.cad.fileformats.glb/glbdata/)

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### useBuffer(byte[]) {#usebuffer}

Creates or reuses a [`Buffer`](../buffer/) instance
at `GlbData.LogicalBuffers`([`GlbData.getLogicalBuffers()`](./getlogicalbuffers/)).

```java
public final Buffer useBuffer(byte[] content)
```

| Parameter | Type | Description |
| --- | --- | --- |
| content | byte[] | the byte array to be wrapped as a buffer |

**Returns:** A [`Buffer`](../buffer/) instance.

### useBuffer(Byte[]) {#usebuffer_1}

```java
public final Buffer useBuffer(Byte[] boxedContent)
```

| Parameter | Type | Description |
| --- | --- | --- |
| boxedContent | Byte[] |  |

**Returns:** [Buffer](../../../com.aspose.cad.fileformats.glb/buffer/)

### useBufferView(ArraySegment&lt;Byte&gt;) {#usebufferview}

```java
public final BufferView useBufferView(com.aspose.ms.System.ArraySegment<Byte> data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | ArraySegment<Byte> |  |

**Returns:** [BufferView](../../../com.aspose.cad.fileformats.glb/bufferview/)

### useBufferView(ArraySegment&lt;Byte&gt;, int) {#usebufferview_1}

```java
public final BufferView useBufferView(com.aspose.ms.System.ArraySegment<Byte> data, int byteStride)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | ArraySegment<Byte> |  |
| byteStride | int |  |

**Returns:** [BufferView](../../../com.aspose.cad.fileformats.glb/bufferview/)

### useBufferView(ArraySegment&lt;Byte&gt;, int, Nullable&lt;BufferMode&gt;) {#usebufferview_2}

Creates or reuses a [`BufferView`](../bufferview/) instance
at `GlbData.LogicalBufferViews`([`GlbData.getLogicalBufferViews()`](./getlogicalbufferviews/)).

```java
public final BufferView useBufferView(com.aspose.ms.System.ArraySegment<Byte> data, int byteStride, com.aspose.ms.System.Nullable<BufferMode> target)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | ArraySegment<Byte> | The array range to wrap. |
| byteStride | int | For strided vertex buffers, it must be a value multiple of 4, 0 otherwise |
| target | Nullable<BufferMode> | The type hardware device buffer, or null |

**Returns:** A [`BufferView`](../bufferview/) instance.

### useBufferView(byte[]) {#usebufferview_3}

```java
public final BufferView useBufferView(byte[] buffer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | byte[] |  |

**Returns:** [BufferView](../../../com.aspose.cad.fileformats.glb/bufferview/)

### useBufferView(byte[], int) {#usebufferview_4}

```java
public final BufferView useBufferView(byte[] buffer, int byteOffset)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | byte[] |  |
| byteOffset | int |  |

**Returns:** [BufferView](../../../com.aspose.cad.fileformats.glb/bufferview/)

### useBufferView(byte[], int, Nullable&lt;Integer&gt;) {#usebufferview_5}

```java
public final BufferView useBufferView(byte[] buffer, int byteOffset, com.aspose.ms.System.Nullable<Integer> byteLength)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | byte[] |  |
| byteOffset | int |  |
| byteLength | Nullable<Integer> |  |

**Returns:** [BufferView](../../../com.aspose.cad.fileformats.glb/bufferview/)

### useBufferView(byte[], int, Nullable&lt;Integer&gt;, int) {#usebufferview_6}

```java
public final BufferView useBufferView(byte[] buffer, int byteOffset, com.aspose.ms.System.Nullable<Integer> byteLength, int byteStride)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | byte[] |  |
| byteOffset | int |  |
| byteLength | Nullable<Integer> |  |
| byteStride | int |  |

**Returns:** [BufferView](../../../com.aspose.cad.fileformats.glb/bufferview/)

### useBufferView(byte[], int, Nullable&lt;Integer&gt;, int, Nullable&lt;BufferMode&gt;) {#usebufferview_7}

Creates or reuses a [`BufferView`](../bufferview/) instance
at `GlbData.LogicalBufferViews`([`GlbData.getLogicalBufferViews()`](./getlogicalbufferviews/)).

```java
public final BufferView useBufferView(byte[] buffer, int byteOffset, com.aspose.ms.System.Nullable<Integer> byteLength, int byteStride, com.aspose.ms.System.Nullable<BufferMode> target)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | byte[] | The array to wrap. |
| byteOffset | int | The zero-based index of the first Byte in `buffer` |
| byteLength | Nullable<Integer> | The number of elements in `buffer` |
| byteStride | int | For strided vertex buffers, it must be a value multiple of 4, 0 otherwise |
| target | Nullable<BufferMode> | The type hardware device buffer, or null |

**Returns:** A [`BufferView`](../bufferview/) instance.

### useBufferView(Buffer) {#usebufferview_8}

```java
public final BufferView useBufferView(Buffer buffer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | Buffer |  |

**Returns:** [BufferView](../../../com.aspose.cad.fileformats.glb/bufferview/)

### useBufferView(Buffer, int) {#usebufferview_9}

```java
public final BufferView useBufferView(Buffer buffer, int byteOffset)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | Buffer |  |
| byteOffset | int |  |

**Returns:** [BufferView](../../../com.aspose.cad.fileformats.glb/bufferview/)

### useBufferView(Buffer, int, Nullable&lt;Integer&gt;) {#usebufferview_10}

```java
public final BufferView useBufferView(Buffer buffer, int byteOffset, com.aspose.ms.System.Nullable<Integer> byteLength)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | Buffer |  |
| byteOffset | int |  |
| byteLength | Nullable<Integer> |  |

**Returns:** [BufferView](../../../com.aspose.cad.fileformats.glb/bufferview/)

### useBufferView(Buffer, int, Nullable&lt;Integer&gt;, int) {#usebufferview_11}

```java
public final BufferView useBufferView(Buffer buffer, int byteOffset, com.aspose.ms.System.Nullable<Integer> byteLength, int byteStride)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | Buffer |  |
| byteOffset | int |  |
| byteLength | Nullable<Integer> |  |
| byteStride | int |  |

**Returns:** [BufferView](../../../com.aspose.cad.fileformats.glb/bufferview/)

### useBufferView(Buffer, int, Nullable&lt;Integer&gt;, int, Nullable&lt;BufferMode&gt;) {#usebufferview_12}

Creates or reuses a [`BufferView`](../bufferview/) instance
at `GlbData.LogicalBufferViews`([`GlbData.getLogicalBufferViews()`](./getlogicalbufferviews/)).

```java
public final BufferView useBufferView(Buffer buffer, int byteOffset, com.aspose.ms.System.Nullable<Integer> byteLength, int byteStride, com.aspose.ms.System.Nullable<BufferMode> target)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | Buffer | The buffer to wrap. |
| byteOffset | int | The zero-based index of the first Byte in `buffer` |
| byteLength | Nullable<Integer> | The number of elements in `buffer` |
| byteStride | int | For strided vertex buffers, it must be a value multiple of 4, 0 otherwise |
| target | Nullable<BufferMode> | The type hardware device buffer, or null |

**Returns:** A [`BufferView`](../bufferview/) instance.

### useImage(MemoryImage) {#useimage}

Creates or reuses a `Image` instance.

```java
public final ImageGlb useImage(MemoryImage imageContent)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageContent | MemoryImage | An image encoded in PNG, JPEG or DDS |

**Returns:** A `Image` instance.

### useScene(int) {#usescene}

Creates or reuses a [`Scene`](../scene/) instance
at `GlbData.LogicalScenes`([`GlbData.getLogicalScenes()`](./getlogicalscenes/)).

```java
public final Scene useScene(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the [`Scene`](../scene/) in `GlbData.LogicalScenes`([`GlbData.getLogicalScenes()`](./getlogicalscenes/)). |

**Returns:** A [`Scene`](../scene/) instance.

### useScene(String) {#usescene_1}

Creates or reuses a [`Scene`](../scene/) instance that has the
same `name` at `GlbData.LogicalScenes`([`GlbData.getLogicalScenes()`](./getlogicalscenes/)).

```java
public final Scene useScene(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of the instance. |

**Returns:** A [`Scene`](../scene/) instance.

### useTexture(ImageGlb) {#usetexture}

```java
public final Texture useTexture(ImageGlb primary)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primary | ImageGlb |  |

**Returns:** [Texture](../../../com.aspose.cad.fileformats.glb/texture/)

### useTexture(ImageGlb, TextureSampler) {#usetexture_1}

Creates or reuses a [`Texture`](../texture/) instance
at `GlbData.LogicalTextures`([`GlbData.getLogicalTextures()`](./getlogicaltextures/)).

```java
public final Texture useTexture(ImageGlb primary, TextureSampler sampler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primary | ImageGlb | The source [`ImageGlb`](../imageglb/). |
| sampler | TextureSampler | The source [`TextureSampler`](../texturesampler/). |

**Returns:** A [`Texture`](../texture/) instance.

### useTexture(ImageGlb, ImageGlb) {#usetexture_2}

```java
public final Texture useTexture(ImageGlb primary, ImageGlb fallback)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primary | ImageGlb |  |
| fallback | ImageGlb |  |

**Returns:** [Texture](../../../com.aspose.cad.fileformats.glb/texture/)

### useTexture(ImageGlb, ImageGlb, TextureSampler) {#usetexture_3}

Creates or reuses a [`Texture`](../texture/) instance
at `GlbData.LogicalTextures`([`GlbData.getLogicalTextures()`](./getlogicaltextures/)).

```java
public final Texture useTexture(ImageGlb primary, ImageGlb fallback, TextureSampler sampler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primary | ImageGlb | The source [`ImageGlb`](../imageglb/). |
| fallback | ImageGlb | The source [`ImageGlb`](../imageglb/). |
| sampler | TextureSampler | The source [`TextureSampler`](../texturesampler/). |

**Returns:** A [`Texture`](../texture/) instance.

### useTextureSampler(TextureWrapMode, TextureWrapMode, TextureMipMapFilter, TextureInterpolationFilter) {#usetexturesampler}

Creates or reuses a [`TextureSampler`](../texturesampler/) instance
at `GlbData.LogicalTextureSamplers`([`GlbData.getLogicalTextureSamplers()`](./getlogicaltexturesamplers/)).

```java
public final TextureSampler useTextureSampler(TextureWrapMode ws, TextureWrapMode wt, TextureMipMapFilter min, TextureInterpolationFilter mag)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ws | TextureWrapMode | The [`TextureWrapMode`](../texturewrapmode/) in the S axis. |
| wt | TextureWrapMode | The [`TextureWrapMode`](../texturewrapmode/) in the T axis. |
| min | TextureMipMapFilter | A value of [`TextureMipMapFilter`](../texturemipmapfilter/). |
| mag | TextureInterpolationFilter | A value of [`TextureInterpolationFilter`](../textureinterpolationfilter/). |

**Returns:** A [`TextureSampler`](../texturesampler/) instance, or null if all the arguments are default values.

### validate(String) {#validate}

```java
public static ValidationResult validate(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String |  |

**Returns:** [ValidationResult](../../../com.aspose.cad.fileformats.glb.validation/validationresult/)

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

### writeGLB() {#writeglb}

```java
public final com.aspose.ms.System.ArraySegment<Byte> writeGLB()
```

**Returns:** ArraySegment<Byte>

### writeGLB(WriteSettings) {#writeglb_1}

Writes this [`GlbData`](../glbdata/) to a `byte` array in GLB format.

```java
public final com.aspose.ms.System.ArraySegment<Byte> writeGLB(WriteSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| settings | WriteSettings | Optional settings. |

**Returns:** A `byte` array containing a GLB file.

### writeGLB(OutputStream, WriteSettings) {#writeglb_2}

Writes this [`GlbData`](../glbdata/) to a [InputStream](http://docs.oracle.com/javase/7/docs/api/java/io/InputStream.html?is-external=true) in GLB format.

```java
public final void writeGLB(OutputStream stream, WriteSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | OutputStream | A InputStream open for writing. |
| settings | WriteSettings | Optional settings. |

### See Also

* class [ExtraProperties](../extraproperties/)
* namespace [com.aspose.cad.fileformats.glb](../../com.aspose.cad.fileformats.glb/)
* assembly [Aspose.CAD](../../)

