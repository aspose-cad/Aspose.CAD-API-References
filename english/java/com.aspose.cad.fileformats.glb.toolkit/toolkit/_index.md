---
title: "Toolkit Class"
linktitle: "Toolkit"
articleTitle: "Toolkit"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.toolkit.Toolkit class."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.glb.toolkit/toolkit/"
keywords: "Toolkit, com.aspose.cad.fileformats.glb.toolkit, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Toolkit class



```java
public final class Toolkit
```

## Constructors

| Name | Description |
| --- | --- |
| [Toolkit](#constructor)() | Initializes a new instance of the Toolkit class. |

## Methods

| Name | Description |
| --- | --- |
| static [copyChannelsTo](#copychannelsto)(Material, MaterialBuilder, String...) |  |
| static [copyChannelsTo](#copychannelsto_1)(MaterialBuilder, Material, String...) |  |
| static [copyTo](#copyto)(Material, MaterialBuilder) |  |
| static [copyTo](#copyto_1)(MaterialChannel, ChannelBuilder) |  |
| static [copyTo](#copyto_2)(MaterialBuilder, Material) |  |
| static [copyTo](#copyto_3)(ChannelBuilder, MaterialChannel) |  |
| static [createBufferView](#createbufferview)(GlbData, Class&lt;T&gt;, IGenericList&lt;T&gt;) |  |
| static [createMaterial](#creatematerial)(GlbData, MaterialBuilder) |  |
| static [createVertexAccessor](#createvertexaccessor)(GlbData, MemoryAccessor) |  |
| [equals](#equals)(Object) |  |
| static [findNode](#findnode)(Scene, Predicate&lt;Node&gt;) | Finds a [`Node`](../../com.aspose.cad.fileformats.glb/node/) by name in the current graph. |
| static [findNode](#findnode_1)(Node, Predicate&lt;Node&gt;) | Finds a [`Node`](../../com.aspose.cad.fileformats.glb/node/) by name in the current graph. |
| [getClass](#getclass)() |  |
| static [getDiffuseColor](#getdiffusecolor)(Material, Vector4) |  |
| static [getDiffuseTexture](#getdiffusetexture)(Material) |  |
| static [getDiffuseTextureTransform](#getdiffusetexturetransform)(Material) |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [saveAsWavefront](#saveaswavefront)(GlbData, String) |  |
| static [saveAsWavefront](#saveaswavefront_1)(GlbData, String, Animation, float) |  |
| static [toMaterialBuilder](#tomaterialbuilder)(Material) |  |
| static [toSceneBuilder](#toscenebuilder)(Scene) |  |
| static [toSchema2](#toschema2)(AlphaMode) |  |
| [toString](#tostring)() |  |
| static [toToolkit](#totoolkit)(AlphaMode) |  |
| static [useAnimation](#useanimation)(GlbData, String) |  |
| static [useImageWithContent](#useimagewithcontent)(GlbData, MemoryImage) | Creates or reuses an [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) with the image content set by `image` |
| static [useImageWithFile](#useimagewithfile)(GlbData, String) | Creates or reuses an [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) with the file set by `filePath` |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| static [withChannelColor](#withchannelcolor)(Material, String, Vector4) |  |
| static [withChannelFactor](#withchannelfactor)(Material, String, String, float) |  |
| static [withChannelParameter](#withchannelparameter)(Material, String, Vector4) | Deprecated. don't use vector4 based parameter. Use WithChannelColor and WithChannelFactor instead. |
| static [withChannelTexture](#withchanneltexture)(Material, String, int, String) |  |
| static [withChannelTexture](#withchanneltexture_1)(Material, String, int, ImageGlb) |  |
| static [withColor](#withcolor)(PunctualLight, Vector3) |  |
| static [withColor](#withcolor_1)(PunctualLight, Vector3, float) |  |
| static [withColor](#withcolor_2)(PunctualLight, Vector3, float, float) | Defines the light color, intensity and range for the current [`PunctualLight`](../../com.aspose.cad.fileformats.glb/punctuallight/). |
| static [withDefault](#withdefault)(Material) | Initializes this [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance with default material attributes. |
| static [withDefault](#withdefault_1)(Material, Vector4) | Initializes this [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance with default material attributes. |
| static [withDoubleSide](#withdoubleside)(Material, boolean) |  |
| static [withFloatVertexAccessor](#withfloatvertexaccessor)(MeshPrimitive, String, IGenericList&lt;Float&gt;) |  |
| static [withIndicesAccessor](#withindicesaccessor)(MeshPrimitive, PrimitiveType, IGenericList&lt;Integer&gt;) |  |
| static [withIndicesAccessor](#withindicesaccessor_1)(MeshPrimitive, PrimitiveType, MemoryAccessor) |  |
| static [withIndicesAutomatic](#withindicesautomatic)(MeshPrimitive, PrimitiveType) |  |
| static [withInstanceAccessor](#withinstanceaccessor)(MeshGpuInstancing, Class&lt;T&gt;, String, IGenericList&lt;T&gt;) |  |
| static [withInstanceAccessors](#withinstanceaccessors)(MeshGpuInstancing, IGenericList&lt;AffineTransform&gt;) |  |
| static [withInstanceCustomAccessor](#withinstancecustomaccessor)(MeshGpuInstancing, String, IGenericList&lt;Object&gt;) |  |
| static [withInstanceCustomAccessors](#withinstancecustomaccessors)(MeshGpuInstancing, IGenericList&lt;JsonContent&gt;) |  |
| static [withListMorphingAnimation](#withlistmorphinganimation)(Node, String, ICurveSampler&lt;T&gt;) |  |
| static [withLocalRotation](#withlocalrotation)(Node, Quaternion) |  |
| static [withLocalScale](#withlocalscale)(Node, Vector3) |  |
| static [withLocalTransform](#withlocaltransform)(Node, AffineTransform) |  |
| static [withLocalTranslation](#withlocaltranslation)(Node, Vector3) |  |
| static [withMaterial](#withmaterial)(MeshPrimitive, Material) |  |
| static [withMesh](#withmesh)(Node, Mesh) |  |
| static [withMorphTargetAccessors](#withmorphtargetaccessors)(MeshPrimitive, int, IGenericEnumerable&lt;MemoryAccessor&gt;) |  |
| static [withOrthographicCamera](#withorthographiccamera)(Node, float, float, float, float) |  |
| static [withPBRMetallicRoughness](#withpbrmetallicroughness)(Material) | Initializes this [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance with PBR Metallic Roughness attributes. |
| static [withPBRMetallicRoughness](#withpbrmetallicroughness_1)(Material, Vector4, String) |  |
| static [withPBRMetallicRoughness](#withpbrmetallicroughness_2)(Material, Vector4, String, String) |  |
| static [withPBRMetallicRoughness](#withpbrmetallicroughness_3)(Material, Vector4, String, String, float) |  |
| static [withPBRMetallicRoughness](#withpbrmetallicroughness_4)(Material, Vector4, String, String, float, float) |  |
| static [withPBRSpecularGlossiness](#withpbrspecularglossiness)(Material) | Deprecated. SpecularGlossiness Extension has been declared deprecated by the Khronos Group. Use newer extensions instead. |
| static [withPerspectiveCamera](#withperspectivecamera)(Node, Nullable&lt;Float&gt;, float, float) |  |
| static [withPerspectiveCamera](#withperspectivecamera_1)(Node, Nullable&lt;Float&gt;, float, float, float) |  |
| static [withRotationAnimation](#withrotationanimation)(Node, String, ICurveSampler&lt;Quaternion&gt;) |  |
| static [withRotationAnimation](#withrotationanimation_1)(Node, String, IGenericDictionary&lt;Float,Quaternion&gt;) |  |
| static [withScaleAnimation](#withscaleanimation)(Node, String, ICurveSampler&lt;Vector3&gt;) |  |
| static [withScaleAnimation](#withscaleanimation_1)(Node, String, IGenericDictionary&lt;Float,Vector3&gt;) |  |
| static [withSkin](#withskin)(Node, Skin) |  |
| static [withSkinBinding](#withskinbinding)(Node, Matrix4x4, Node...) |  |
| static [withSkinnedMesh](#withskinnedmesh)(Node, Mesh, Matrix4x4, Node...) |  |
| static [withSparseMorphingAnimation](#withsparsemorphinganimation)(Node, String, ICurveSampler&lt;SparseWeight8&gt;) |  |
| static [withSpotCone](#withspotcone)(PunctualLight, float, float) | Sets the cone angles for the [`PunctualLightType.Spot`](../../com.aspose.cad.fileformats.glb/punctuallighttype/) light. |
| static [withTranslationAnimation](#withtranslationanimation)(Node, String, ICurveSampler&lt;Vector3&gt;) |  |
| static [withTranslationAnimation](#withtranslationanimation_1)(Node, String, IGenericDictionary&lt;Float,Vector3&gt;) |  |
| static [withUnlit](#withunlit)(Material) | Initializes this [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance with Unlit attributes. |
| static [withVector2VertexAccessor](#withvector2vertexaccessor)(MeshPrimitive, String, IGenericList&lt;Vector2&gt;) |  |
| static [withVector3VertexAccessor](#withvector3vertexaccessor)(MeshPrimitive, String, IGenericList&lt;Vector3&gt;) |  |
| static [withVector4VertexAccessor](#withvector4vertexaccessor)(MeshPrimitive, String, IGenericList&lt;Vector4&gt;) |  |
| static [withVertexAccessor](#withvertexaccessor)(MeshPrimitive, MemoryAccessor) |  |
| static [withVertexAccessors](#withvertexaccessors)(MeshPrimitive, IGenericEnumerable&lt;MemoryAccessor&gt;) |  |

### Toolkit() {#constructor}

Initializes a new instance of the Toolkit class.

### copyChannelsTo(Material, MaterialBuilder, String...) {#copychannelsto}

```java
public static void copyChannelsTo(Material srcMaterial, MaterialBuilder dstMaterial, String... channelKeys)
```

| Parameter | Type | Description |
| --- | --- | --- |
| srcMaterial | Material |  |
| dstMaterial | MaterialBuilder |  |
| channelKeys | String... |  |

### copyChannelsTo(MaterialBuilder, Material, String...) {#copychannelsto_1}

```java
public static void copyChannelsTo(MaterialBuilder srcMaterial, Material dstMaterial, String... channelKeys)
```

| Parameter | Type | Description |
| --- | --- | --- |
| srcMaterial | MaterialBuilder |  |
| dstMaterial | Material |  |
| channelKeys | String... |  |

### copyTo(Material, MaterialBuilder) {#copyto}

```java
public static void copyTo(Material srcMaterial, MaterialBuilder dstMaterial)
```

| Parameter | Type | Description |
| --- | --- | --- |
| srcMaterial | Material |  |
| dstMaterial | MaterialBuilder |  |

### copyTo(MaterialChannel, ChannelBuilder) {#copyto_1}

```java
public static void copyTo(MaterialChannel srcChannel, ChannelBuilder dstChannel)
```

| Parameter | Type | Description |
| --- | --- | --- |
| srcChannel | MaterialChannel |  |
| dstChannel | ChannelBuilder |  |

### copyTo(MaterialBuilder, Material) {#copyto_2}

```java
public static void copyTo(MaterialBuilder srcMaterial, Material dstMaterial)
```

| Parameter | Type | Description |
| --- | --- | --- |
| srcMaterial | MaterialBuilder |  |
| dstMaterial | Material |  |

### copyTo(ChannelBuilder, MaterialChannel) {#copyto_3}

```java
public static void copyTo(ChannelBuilder srcChannel, MaterialChannel dstChannel)
```

| Parameter | Type | Description |
| --- | --- | --- |
| srcChannel | ChannelBuilder |  |
| dstChannel | MaterialChannel |  |

### createBufferView(GlbData, Class&lt;T&gt;, IGenericList&lt;T&gt;) {#createbufferview}

```java
public static <T> BufferView createBufferView(GlbData root, Class<T> valueClass, com.aspose.ms.System.Collections.Generic.IGenericList<T> data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| root | GlbData |  |
| valueClass | Class<T> |  |
| data | IGenericList<T> |  |

**Returns:** <T> BufferView

### createMaterial(GlbData, MaterialBuilder) {#creatematerial}

```java
public static Material createMaterial(GlbData root, MaterialBuilder mb)
```

| Parameter | Type | Description |
| --- | --- | --- |
| root | GlbData |  |
| mb | MaterialBuilder |  |

**Returns:** [Material](../../com.aspose.cad.fileformats.glb/material/)

### createVertexAccessor(GlbData, MemoryAccessor) {#createvertexaccessor}

```java
public static Accessor createVertexAccessor(GlbData root, MemoryAccessor memAccessor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| root | GlbData |  |
| memAccessor | MemoryAccessor |  |

**Returns:** [Accessor](../../com.aspose.cad.fileformats.glb/accessor/)

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### findNode(Scene, Predicate&lt;Node&gt;) {#findnode}

Finds a [`Node`](../../com.aspose.cad.fileformats.glb/node/) by name in the current graph.

```java
public static Node findNode(Scene scene, com.aspose.ms.System.Predicate<Node> predicate)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scene | Scene | This [`Scene`](../../com.aspose.cad.fileformats.glb/scene/) instance. |
| predicate | Predicate<Node> | A function to test each [`Node`](../../com.aspose.cad.fileformats.glb/node/) for a condition. |

**Returns:** A [`Node`](../../com.aspose.cad.fileformats.glb/node/) instance, or Null.

### findNode(Node, Predicate&lt;Node&gt;) {#findnode_1}

Finds a [`Node`](../../com.aspose.cad.fileformats.glb/node/) by name in the current graph.

```java
public static Node findNode(Node node, com.aspose.ms.System.Predicate<Node> predicate)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node | This [`Node`](../../com.aspose.cad.fileformats.glb/node/) instance. |
| predicate | Predicate<Node> | A function to test each [`Node`](../../com.aspose.cad.fileformats.glb/node/) for a condition. |

**Returns:** A [`Node`](../../com.aspose.cad.fileformats.glb/node/) instance, or Null.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDiffuseColor(Material, Vector4) {#getdiffusecolor}

```java
public static Vector4 getDiffuseColor(Material material, Vector4 defaultColor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material |  |
| defaultColor | Vector4 |  |

**Returns:** [Vector4](../../com.aspose.cad.math/vector4/)

### getDiffuseTexture(Material) {#getdiffusetexture}

```java
public static Texture getDiffuseTexture(Material material)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material |  |

**Returns:** [Texture](../../com.aspose.cad.fileformats.glb/texture/)

### getDiffuseTextureTransform(Material) {#getdiffusetexturetransform}

```java
public static TextureTransform getDiffuseTextureTransform(Material material)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material |  |

**Returns:** [TextureTransform](../../com.aspose.cad.fileformats.glb/texturetransform/)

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

### saveAsWavefront(GlbData, String) {#saveaswavefront}

```java
public static void saveAsWavefront(GlbData model, String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| model | GlbData |  |
| filePath | String |  |

### saveAsWavefront(GlbData, String, Animation, float) {#saveaswavefront_1}

```java
public static void saveAsWavefront(GlbData model, String filePath, Animation animation, float time)
```

| Parameter | Type | Description |
| --- | --- | --- |
| model | GlbData |  |
| filePath | String |  |
| animation | Animation |  |
| time | float |  |

### toMaterialBuilder(Material) {#tomaterialbuilder}

```java
public static MaterialBuilder toMaterialBuilder(Material srcMaterial)
```

| Parameter | Type | Description |
| --- | --- | --- |
| srcMaterial | Material |  |

**Returns:** [MaterialBuilder](../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### toSceneBuilder(Scene) {#toscenebuilder}

```java
public static SceneBuilder toSceneBuilder(Scene srcScene)
```

| Parameter | Type | Description |
| --- | --- | --- |
| srcScene | Scene |  |

**Returns:** [SceneBuilder](../../com.aspose.cad.fileformats.glb.scenes/scenebuilder/)

### toSchema2(AlphaMode) {#toschema2}

```java
public static AlphaMode toSchema2(AlphaMode alpha)
```

| Parameter | Type | Description |
| --- | --- | --- |
| alpha | AlphaMode |  |

**Returns:** [AlphaMode](../../com.aspose.cad.fileformats.glb.materials/alphamode/)

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toToolkit(AlphaMode) {#totoolkit}

```java
public static AlphaMode toToolkit(AlphaMode alpha)
```

| Parameter | Type | Description |
| --- | --- | --- |
| alpha | AlphaMode |  |

**Returns:** [AlphaMode](../../com.aspose.cad.fileformats.glb.materials/alphamode/)

### useAnimation(GlbData, String) {#useanimation}

```java
public static Animation useAnimation(GlbData root, String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| root | GlbData |  |
| name | String |  |

**Returns:** [Animation](../../com.aspose.cad.fileformats.glb/animation/)

### useImageWithContent(GlbData, MemoryImage) {#useimagewithcontent}

Creates or reuses an [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) with the image content set by `image`

```java
public static ImageGlb useImageWithContent(GlbData root, MemoryImage image)
```

| Parameter | Type | Description |
| --- | --- | --- |
| root | GlbData | The [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) root instance. |
| image | MemoryImage | A buffer containing the bytes of the image file. |

**Returns:** A [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) instance.

### useImageWithFile(GlbData, String) {#useimagewithfile}

Creates or reuses an [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) with the file set by `filePath`

```java
public static ImageGlb useImageWithFile(GlbData root, String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| root | GlbData | The [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) root instance. |
| filePath | String | A valid file path pointing to a valid image |

**Returns:** A [`GlbImage`](../../com.aspose.cad.fileformats.glb/glbimage/) instance.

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

### withChannelColor(Material, String, Vector4) {#withchannelcolor}

```java
public static Material withChannelColor(Material material, String channelName, Vector4 color)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material |  |
| channelName | String |  |
| color | Vector4 |  |

**Returns:** [Material](../../com.aspose.cad.fileformats.glb/material/)

### withChannelFactor(Material, String, String, float) {#withchannelfactor}

```java
public static Material withChannelFactor(Material material, String channelName, String paramName, float factor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material |  |
| channelName | String |  |
| paramName | String |  |
| factor | float |  |

**Returns:** [Material](../../com.aspose.cad.fileformats.glb/material/)

### withChannelParameter(Material, String, Vector4) {#withchannelparameter}

Deprecated. don't use vector4 based parameter. Use WithChannelColor and WithChannelFactor instead.

```java
public static Material withChannelParameter(Material material, String channelName, Vector4 parameter)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material |  |
| channelName | String |  |
| parameter | Vector4 |  |

**Returns:** [Material](../../com.aspose.cad.fileformats.glb/material/)

### withChannelTexture(Material, String, int, String) {#withchanneltexture}

```java
public static Material withChannelTexture(Material material, String channelName, int textureSet, String imageFilePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material |  |
| channelName | String |  |
| textureSet | int |  |
| imageFilePath | String |  |

**Returns:** [Material](../../com.aspose.cad.fileformats.glb/material/)

### withChannelTexture(Material, String, int, ImageGlb) {#withchanneltexture_1}

```java
public static Material withChannelTexture(Material material, String channelName, int textureSet, ImageGlb image)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material |  |
| channelName | String |  |
| textureSet | int |  |
| image | ImageGlb |  |

**Returns:** [Material](../../com.aspose.cad.fileformats.glb/material/)

### withColor(PunctualLight, Vector3) {#withcolor}

```java
public static PunctualLight withColor(PunctualLight light, Vector3 color)
```

| Parameter | Type | Description |
| --- | --- | --- |
| light | PunctualLight |  |
| color | Vector3 |  |

**Returns:** [PunctualLight](../../com.aspose.cad.fileformats.glb/punctuallight/)

### withColor(PunctualLight, Vector3, float) {#withcolor_1}

```java
public static PunctualLight withColor(PunctualLight light, Vector3 color, float intensity)
```

| Parameter | Type | Description |
| --- | --- | --- |
| light | PunctualLight |  |
| color | Vector3 |  |
| intensity | float |  |

**Returns:** [PunctualLight](../../com.aspose.cad.fileformats.glb/punctuallight/)

### withColor(PunctualLight, Vector3, float, float) {#withcolor_2}

Defines the light color, intensity and range for the current [`PunctualLight`](../../com.aspose.cad.fileformats.glb/punctuallight/).

```java
public static PunctualLight withColor(PunctualLight light, Vector3 color, float intensity, float range)
```

| Parameter | Type | Description |
| --- | --- | --- |
| light | PunctualLight | This [`PunctualLight`](../../com.aspose.cad.fileformats.glb/punctuallight/) instance. |
| color | Vector3 | RGB value for light's color in linear space. |
| intensity | float | Brightness of light in. The units that this is defined in depend on the type of light. point and spot lights use luminous intensity in candela (lm/sr) while directional lights use illuminance in lux (lm/m2) |
| range | float | Hint defining a distance cutoff at which the light's intensity may be considered to have reached zero. Supported only for point and spot lights. Must be > 0. When undefined, range is assumed to be infinite. |

**Returns:** This [`PunctualLight`](../../com.aspose.cad.fileformats.glb/punctuallight/) instance.

### withDefault(Material) {#withdefault}

Initializes this [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance with default material attributes.

```java
public static Material withDefault(Material material)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material | The [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance to set. |

**Returns:** This [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance.

### withDefault(Material, Vector4) {#withdefault_1}

Initializes this [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance with default material attributes.

```java
public static Material withDefault(Material material, Vector4 diffuseColor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material | The [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance to set. |
| diffuseColor | Vector4 | A `Vector4` color where X=Red, Y=Green, Z=Blue, W=Alpha. |

**Returns:** This [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance.

### withDoubleSide(Material, boolean) {#withdoubleside}

```java
public static Material withDoubleSide(Material material, boolean enabled)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material |  |
| enabled | boolean |  |

**Returns:** [Material](../../com.aspose.cad.fileformats.glb/material/)

### withFloatVertexAccessor(MeshPrimitive, String, IGenericList&lt;Float&gt;) {#withfloatvertexaccessor}

```java
public static MeshPrimitive withFloatVertexAccessor(MeshPrimitive primitive, String attribute, com.aspose.ms.System.Collections.Generic.IGenericList<Float> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primitive | MeshPrimitive |  |
| attribute | String |  |
| values | IGenericList<Float> |  |

**Returns:** [MeshPrimitive](../../com.aspose.cad.fileformats.glb/meshprimitive/)

### withIndicesAccessor(MeshPrimitive, PrimitiveType, IGenericList&lt;Integer&gt;) {#withindicesaccessor}

```java
public static MeshPrimitive withIndicesAccessor(MeshPrimitive primitive, PrimitiveType primitiveType, com.aspose.ms.System.Collections.Generic.IGenericList<Integer> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primitive | MeshPrimitive |  |
| primitiveType | PrimitiveType |  |
| values | IGenericList<Integer> |  |

**Returns:** [MeshPrimitive](../../com.aspose.cad.fileformats.glb/meshprimitive/)

### withIndicesAccessor(MeshPrimitive, PrimitiveType, MemoryAccessor) {#withindicesaccessor_1}

```java
public static MeshPrimitive withIndicesAccessor(MeshPrimitive primitive, PrimitiveType primitiveType, MemoryAccessor memAccessor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primitive | MeshPrimitive |  |
| primitiveType | PrimitiveType |  |
| memAccessor | MemoryAccessor |  |

**Returns:** [MeshPrimitive](../../com.aspose.cad.fileformats.glb/meshprimitive/)

### withIndicesAutomatic(MeshPrimitive, PrimitiveType) {#withindicesautomatic}

```java
public static MeshPrimitive withIndicesAutomatic(MeshPrimitive primitive, PrimitiveType primitiveType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primitive | MeshPrimitive |  |
| primitiveType | PrimitiveType |  |

**Returns:** [MeshPrimitive](../../com.aspose.cad.fileformats.glb/meshprimitive/)

### withInstanceAccessor(MeshGpuInstancing, Class&lt;T&gt;, String, IGenericList&lt;T&gt;) {#withinstanceaccessor}

```java
public static <T> MeshGpuInstancing withInstanceAccessor(MeshGpuInstancing instancing, Class<T> valueClass, String attribute, com.aspose.ms.System.Collections.Generic.IGenericList<T> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| instancing | MeshGpuInstancing |  |
| valueClass | Class<T> |  |
| attribute | String |  |
| values | IGenericList<T> |  |

**Returns:** <T> MeshGpuInstancing

### withInstanceAccessors(MeshGpuInstancing, IGenericList&lt;AffineTransform&gt;) {#withinstanceaccessors}

```java
public static MeshGpuInstancing withInstanceAccessors(MeshGpuInstancing instancing, com.aspose.ms.System.Collections.Generic.IGenericList<AffineTransform> transforms)
```

| Parameter | Type | Description |
| --- | --- | --- |
| instancing | MeshGpuInstancing |  |
| transforms | IGenericList<AffineTransform> |  |

**Returns:** [MeshGpuInstancing](../../com.aspose.cad.fileformats.glb/meshgpuinstancing/)

### withInstanceCustomAccessor(MeshGpuInstancing, String, IGenericList&lt;Object&gt;) {#withinstancecustomaccessor}

```java
public static MeshGpuInstancing withInstanceCustomAccessor(MeshGpuInstancing instancing, String attribute, com.aspose.ms.System.Collections.Generic.IGenericList<Object> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| instancing | MeshGpuInstancing |  |
| attribute | String |  |
| values | IGenericList<Object> |  |

**Returns:** [MeshGpuInstancing](../../com.aspose.cad.fileformats.glb/meshgpuinstancing/)

### withInstanceCustomAccessors(MeshGpuInstancing, IGenericList&lt;JsonContent&gt;) {#withinstancecustomaccessors}

```java
public static MeshGpuInstancing withInstanceCustomAccessors(MeshGpuInstancing instancing, com.aspose.ms.System.Collections.Generic.IGenericList<JsonContent> extras)
```

| Parameter | Type | Description |
| --- | --- | --- |
| instancing | MeshGpuInstancing |  |
| extras | IGenericList<JsonContent> |  |

**Returns:** [MeshGpuInstancing](../../com.aspose.cad.fileformats.glb/meshgpuinstancing/)

### withListMorphingAnimation(Node, String, ICurveSampler&lt;T&gt;) {#withlistmorphinganimation}

```java
public static <T extends com.aspose.ms.System.Collections.Generic.IGenericList<Float>> Node withListMorphingAnimation(Node node, String animationName, ICurveSampler<T> sampler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| animationName | String |  |
| sampler | ICurveSampler<T> |  |

**Returns:** IGenericList<Float>> Node

### withLocalRotation(Node, Quaternion) {#withlocalrotation}

```java
public static Node withLocalRotation(Node node, Quaternion rotation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| rotation | Quaternion |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withLocalScale(Node, Vector3) {#withlocalscale}

```java
public static Node withLocalScale(Node node, Vector3 scale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| scale | Vector3 |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withLocalTransform(Node, AffineTransform) {#withlocaltransform}

```java
public static Node withLocalTransform(Node node, AffineTransform xform)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| xform | AffineTransform |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withLocalTranslation(Node, Vector3) {#withlocaltranslation}

```java
public static Node withLocalTranslation(Node node, Vector3 translation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| translation | Vector3 |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withMaterial(MeshPrimitive, Material) {#withmaterial}

```java
public static MeshPrimitive withMaterial(MeshPrimitive primitive, Material material)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primitive | MeshPrimitive |  |
| material | Material |  |

**Returns:** [MeshPrimitive](../../com.aspose.cad.fileformats.glb/meshprimitive/)

### withMesh(Node, Mesh) {#withmesh}

```java
public static Node withMesh(Node node, Mesh mesh)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| mesh | Mesh |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withMorphTargetAccessors(MeshPrimitive, int, IGenericEnumerable&lt;MemoryAccessor&gt;) {#withmorphtargetaccessors}

```java
public static MeshPrimitive withMorphTargetAccessors(MeshPrimitive primitive, int targetIndex, com.aspose.ms.System.Collections.Generic.IGenericEnumerable<MemoryAccessor> memAccessors)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primitive | MeshPrimitive |  |
| targetIndex | int |  |
| memAccessors | IGenericEnumerable<MemoryAccessor> |  |

**Returns:** [MeshPrimitive](../../com.aspose.cad.fileformats.glb/meshprimitive/)

### withOrthographicCamera(Node, float, float, float, float) {#withorthographiccamera}

```java
public static Node withOrthographicCamera(Node node, float xmag, float ymag, float znear, float zfar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| xmag | float |  |
| ymag | float |  |
| znear | float |  |
| zfar | float |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withPBRMetallicRoughness(Material) {#withpbrmetallicroughness}

Initializes this [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance with PBR Metallic Roughness attributes.

```java
public static Material withPBRMetallicRoughness(Material material)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material | The [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance to set. |

**Returns:** This [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance.

### withPBRMetallicRoughness(Material, Vector4, String) {#withpbrmetallicroughness_1}

```java
public static Material withPBRMetallicRoughness(Material material, Vector4 baseColor, String baseColorImageFilePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material |  |
| baseColor | Vector4 |  |
| baseColorImageFilePath | String |  |

**Returns:** [Material](../../com.aspose.cad.fileformats.glb/material/)

### withPBRMetallicRoughness(Material, Vector4, String, String) {#withpbrmetallicroughness_2}

```java
public static Material withPBRMetallicRoughness(Material material, Vector4 baseColor, String baseColorImageFilePath, String metallicImageFilePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material |  |
| baseColor | Vector4 |  |
| baseColorImageFilePath | String |  |
| metallicImageFilePath | String |  |

**Returns:** [Material](../../com.aspose.cad.fileformats.glb/material/)

### withPBRMetallicRoughness(Material, Vector4, String, String, float) {#withpbrmetallicroughness_3}

```java
public static Material withPBRMetallicRoughness(Material material, Vector4 baseColor, String baseColorImageFilePath, String metallicImageFilePath, float metallicFactor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material |  |
| baseColor | Vector4 |  |
| baseColorImageFilePath | String |  |
| metallicImageFilePath | String |  |
| metallicFactor | float |  |

**Returns:** [Material](../../com.aspose.cad.fileformats.glb/material/)

### withPBRMetallicRoughness(Material, Vector4, String, String, float, float) {#withpbrmetallicroughness_4}

```java
public static Material withPBRMetallicRoughness(Material material, Vector4 baseColor, String baseColorImageFilePath, String metallicImageFilePath, float metallicFactor, float roughnessFactor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material |  |
| baseColor | Vector4 |  |
| baseColorImageFilePath | String |  |
| metallicImageFilePath | String |  |
| metallicFactor | float |  |
| roughnessFactor | float |  |

**Returns:** [Material](../../com.aspose.cad.fileformats.glb/material/)

### withPBRSpecularGlossiness(Material) {#withpbrspecularglossiness}

Deprecated. SpecularGlossiness Extension has been declared deprecated by the Khronos Group. Use newer extensions instead.

```java
public static Material withPBRSpecularGlossiness(Material material)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material | The [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance to set. |

**Returns:** This [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance.

Initializes this [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance with PBR Specular Glossiness attributes.

### withPerspectiveCamera(Node, Nullable&lt;Float&gt;, float, float) {#withperspectivecamera}

```java
public static Node withPerspectiveCamera(Node node, com.aspose.ms.System.Nullable<Float> aspectRatio, float fovy, float znear)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| aspectRatio | Nullable<Float> |  |
| fovy | float |  |
| znear | float |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withPerspectiveCamera(Node, Nullable&lt;Float&gt;, float, float, float) {#withperspectivecamera_1}

```java
public static Node withPerspectiveCamera(Node node, com.aspose.ms.System.Nullable<Float> aspectRatio, float fovy, float znear, float zfar)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| aspectRatio | Nullable<Float> |  |
| fovy | float |  |
| znear | float |  |
| zfar | float |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withRotationAnimation(Node, String, ICurveSampler&lt;Quaternion&gt;) {#withrotationanimation}

```java
public static Node withRotationAnimation(Node node, String animationName, ICurveSampler<Quaternion> sampler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| animationName | String |  |
| sampler | ICurveSampler<Quaternion> |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withRotationAnimation(Node, String, IGenericDictionary&lt;Float,Quaternion&gt;) {#withrotationanimation_1}

```java
public static Node withRotationAnimation(Node node, String animationName, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,Quaternion> keyframes)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| animationName | String |  |
| keyframes | IGenericDictionary<Float,Quaternion> |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withScaleAnimation(Node, String, ICurveSampler&lt;Vector3&gt;) {#withscaleanimation}

```java
public static Node withScaleAnimation(Node node, String animationName, ICurveSampler<Vector3> sampler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| animationName | String |  |
| sampler | ICurveSampler<Vector3> |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withScaleAnimation(Node, String, IGenericDictionary&lt;Float,Vector3&gt;) {#withscaleanimation_1}

```java
public static Node withScaleAnimation(Node node, String animationName, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,Vector3> keyframes)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| animationName | String |  |
| keyframes | IGenericDictionary<Float,Vector3> |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withSkin(Node, Skin) {#withskin}

```java
public static Node withSkin(Node node, Skin skin)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| skin | Skin |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withSkinBinding(Node, Matrix4x4, Node...) {#withskinbinding}

```java
public static Node withSkinBinding(Node node, Matrix4x4 meshPoseTransform, Node... joints)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| meshPoseTransform | Matrix4x4 |  |
| joints | Node... |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withSkinnedMesh(Node, Mesh, Matrix4x4, Node...) {#withskinnedmesh}

```java
public static Node withSkinnedMesh(Node node, Mesh mesh, Matrix4x4 meshPoseTransform, Node... joints)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| mesh | Mesh |  |
| meshPoseTransform | Matrix4x4 |  |
| joints | Node... |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withSparseMorphingAnimation(Node, String, ICurveSampler&lt;SparseWeight8&gt;) {#withsparsemorphinganimation}

```java
public static Node withSparseMorphingAnimation(Node node, String animationName, ICurveSampler<SparseWeight8> sampler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| animationName | String |  |
| sampler | ICurveSampler<SparseWeight8> |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withSpotCone(PunctualLight, float, float) {#withspotcone}

Sets the cone angles for the [`PunctualLightType.Spot`](../../com.aspose.cad.fileformats.glb/punctuallighttype/) light.

```java
public static PunctualLight withSpotCone(PunctualLight light, float innerConeAngle, float outerConeAngle)
```

| Parameter | Type | Description |
| --- | --- | --- |
| light | PunctualLight | This [`PunctualLight`](../../com.aspose.cad.fileformats.glb/punctuallight/) instance. |
| innerConeAngle | float | Gets the Angle, in radians, from centre of spotlight where falloff begins. Must be greater than or equal to 0 and less than outerConeAngle. |
| outerConeAngle | float | Gets Angle, in radians, from centre of spotlight where falloff ends. Must be greater than innerConeAngle and less than or equal to PI / 2.0. |

**Returns:** This [`PunctualLight`](../../com.aspose.cad.fileformats.glb/punctuallight/) instance.

### withTranslationAnimation(Node, String, ICurveSampler&lt;Vector3&gt;) {#withtranslationanimation}

```java
public static Node withTranslationAnimation(Node node, String animationName, ICurveSampler<Vector3> sampler)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| animationName | String |  |
| sampler | ICurveSampler<Vector3> |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withTranslationAnimation(Node, String, IGenericDictionary&lt;Float,Vector3&gt;) {#withtranslationanimation_1}

```java
public static Node withTranslationAnimation(Node node, String animationName, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,Vector3> keyframes)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| animationName | String |  |
| keyframes | IGenericDictionary<Float,Vector3> |  |

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### withUnlit(Material) {#withunlit}

Initializes this [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance with Unlit attributes.

```java
public static Material withUnlit(Material material)
```

| Parameter | Type | Description |
| --- | --- | --- |
| material | Material | The [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance to set. |

**Returns:** This [`Material`](../../com.aspose.cad.fileformats.glb/material/) instance.

### withVector2VertexAccessor(MeshPrimitive, String, IGenericList&lt;Vector2&gt;) {#withvector2vertexaccessor}

```java
public static MeshPrimitive withVector2VertexAccessor(MeshPrimitive primitive, String attribute, com.aspose.ms.System.Collections.Generic.IGenericList<Vector2> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primitive | MeshPrimitive |  |
| attribute | String |  |
| values | IGenericList<Vector2> |  |

**Returns:** [MeshPrimitive](../../com.aspose.cad.fileformats.glb/meshprimitive/)

### withVector3VertexAccessor(MeshPrimitive, String, IGenericList&lt;Vector3&gt;) {#withvector3vertexaccessor}

```java
public static MeshPrimitive withVector3VertexAccessor(MeshPrimitive primitive, String attribute, com.aspose.ms.System.Collections.Generic.IGenericList<Vector3> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primitive | MeshPrimitive |  |
| attribute | String |  |
| values | IGenericList<Vector3> |  |

**Returns:** [MeshPrimitive](../../com.aspose.cad.fileformats.glb/meshprimitive/)

### withVector4VertexAccessor(MeshPrimitive, String, IGenericList&lt;Vector4&gt;) {#withvector4vertexaccessor}

```java
public static MeshPrimitive withVector4VertexAccessor(MeshPrimitive primitive, String attribute, com.aspose.ms.System.Collections.Generic.IGenericList<Vector4> values)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primitive | MeshPrimitive |  |
| attribute | String |  |
| values | IGenericList<Vector4> |  |

**Returns:** [MeshPrimitive](../../com.aspose.cad.fileformats.glb/meshprimitive/)

### withVertexAccessor(MeshPrimitive, MemoryAccessor) {#withvertexaccessor}

```java
public static MeshPrimitive withVertexAccessor(MeshPrimitive primitive, MemoryAccessor memAccessor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primitive | MeshPrimitive |  |
| memAccessor | MemoryAccessor |  |

**Returns:** [MeshPrimitive](../../com.aspose.cad.fileformats.glb/meshprimitive/)

### withVertexAccessors(MeshPrimitive, IGenericEnumerable&lt;MemoryAccessor&gt;) {#withvertexaccessors}

```java
public static MeshPrimitive withVertexAccessors(MeshPrimitive primitive, com.aspose.ms.System.Collections.Generic.IGenericEnumerable<MemoryAccessor> memAccessors)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primitive | MeshPrimitive |  |
| memAccessors | IGenericEnumerable<MemoryAccessor> |  |

**Returns:** [MeshPrimitive](../../com.aspose.cad.fileformats.glb/meshprimitive/)

### See Also

* namespace [com.aspose.cad.fileformats.glb.toolkit](../../com.aspose.cad.fileformats.glb.toolkit/)
* assembly [Aspose.CAD](../../)

