---
title: "MaterialBuilder Class"
linktitle: "MaterialBuilder"
articleTitle: "MaterialBuilder"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.materials.MaterialBuilder class. Represents the root object of a material instance structure."
type: docs
weight: 70
url: "/java/com.aspose.cad.fileformats.glb.materials/materialbuilder/"
keywords: "MaterialBuilder, com.aspose.cad.fileformats.glb.materials, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## MaterialBuilder class

Represents the root object of a material instance structure.

```java
public class MaterialBuilder extends BaseBuilder implements com.aspose.ms.System.ICloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [MaterialBuilder](#constructor)() | Initializes a new instance of the MaterialBuilder class. |
| [MaterialBuilder](#constructor_1)(String) | Initializes a new instance of the MaterialBuilder class. |
| [MaterialBuilder](#constructor_2)(MaterialBuilder) | Initializes a new instance of the MaterialBuilder class. |

## Methods

| Name | Description |
| --- | --- |
| static [areEqualByContent](#areequalbycontent)(MaterialBuilder, MaterialBuilder) |  |
| static [createDefault](#createdefault)() |  |
| [deepClone](#deepclone)() |  |
| [deepClone_Rename_Namesake](#deepclone_rename_namesake)() |  |
| [equals](#equals)(Object) |  |
| [getAlphaCutoff](#getalphacutoff)() |  |
| [getAlphaMode](#getalphamode)() |  |
| [getChannel](#getchannel)(KnownChannel) |  |
| [getChannel](#getchannel_1)(String) |  |
| [getChannels](#getchannels)() |  |
| [getClass](#getclass)() |  |
| [getCompatibilityFallback](#getcompatibilityfallback)() |  |
| static [getContentComparer](#getcontentcomparer)() |  |
| static [getContentHashCode](#getcontenthashcode)(MaterialBuilder) |  |
| [getDoubleSided](#getdoublesided)() | Returns a value indicating whether triangles must be rendered from both sides. |
| [getExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getextras)() | Returns the custom data of this object. |
| [getIndexOfRefraction](#getindexofrefraction)() |  |
| [getName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getname)() | Returns the display text name, or null. |
| static [getReferenceComparer](#getreferencecomparer)() |  |
| [getShaderStyle](#getshaderstyle)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeChannel](#removechannel)(KnownChannel) |  |
| [setAlphaCutoff](#setalphacutoff)(float) |  |
| [setAlphaMode](#setalphamode)(AlphaMode) |  |
| [setCompatibilityFallback](#setcompatibilityfallback)(MaterialBuilder) |  |
| [setDoubleSided](#setdoublesided)(boolean) | Sets a value indicating whether triangles must be rendered from both sides. |
| [setExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setextras)(JsonContent) | Sets the custom data of this object. |
| [setIndexOfRefraction](#setindexofrefraction)(float) |  |
| [setName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setname)(String) | Sets the display text name, or null. |
| [setShaderStyle](#setshaderstyle)(String) |  |
| [toString](#tostring)() |  |
| [useChannel](#usechannel)(KnownChannel) |  |
| [useChannel](#usechannel_1)(String) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [withAlpha](#withalpha)() |  |
| [withAlpha](#withalpha_1)(AlphaMode) |  |
| [withAlpha](#withalpha_2)(AlphaMode, float) |  |
| [withBaseColor](#withbasecolor)(Vector4) |  |
| [withBaseColor](#withbasecolor_1)(ImageBuilder) |  |
| [withBaseColor](#withbasecolor_2)(ImageBuilder, Vector4) |  |
| [withChannelImage](#withchannelimage)(KnownChannel, ImageBuilder) |  |
| [withChannelImage](#withchannelimage_1)(String, ImageBuilder) |  |
| [withChannelParam](#withchannelparam)(KnownChannel, Vector4) | Deprecated. Use WithChannelParam(KnownChannel channelKey, KnownProperty propertyName, Object parameter) |
| [withChannelParam](#withchannelparam_1)(String, Vector4) | Deprecated. Use WithChannelParam(KnownChannel channelKey, KnownProperty propertyName, Object parameter) |
| [withChannelParam](#withchannelparam_2)(KnownChannel, KnownProperty, Object) |  |
| [withClearCoat](#withclearcoat)(ImageBuilder, float) |  |
| [withClearCoatNormal](#withclearcoatnormal)(ImageBuilder) |  |
| [withClearCoatRoughness](#withclearcoatroughness)(ImageBuilder, float) |  |
| [withDiffuse](#withdiffuse)(Vector4) | Deprecated. This channel is used by KHR_materials_pbrSpecularGlossiness extension, which has been deprecated by Khronos; use WithBaseColor instead. |
| [withDiffuse](#withdiffuse_1)(ImageBuilder) |  |
| [withDiffuse](#withdiffuse_2)(ImageBuilder, Vector4) | Deprecated. This channel is used by KHR_materials_pbrSpecularGlossiness extension, which has been deprecated by Khronos; use WithBaseColor instead. |
| [withDoubleSide](#withdoubleside)(boolean) |  |
| [withEmissive](#withemissive)(Vector3) |  |
| [withEmissive](#withemissive_1)(Vector3, float) |  |
| [withEmissive](#withemissive_2)(ImageBuilder) |  |
| [withEmissive](#withemissive_3)(ImageBuilder, Nullable&lt;Vector3&gt;) |  |
| [withEmissive](#withemissive_4)(ImageBuilder, Nullable&lt;Vector3&gt;, float) |  |
| [withFallback](#withfallback)(MaterialBuilder) | Defines a fallback `MaterialBuilder` instance for the current `MaterialBuilder`. |
| [withIridiscence](#withiridiscence)(ImageBuilder) |  |
| [withIridiscence](#withiridiscence_1)(ImageBuilder, float) |  |
| [withIridiscence](#withiridiscence_2)(ImageBuilder, float, float) |  |
| [withIridiscenceThickness](#withiridiscencethickness)(ImageBuilder) |  |
| [withIridiscenceThickness](#withiridiscencethickness_1)(ImageBuilder, float) |  |
| [withIridiscenceThickness](#withiridiscencethickness_2)(ImageBuilder, float, float) |  |
| [withMetallicRoughness](#withmetallicroughness)() |  |
| [withMetallicRoughness](#withmetallicroughness_1)(Nullable&lt;Float&gt;) |  |
| [withMetallicRoughness](#withmetallicroughness_2)(Nullable&lt;Float&gt;, Nullable&lt;Float&gt;) |  |
| [withMetallicRoughness](#withmetallicroughness_3)(ImageBuilder) |  |
| [withMetallicRoughness](#withmetallicroughness_4)(ImageBuilder, Nullable&lt;Float&gt;) |  |
| [withMetallicRoughness](#withmetallicroughness_5)(ImageBuilder, Nullable&lt;Float&gt;, Nullable&lt;Float&gt;) |  |
| [withMetallicRoughnessFallback](#withmetallicroughnessfallback)(ImageBuilder, Vector4, ImageBuilder, Nullable&lt;Float&gt;, Nullable&lt;Float&gt;) |  |
| [withMetallicRoughnessShader](#withmetallicroughnessshader)() | Sets `ShaderStyle`([`MaterialBuilder.getShaderStyle()`](./getshaderstyle/)/[`MaterialBuilder.setShaderStyle(String)`](./setshaderstyle/)) to use [`MaterialBuilder.SHADERPBRMETALLICROUGHNESS`](./shaderpbrmetallicroughness/). |
| [withNormal](#withnormal)(ImageBuilder) |  |
| [withNormal](#withnormal_1)(ImageBuilder, float) |  |
| [withOcclusion](#withocclusion)(ImageBuilder) |  |
| [withOcclusion](#withocclusion_1)(ImageBuilder, float) |  |
| [withShader](#withshader)(String) | Sets `ShaderStyle`([`MaterialBuilder.getShaderStyle()`](./getshaderstyle/)/[`MaterialBuilder.setShaderStyle(String)`](./setshaderstyle/)). |
| [withSpecularColor](#withspecularcolor)(ImageBuilder) |  |
| [withSpecularColor](#withspecularcolor_1)(ImageBuilder, Nullable&lt;Vector3&gt;) |  |
| [withSpecularFactor](#withspecularfactor)(ImageBuilder, float) |  |
| [withSpecularGlossiness](#withspecularglossiness)() |  |
| [withSpecularGlossiness](#withspecularglossiness_1)(Nullable&lt;Vector3&gt;) |  |
| [withSpecularGlossiness](#withspecularglossiness_2)(Nullable&lt;Vector3&gt;, Nullable&lt;Float&gt;) | Deprecated. This channel is used by KHR_materials_pbrSpecularGlossiness extension, which has been deprecated by Khronos; use WithSpecularColor instead. |
| [withSpecularGlossiness](#withspecularglossiness_3)(ImageBuilder) |  |
| [withSpecularGlossiness](#withspecularglossiness_4)(ImageBuilder, Nullable&lt;Vector3&gt;) |  |
| [withSpecularGlossiness](#withspecularglossiness_5)(ImageBuilder, Nullable&lt;Vector3&gt;, Nullable&lt;Float&gt;) | Deprecated. This channel is used by KHR_materials_pbrSpecularGlossiness extension, which has been deprecated by Khronos; use WithSpecularColor instead. |
| [withSpecularGlossinessShader](#withspecularglossinessshader)() | Deprecated. SpecularGlossiness has been deprecated by Khronos |
| [withTransmission](#withtransmission)(ImageBuilder, float) |  |
| [withUnlitShader](#withunlitshader)() | Sets `ShaderStyle`([`MaterialBuilder.getShaderStyle()`](./getshaderstyle/)/[`MaterialBuilder.setShaderStyle(String)`](./setshaderstyle/)) to use [`MaterialBuilder.SHADERUNLIT`](./shaderunlit/). |
| [withVolumeAttenuation](#withvolumeattenuation)(Vector3, float) |  |
| [withVolumeThickness](#withvolumethickness)(ImageBuilder, float) |  |

## Fields

| Name | Description |
| --- | --- |
| static SHADERPBRMETALLICROUGHNESS |  |
| static SHADERPBRSPECULARGLOSSINESS |  |
| static SHADERUNLIT |  |

### MaterialBuilder() {#constructor}

Initializes a new instance of the MaterialBuilder class.

### MaterialBuilder(String) {#constructor_1}

Initializes a new instance of the MaterialBuilder class.

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |

### MaterialBuilder(MaterialBuilder) {#constructor_2}

Initializes a new instance of the MaterialBuilder class.

| Parameter | Type | Description |
| --- | --- | --- |
| other | MaterialBuilder |  |

### areEqualByContent(MaterialBuilder, MaterialBuilder) {#areequalbycontent}

```java
public static boolean areEqualByContent(MaterialBuilder x, MaterialBuilder y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | MaterialBuilder |  |
| y | MaterialBuilder |  |

**Returns:** boolean

### createDefault() {#createdefault}

```java
public static MaterialBuilder createDefault()
```

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### deepClone() {#deepclone}

```java
public final MaterialBuilder deepClone()
```

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### deepClone_Rename_Namesake() {#deepclone_rename_namesake}

```java
public final Object deepClone_Rename_Namesake()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAlphaCutoff() {#getalphacutoff}

```java
public final float getAlphaCutoff()
```

**Returns:** float

### getAlphaMode() {#getalphamode}

```java
public final AlphaMode getAlphaMode()
```

**Returns:** [AlphaMode](../../../com.aspose.cad.fileformats.glb.materials/alphamode/)

### getChannel(KnownChannel) {#getchannel}

```java
public final ChannelBuilder getChannel(KnownChannel channelKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| channelKey | KnownChannel |  |

**Returns:** [ChannelBuilder](../../../com.aspose.cad.fileformats.glb.materials/channelbuilder/)

### getChannel(String) {#getchannel_1}

```java
public final ChannelBuilder getChannel(String channelKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| channelKey | String |  |

**Returns:** [ChannelBuilder](../../../com.aspose.cad.fileformats.glb.materials/channelbuilder/)

### getChannels() {#getchannels}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericCollection<ChannelBuilder> getChannels()
```

**Returns:** IGenericCollection<[ChannelBuilder](../../../com.aspose.cad.fileformats.glb.materials/channelbuilder/)>

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCompatibilityFallback() {#getcompatibilityfallback}

```java
public final MaterialBuilder getCompatibilityFallback()
```

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### getContentComparer() {#getcontentcomparer}

```java
public static com.aspose.ms.System.Collections.Generic.IGenericEqualityComparer<MaterialBuilder> getContentComparer()
```

**Returns:** IGenericEqualityComparer<[MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)>

### getContentHashCode(MaterialBuilder) {#getcontenthashcode}

```java
public static int getContentHashCode(MaterialBuilder x)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | MaterialBuilder |  |

**Returns:** int

### getDoubleSided() {#getdoublesided}

Returns a value indicating whether triangles must be rendered from both sides.

```java
public final boolean getDoubleSided()
```

**Returns:** a value indicating whether triangles must be rendered from both sides.

### getIndexOfRefraction() {#getindexofrefraction}

```java
public final float getIndexOfRefraction()
```

**Returns:** float

### getReferenceComparer() {#getreferencecomparer}

```java
public static com.aspose.ms.System.Collections.Generic.IGenericEqualityComparer<MaterialBuilder> getReferenceComparer()
```

**Returns:** IGenericEqualityComparer<[MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)>

### getShaderStyle() {#getshaderstyle}

```java
public final String getShaderStyle()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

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

### removeChannel(KnownChannel) {#removechannel}

```java
public final void removeChannel(KnownChannel key)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | KnownChannel |  |

### setAlphaCutoff(float) {#setalphacutoff}

```java
public final void setAlphaCutoff(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

### setAlphaMode(AlphaMode) {#setalphamode}

```java
public final void setAlphaMode(AlphaMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | AlphaMode |  |

### setCompatibilityFallback(MaterialBuilder) {#setcompatibilityfallback}

```java
public final void setCompatibilityFallback(MaterialBuilder value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | MaterialBuilder |  |

### setDoubleSided(boolean) {#setdoublesided}

Sets a value indicating whether triangles must be rendered from both sides.

```java
public final void setDoubleSided(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether triangles must be rendered from both sides. |

### setIndexOfRefraction(float) {#setindexofrefraction}

```java
public final void setIndexOfRefraction(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

### setShaderStyle(String) {#setshaderstyle}

```java
public final void setShaderStyle(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### useChannel(KnownChannel) {#usechannel}

```java
public final ChannelBuilder useChannel(KnownChannel channelKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| channelKey | KnownChannel |  |

**Returns:** [ChannelBuilder](../../../com.aspose.cad.fileformats.glb.materials/channelbuilder/)

### useChannel(String) {#usechannel_1}

```java
public final ChannelBuilder useChannel(String channelKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| channelKey | String |  |

**Returns:** [ChannelBuilder](../../../com.aspose.cad.fileformats.glb.materials/channelbuilder/)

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

### withAlpha() {#withalpha}

```java
public final MaterialBuilder withAlpha()
```

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withAlpha(AlphaMode) {#withalpha_1}

```java
public final MaterialBuilder withAlpha(AlphaMode alphaMode)
```

| Parameter | Type | Description |
| --- | --- | --- |
| alphaMode | AlphaMode |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withAlpha(AlphaMode, float) {#withalpha_2}

```java
public final MaterialBuilder withAlpha(AlphaMode alphaMode, float alphaCutoff)
```

| Parameter | Type | Description |
| --- | --- | --- |
| alphaMode | AlphaMode |  |
| alphaCutoff | float |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withBaseColor(Vector4) {#withbasecolor}

```java
public final MaterialBuilder withBaseColor(Vector4 rgba)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rgba | Vector4 |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withBaseColor(ImageBuilder) {#withbasecolor_1}

```java
public final MaterialBuilder withBaseColor(ImageBuilder imageFile)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withBaseColor(ImageBuilder, Vector4) {#withbasecolor_2}

```java
public final MaterialBuilder withBaseColor(ImageBuilder imageFile, Vector4 rgba)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| rgba | Vector4 |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withChannelImage(KnownChannel, ImageBuilder) {#withchannelimage}

```java
public final MaterialBuilder withChannelImage(KnownChannel channelKey, ImageBuilder primaryImage)
```

| Parameter | Type | Description |
| --- | --- | --- |
| channelKey | KnownChannel |  |
| primaryImage | ImageBuilder |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withChannelImage(String, ImageBuilder) {#withchannelimage_1}

```java
public final MaterialBuilder withChannelImage(String channelKey, ImageBuilder primaryImage)
```

| Parameter | Type | Description |
| --- | --- | --- |
| channelKey | String |  |
| primaryImage | ImageBuilder |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withChannelParam(KnownChannel, Vector4) {#withchannelparam}

Deprecated. Use WithChannelParam(KnownChannel channelKey, KnownProperty propertyName, Object parameter)

```java
public final MaterialBuilder withChannelParam(KnownChannel channelKey, Vector4 parameter)
```

| Parameter | Type | Description |
| --- | --- | --- |
| channelKey | KnownChannel |  |
| parameter | Vector4 |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withChannelParam(String, Vector4) {#withchannelparam_1}

Deprecated. Use WithChannelParam(KnownChannel channelKey, KnownProperty propertyName, Object parameter)

```java
public final MaterialBuilder withChannelParam(String channelKey, Vector4 parameter)
```

| Parameter | Type | Description |
| --- | --- | --- |
| channelKey | String |  |
| parameter | Vector4 |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withChannelParam(KnownChannel, KnownProperty, Object) {#withchannelparam_2}

```java
public final MaterialBuilder withChannelParam(KnownChannel channelKey, KnownProperty propertyName, Object parameter)
```

| Parameter | Type | Description |
| --- | --- | --- |
| channelKey | KnownChannel |  |
| propertyName | KnownProperty |  |
| parameter | Object |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withClearCoat(ImageBuilder, float) {#withclearcoat}

```java
public final MaterialBuilder withClearCoat(ImageBuilder imageFile, float intensity)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| intensity | float |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withClearCoatNormal(ImageBuilder) {#withclearcoatnormal}

```java
public final MaterialBuilder withClearCoatNormal(ImageBuilder imageFile)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withClearCoatRoughness(ImageBuilder, float) {#withclearcoatroughness}

```java
public final MaterialBuilder withClearCoatRoughness(ImageBuilder imageFile, float roughness)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| roughness | float |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withDiffuse(Vector4) {#withdiffuse}

Deprecated. This channel is used by KHR_materials_pbrSpecularGlossiness extension, which has been deprecated by Khronos; use WithBaseColor instead.

```java
public final MaterialBuilder withDiffuse(Vector4 rgba)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rgba | Vector4 |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withDiffuse(ImageBuilder) {#withdiffuse_1}

```java
public final MaterialBuilder withDiffuse(ImageBuilder imageFile)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withDiffuse(ImageBuilder, Vector4) {#withdiffuse_2}

Deprecated. This channel is used by KHR_materials_pbrSpecularGlossiness extension, which has been deprecated by Khronos; use WithBaseColor instead.

```java
public final MaterialBuilder withDiffuse(ImageBuilder imageFile, Vector4 rgba)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| rgba | Vector4 |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withDoubleSide(boolean) {#withdoubleside}

```java
public final MaterialBuilder withDoubleSide(boolean enabled)
```

| Parameter | Type | Description |
| --- | --- | --- |
| enabled | boolean |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withEmissive(Vector3) {#withemissive}

```java
public final MaterialBuilder withEmissive(Vector3 rgb)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rgb | Vector3 |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withEmissive(Vector3, float) {#withemissive_1}

```java
public final MaterialBuilder withEmissive(Vector3 rgb, float strength)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rgb | Vector3 |  |
| strength | float |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withEmissive(ImageBuilder) {#withemissive_2}

```java
public final MaterialBuilder withEmissive(ImageBuilder imageFile)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withEmissive(ImageBuilder, Nullable&lt;Vector3&gt;) {#withemissive_3}

```java
public final MaterialBuilder withEmissive(ImageBuilder imageFile, com.aspose.ms.System.Nullable<Vector3> rgb)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| rgb | Nullable<Vector3> |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withEmissive(ImageBuilder, Nullable&lt;Vector3&gt;, float) {#withemissive_4}

```java
public final MaterialBuilder withEmissive(ImageBuilder imageFile, com.aspose.ms.System.Nullable<Vector3> rgb, float strength)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| rgb | Nullable<Vector3> |  |
| strength | float |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withFallback(MaterialBuilder) {#withfallback}

Defines a fallback [`MaterialBuilder`](../materialbuilder/) instance for the current [`MaterialBuilder`](../materialbuilder/).

```java
public final MaterialBuilder withFallback(MaterialBuilder fallback)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fallback | MaterialBuilder | A `MaterialBuilder` instance that must have a `ShaderStyle`([`MaterialBuilder.getShaderStyle()`](./getshaderstyle/)/[`MaterialBuilder.setShaderStyle(String)`](./setshaderstyle/)) of type [`MaterialBuilder.SHADERPBRMETALLICROUGHNESS`](./shaderpbrmetallicroughness/) |

**Returns:** This [`MaterialBuilder`](../materialbuilder/).

### withIridiscence(ImageBuilder) {#withiridiscence}

```java
public final MaterialBuilder withIridiscence(ImageBuilder imageFile)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withIridiscence(ImageBuilder, float) {#withiridiscence_1}

```java
public final MaterialBuilder withIridiscence(ImageBuilder imageFile, float factor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| factor | float |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withIridiscence(ImageBuilder, float, float) {#withiridiscence_2}

```java
public final MaterialBuilder withIridiscence(ImageBuilder imageFile, float factor, float ior)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| factor | float |  |
| ior | float |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withIridiscenceThickness(ImageBuilder) {#withiridiscencethickness}

```java
public final MaterialBuilder withIridiscenceThickness(ImageBuilder imageFile)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withIridiscenceThickness(ImageBuilder, float) {#withiridiscencethickness_1}

```java
public final MaterialBuilder withIridiscenceThickness(ImageBuilder imageFile, float min)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| min | float |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withIridiscenceThickness(ImageBuilder, float, float) {#withiridiscencethickness_2}

```java
public final MaterialBuilder withIridiscenceThickness(ImageBuilder imageFile, float min, float max)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| min | float |  |
| max | float |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withMetallicRoughness() {#withmetallicroughness}

```java
public final MaterialBuilder withMetallicRoughness()
```

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withMetallicRoughness(Nullable&lt;Float&gt;) {#withmetallicroughness_1}

```java
public final MaterialBuilder withMetallicRoughness(com.aspose.ms.System.Nullable<Float> metallic)
```

| Parameter | Type | Description |
| --- | --- | --- |
| metallic | Nullable<Float> |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withMetallicRoughness(Nullable&lt;Float&gt;, Nullable&lt;Float&gt;) {#withmetallicroughness_2}

```java
public final MaterialBuilder withMetallicRoughness(com.aspose.ms.System.Nullable<Float> metallic, com.aspose.ms.System.Nullable<Float> roughness)
```

| Parameter | Type | Description |
| --- | --- | --- |
| metallic | Nullable<Float> |  |
| roughness | Nullable<Float> |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withMetallicRoughness(ImageBuilder) {#withmetallicroughness_3}

```java
public final MaterialBuilder withMetallicRoughness(ImageBuilder imageFile)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withMetallicRoughness(ImageBuilder, Nullable&lt;Float&gt;) {#withmetallicroughness_4}

```java
public final MaterialBuilder withMetallicRoughness(ImageBuilder imageFile, com.aspose.ms.System.Nullable<Float> metallic)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| metallic | Nullable<Float> |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withMetallicRoughness(ImageBuilder, Nullable&lt;Float&gt;, Nullable&lt;Float&gt;) {#withmetallicroughness_5}

```java
public final MaterialBuilder withMetallicRoughness(ImageBuilder imageFile, com.aspose.ms.System.Nullable<Float> metallic, com.aspose.ms.System.Nullable<Float> roughness)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| metallic | Nullable<Float> |  |
| roughness | Nullable<Float> |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withMetallicRoughnessFallback(ImageBuilder, Vector4, ImageBuilder, Nullable&lt;Float&gt;, Nullable&lt;Float&gt;) {#withmetallicroughnessfallback}

```java
public final MaterialBuilder withMetallicRoughnessFallback(ImageBuilder baseColor, Vector4 rgba, ImageBuilder metallicRoughness, com.aspose.ms.System.Nullable<Float> metallic, com.aspose.ms.System.Nullable<Float> roughness)
```

| Parameter | Type | Description |
| --- | --- | --- |
| baseColor | ImageBuilder |  |
| rgba | Vector4 |  |
| metallicRoughness | ImageBuilder |  |
| metallic | Nullable<Float> |  |
| roughness | Nullable<Float> |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withMetallicRoughnessShader() {#withmetallicroughnessshader}

Sets `ShaderStyle`([`MaterialBuilder.getShaderStyle()`](./getshaderstyle/)/[`MaterialBuilder.setShaderStyle(String)`](./setshaderstyle/)) to use [`MaterialBuilder.SHADERPBRMETALLICROUGHNESS`](./shaderpbrmetallicroughness/).

```java
public final MaterialBuilder withMetallicRoughnessShader()
```

**Returns:** This [`MaterialBuilder`](../materialbuilder/).

### withNormal(ImageBuilder) {#withnormal}

```java
public final MaterialBuilder withNormal(ImageBuilder imageFile)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withNormal(ImageBuilder, float) {#withnormal_1}

```java
public final MaterialBuilder withNormal(ImageBuilder imageFile, float scale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| scale | float |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withOcclusion(ImageBuilder) {#withocclusion}

```java
public final MaterialBuilder withOcclusion(ImageBuilder imageFile)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withOcclusion(ImageBuilder, float) {#withocclusion_1}

```java
public final MaterialBuilder withOcclusion(ImageBuilder imageFile, float strength)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| strength | float |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withShader(String) {#withshader}

Sets `ShaderStyle`([`MaterialBuilder.getShaderStyle()`](./getshaderstyle/)/[`MaterialBuilder.setShaderStyle(String)`](./setshaderstyle/)).

```java
public final MaterialBuilder withShader(String shader)
```

| Parameter | Type | Description |
| --- | --- | --- |
| shader | String | A valid shader style, which can be one of these values: [`MaterialBuilder.SHADERUNLIT`](./shaderunlit/), [`MaterialBuilder.SHADERPBRMETALLICROUGHNESS`](./shaderpbrmetallicroughness/), [`MaterialBuilder.SHADERPBRSPECULARGLOSSINESS`](./shaderpbrspecularglossiness/) |

**Returns:** This [`MaterialBuilder`](../materialbuilder/).

### withSpecularColor(ImageBuilder) {#withspecularcolor}

```java
public final MaterialBuilder withSpecularColor(ImageBuilder imageFile)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withSpecularColor(ImageBuilder, Nullable&lt;Vector3&gt;) {#withspecularcolor_1}

```java
public final MaterialBuilder withSpecularColor(ImageBuilder imageFile, com.aspose.ms.System.Nullable<Vector3> rgb)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| rgb | Nullable<Vector3> |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withSpecularFactor(ImageBuilder, float) {#withspecularfactor}

```java
public final MaterialBuilder withSpecularFactor(ImageBuilder imageFile, float factor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| factor | float |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withSpecularGlossiness() {#withspecularglossiness}

```java
public final MaterialBuilder withSpecularGlossiness()
```

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withSpecularGlossiness(Nullable&lt;Vector3&gt;) {#withspecularglossiness_1}

```java
public final MaterialBuilder withSpecularGlossiness(com.aspose.ms.System.Nullable<Vector3> specular)
```

| Parameter | Type | Description |
| --- | --- | --- |
| specular | Nullable<Vector3> |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withSpecularGlossiness(Nullable&lt;Vector3&gt;, Nullable&lt;Float&gt;) {#withspecularglossiness_2}

Deprecated. This channel is used by KHR_materials_pbrSpecularGlossiness extension, which has been deprecated by Khronos; use WithSpecularColor instead.

```java
public final MaterialBuilder withSpecularGlossiness(com.aspose.ms.System.Nullable<Vector3> specular, com.aspose.ms.System.Nullable<Float> glossiness)
```

| Parameter | Type | Description |
| --- | --- | --- |
| specular | Nullable<Vector3> |  |
| glossiness | Nullable<Float> |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withSpecularGlossiness(ImageBuilder) {#withspecularglossiness_3}

```java
public final MaterialBuilder withSpecularGlossiness(ImageBuilder imageFile)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withSpecularGlossiness(ImageBuilder, Nullable&lt;Vector3&gt;) {#withspecularglossiness_4}

```java
public final MaterialBuilder withSpecularGlossiness(ImageBuilder imageFile, com.aspose.ms.System.Nullable<Vector3> specular)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| specular | Nullable<Vector3> |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withSpecularGlossiness(ImageBuilder, Nullable&lt;Vector3&gt;, Nullable&lt;Float&gt;) {#withspecularglossiness_5}

Deprecated. This channel is used by KHR_materials_pbrSpecularGlossiness extension, which has been deprecated by Khronos; use WithSpecularColor instead.

```java
public final MaterialBuilder withSpecularGlossiness(ImageBuilder imageFile, com.aspose.ms.System.Nullable<Vector3> specular, com.aspose.ms.System.Nullable<Float> glossiness)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| specular | Nullable<Vector3> |  |
| glossiness | Nullable<Float> |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withSpecularGlossinessShader() {#withspecularglossinessshader}

Deprecated. SpecularGlossiness has been deprecated by Khronos

```java
public final MaterialBuilder withSpecularGlossinessShader()
```

**Returns:** This [`MaterialBuilder`](../materialbuilder/).

Sets `ShaderStyle`([`MaterialBuilder.getShaderStyle()`](./getshaderstyle/)/[`MaterialBuilder.setShaderStyle(String)`](./setshaderstyle/)) to use [`MaterialBuilder.SHADERPBRSPECULARGLOSSINESS`](./shaderpbrspecularglossiness/).

### withTransmission(ImageBuilder, float) {#withtransmission}

```java
public final MaterialBuilder withTransmission(ImageBuilder imageFile, float intensity)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| intensity | float |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withUnlitShader() {#withunlitshader}

Sets `ShaderStyle`([`MaterialBuilder.getShaderStyle()`](./getshaderstyle/)/[`MaterialBuilder.setShaderStyle(String)`](./setshaderstyle/)) to use [`MaterialBuilder.SHADERUNLIT`](./shaderunlit/).

```java
public final MaterialBuilder withUnlitShader()
```

**Returns:** This [`MaterialBuilder`](../materialbuilder/).

### withVolumeAttenuation(Vector3, float) {#withvolumeattenuation}

```java
public final MaterialBuilder withVolumeAttenuation(Vector3 color, float distance)
```

| Parameter | Type | Description |
| --- | --- | --- |
| color | Vector3 |  |
| distance | float |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### withVolumeThickness(ImageBuilder, float) {#withvolumethickness}

```java
public final MaterialBuilder withVolumeThickness(ImageBuilder imageFile, float factor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| imageFile | ImageBuilder |  |
| factor | float |  |

**Returns:** [MaterialBuilder](../../../com.aspose.cad.fileformats.glb.materials/materialbuilder/)

### See Also

* class [BaseBuilder](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/)
* namespace [com.aspose.cad.fileformats.glb.materials](../../com.aspose.cad.fileformats.glb.materials/)
* assembly [Aspose.CAD](../../)

