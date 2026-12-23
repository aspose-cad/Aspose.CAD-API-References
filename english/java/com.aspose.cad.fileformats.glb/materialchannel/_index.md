---
title: "MaterialChannel Class"
linktitle: "MaterialChannel"
articleTitle: "MaterialChannel"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.MaterialChannel class. Represents a material sub-channel, which usually contains a texture.` ` Use `Material.Channels`(Materia..."
type: docs
weight: 340
url: "/java/com.aspose.cad.fileformats.glb/materialchannel/"
keywords: "MaterialChannel, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## MaterialChannel class

Represents a material sub-channel, which usually contains a texture.`
`
Use `Material.Channels`([`Material.getChannels()`](../material/#getchannels)) and [`Material.findChannel(String)`](../material/#findchannel) to access it.

This structure is not part of the gltf schema,
but wraps several components of the material
to have an homogeneous and easy to use API.

```java
public final class MaterialChannel extends com.aspose.ms.lang.Struct<MaterialChannel> implements Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [MaterialChannel](#constructor)() | Initializes a new instance of the MaterialChannel class. |
| [MaterialChannel](#constructor_1)(Material, String, TextureInfo&gt;, IMaterialParameter...) | Initializes a new instance of the MaterialChannel class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(MaterialChannel) |  |
| [clone](#clone)() |  |
| [equals](#equals)(Object) | `` |
| [equals](#equals_1)(MaterialChannel) |  |
| [getClass](#getclass)() |  |
| [getColor](#getcolor)() |  |
| [getFactor](#getfactor)(String) |  |
| [getKey](#getkey)() |  |
| [getLogicalParent](#getlogicalparent)() |  |
| [getParameter](#getparameter)() | Deprecated. Use Parameters[] |
| [getParameters](#getparameters)() |  |
| [getTexture](#gettexture)() | Returns the `Texture`([`MaterialChannel.getTexture()`](#gettexture)) instance used by this Material, or null. |
| [getTextureCoordinate](#gettexturecoordinate)() | Returns the index of texture's TEXCOORD_[index] attribute used for texture coordinate mapping. |
| [getTextureSampler](#gettexturesampler)() |  |
| [getTextureTransform](#gettexturetransform)() |  |
| [hasDefaultContent](#hasdefaultcontent)() |  |
| [hashCode](#hashcode)() | `` |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setColor](#setcolor)(Vector4) |  |
| [setFactor](#setfactor)(String, float) |  |
| [setParameter](#setparameter)(Vector4) | Deprecated. Use Parameters[] |
| [setTexture](#settexture)(int, ImageGlb) |  |
| [setTexture](#settexture_1)(int, ImageGlb, ImageGlb) |  |
| [setTexture](#settexture_2)(int, ImageGlb, ImageGlb, TextureWrapMode) |  |
| [setTexture](#settexture_3)(int, ImageGlb, ImageGlb, TextureWrapMode, TextureWrapMode) |  |
| [setTexture](#settexture_4)(int, ImageGlb, ImageGlb, TextureWrapMode, TextureWrapMode, TextureMipMapFilter) |  |
| [setTexture](#settexture_5)(int, ImageGlb, ImageGlb, TextureWrapMode, TextureWrapMode, TextureMipMapFilter, TextureInterpolationFilter) |  |
| [setTexture](#settexture_6)(int, Texture) |  |
| [setTransform](#settransform)(Vector2, Vector2) |  |
| [setTransform](#settransform_1)(Vector2, Vector2, float) |  |
| [setTransform](#settransform_2)(Vector2, Vector2, float, Nullable&lt;Integer&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### MaterialChannel() {#constructor}

Initializes a new instance of the MaterialChannel class.

### MaterialChannel(Material, String, TextureInfo&gt;, IMaterialParameter...) {#constructor_1}

Initializes a new instance of the MaterialChannel class.

| Parameter | Type | Description |
| --- | --- | --- |
| m | Material |  |
| key | String |  |
| texInfo | TextureInfo> |  |
| parameters | IMaterialParameter... |  |

### Clone() {#clone}

```java
public MaterialChannel Clone()
```

**Returns:** [MaterialChannel](../../com.aspose.cad.fileformats.glb/materialchannel/)

### CloneTo(MaterialChannel) {#cloneto}

```java
public void CloneTo(MaterialChannel that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | MaterialChannel |  |

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### equals(Object) {#equals}

``

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### equals(MaterialChannel) {#equals_1}

```java
public final boolean equals(MaterialChannel other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | MaterialChannel |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getColor() {#getcolor}

```java
public final Vector4 getColor()
```

**Returns:** [Vector4](../../com.aspose.cad.math/vector4/)

### getFactor(String) {#getfactor}

```java
public final float getFactor(String key)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | String |  |

**Returns:** float

### getKey() {#getkey}

```java
public final String getKey()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getLogicalParent() {#getlogicalparent}

```java
public final Material getLogicalParent()
```

**Returns:** [Material](../../com.aspose.cad.fileformats.glb/material/)

### getParameter() {#getparameter}

Deprecated. Use Parameters[]

```java
public final Vector4 getParameter()
```

**Returns:** the `Vector4` parameter of this channel. The meaning of the `Vector4.X`, `Vector4.Y`. `Vector4.Z` and `Vector4.W` depend on the type of channel.

Returns the `Vector4` parameter of this channel.
The meaning of the `Vector4.X`, `Vector4.Y`. `Vector4.Z` and `Vector4.W`
depend on the type of channel.

### getParameters() {#getparameters}

```java
public final com.aspose.ms.System.Collections.Generic.IGenericList<IMaterialParameter> getParameters()
```

**Returns:** IGenericList<[IMaterialParameter](../../com.aspose.cad.fileformats.glb/imaterialparameter/)>

### getTexture() {#gettexture}

Returns the `Texture`([`MaterialChannel.getTexture()`](#gettexture)) instance used by this Material, or null.

```java
public final Texture getTexture()
```

**Returns:** the `Texture`([`MaterialChannel.getTexture()`](#gettexture)) instance used by this Material, or null.

### getTextureCoordinate() {#gettexturecoordinate}

Returns the index of texture's TEXCOORD_[index] attribute used for texture coordinate mapping.

```java
public final int getTextureCoordinate()
```

**Returns:** the index of texture's TEXCOORD_[index] attribute used for texture coordinate mapping.

### getTextureSampler() {#gettexturesampler}

```java
public final TextureSampler getTextureSampler()
```

**Returns:** [TextureSampler](../../com.aspose.cad.fileformats.glb/texturesampler/)

### getTextureTransform() {#gettexturetransform}

```java
public final TextureTransform getTextureTransform()
```

**Returns:** [TextureTransform](../../com.aspose.cad.fileformats.glb/texturetransform/)

### hasDefaultContent() {#hasdefaultcontent}

```java
public final boolean hasDefaultContent()
```

**Returns:** boolean

### hashCode() {#hashcode}

``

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

### setColor(Vector4) {#setcolor}

```java
public final void setColor(Vector4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vector4 |  |

### setFactor(String, float) {#setfactor}

```java
public final void setFactor(String key, float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | String |  |
| value | float |  |

### setParameter(Vector4) {#setparameter}

Deprecated. Use Parameters[]

```java
public final void setParameter(Vector4 value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vector4 | the `Vector4` parameter of this channel. The meaning of the `Vector4.X`, `Vector4.Y`. `Vector4.Z` and `Vector4.W` depend on the type of channel. |

Sets the `Vector4` parameter of this channel.
The meaning of the `Vector4.X`, `Vector4.Y`. `Vector4.Z` and `Vector4.W`
depend on the type of channel.

### setTexture(int, ImageGlb) {#settexture}

```java
public final Texture setTexture(int texCoord, ImageGlb primaryImg)
```

| Parameter | Type | Description |
| --- | --- | --- |
| texCoord | int |  |
| primaryImg | ImageGlb |  |

**Returns:** [Texture](../../com.aspose.cad.fileformats.glb/texture/)

### setTexture(int, ImageGlb, ImageGlb) {#settexture_1}

```java
public final Texture setTexture(int texCoord, ImageGlb primaryImg, ImageGlb fallbackImg)
```

| Parameter | Type | Description |
| --- | --- | --- |
| texCoord | int |  |
| primaryImg | ImageGlb |  |
| fallbackImg | ImageGlb |  |

**Returns:** [Texture](../../com.aspose.cad.fileformats.glb/texture/)

### setTexture(int, ImageGlb, ImageGlb, TextureWrapMode) {#settexture_2}

```java
public final Texture setTexture(int texCoord, ImageGlb primaryImg, ImageGlb fallbackImg, TextureWrapMode ws)
```

| Parameter | Type | Description |
| --- | --- | --- |
| texCoord | int |  |
| primaryImg | ImageGlb |  |
| fallbackImg | ImageGlb |  |
| ws | TextureWrapMode |  |

**Returns:** [Texture](../../com.aspose.cad.fileformats.glb/texture/)

### setTexture(int, ImageGlb, ImageGlb, TextureWrapMode, TextureWrapMode) {#settexture_3}

```java
public final Texture setTexture(int texCoord, ImageGlb primaryImg, ImageGlb fallbackImg, TextureWrapMode ws, TextureWrapMode wt)
```

| Parameter | Type | Description |
| --- | --- | --- |
| texCoord | int |  |
| primaryImg | ImageGlb |  |
| fallbackImg | ImageGlb |  |
| ws | TextureWrapMode |  |
| wt | TextureWrapMode |  |

**Returns:** [Texture](../../com.aspose.cad.fileformats.glb/texture/)

### setTexture(int, ImageGlb, ImageGlb, TextureWrapMode, TextureWrapMode, TextureMipMapFilter) {#settexture_4}

```java
public final Texture setTexture(int texCoord, ImageGlb primaryImg, ImageGlb fallbackImg, TextureWrapMode ws, TextureWrapMode wt, TextureMipMapFilter min)
```

| Parameter | Type | Description |
| --- | --- | --- |
| texCoord | int |  |
| primaryImg | ImageGlb |  |
| fallbackImg | ImageGlb |  |
| ws | TextureWrapMode |  |
| wt | TextureWrapMode |  |
| min | TextureMipMapFilter |  |

**Returns:** [Texture](../../com.aspose.cad.fileformats.glb/texture/)

### setTexture(int, ImageGlb, ImageGlb, TextureWrapMode, TextureWrapMode, TextureMipMapFilter, TextureInterpolationFilter) {#settexture_5}

```java
public final Texture setTexture(int texCoord, ImageGlb primaryImg, ImageGlb fallbackImg, TextureWrapMode ws, TextureWrapMode wt, TextureMipMapFilter min, TextureInterpolationFilter mag)
```

| Parameter | Type | Description |
| --- | --- | --- |
| texCoord | int |  |
| primaryImg | ImageGlb |  |
| fallbackImg | ImageGlb |  |
| ws | TextureWrapMode |  |
| wt | TextureWrapMode |  |
| min | TextureMipMapFilter |  |
| mag | TextureInterpolationFilter |  |

**Returns:** [Texture](../../com.aspose.cad.fileformats.glb/texture/)

### setTexture(int, Texture) {#settexture_6}

```java
public final void setTexture(int texSet, Texture tex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| texSet | int |  |
| tex | Texture |  |

### setTransform(Vector2, Vector2) {#settransform}

```java
public final void setTransform(Vector2 offset, Vector2 scale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | Vector2 |  |
| scale | Vector2 |  |

### setTransform(Vector2, Vector2, float) {#settransform_1}

```java
public final void setTransform(Vector2 offset, Vector2 scale, float rotation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | Vector2 |  |
| scale | Vector2 |  |
| rotation | float |  |

### setTransform(Vector2, Vector2, float, Nullable&lt;Integer&gt;) {#settransform_2}

```java
public final void setTransform(Vector2 offset, Vector2 scale, float rotation, com.aspose.ms.System.Nullable<Integer> texCoordOverride)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | Vector2 |  |
| scale | Vector2 |  |
| rotation | float |  |
| texCoordOverride | Nullable<Integer> |  |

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

* namespace [com.aspose.cad.fileformats.glb](../../com.aspose.cad.fileformats.glb/)
* assembly [Aspose.CAD](../../)

