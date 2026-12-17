---
title: "TextureBuilder Class"
linktitle: "TextureBuilder"
articleTitle: "TextureBuilder"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.materials.TextureBuilder class. Represents the texture used by a ChannelBuilder"
type: docs
weight: 100
url: "/java/com.aspose.cad.fileformats.glb.materials/texturebuilder/"
keywords: "TextureBuilder, com.aspose.cad.fileformats.glb.materials, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TextureBuilder class

Represents the texture used by a [`ChannelBuilder`](../channelbuilder/)

```java
public class TextureBuilder extends BaseBuilder
```

## Methods

| Name | Description |
| --- | --- |
| static [areEqualByContent](#areequalbycontent)(TextureBuilder, TextureBuilder) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| static [getContentComparer](#getcontentcomparer)() |  |
| static [getContentHashCode](#getcontenthashcode)(TextureBuilder) |  |
| [getCoordinateSet](#getcoordinateset)() |  |
| [getExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getextras)() | Returns the custom data of this object. |
| [getFallbackImage](#getfallbackimage)() | Returns the fallback image bytes to use by this `TextureBuilder`, Supported formats are: PNG, JPG. |
| [getMagFilter](#getmagfilter)() |  |
| [getMinFilter](#getminfilter)() |  |
| [getName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getname)() | Returns the display text name, or null. |
| [getPrimaryImage](#getprimaryimage)() | Returns the default image bytes to use by this `TextureBuilder`, Supported formats are: PNG, JPG, DDS, WEBP and KTX2 |
| [getTransform](#gettransform)() |  |
| [getWrapS](#getwraps)() |  |
| [getWrapT](#getwrapt)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCoordinateSet](#setcoordinateset)(int) |  |
| [setExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setextras)(JsonContent) | Sets the custom data of this object. |
| [setFallbackImage](#setfallbackimage)(ImageBuilder) | Sets the fallback image bytes to use by this `TextureBuilder`, Supported formats are: PNG, JPG. |
| [setMagFilter](#setmagfilter)(TextureInterpolationFilter) |  |
| [setMinFilter](#setminfilter)(TextureMipMapFilter) |  |
| [setName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setname)(String) | Sets the display text name, or null. |
| [setPrimaryImage](#setprimaryimage)(ImageBuilder) | Sets the default image bytes to use by this `TextureBuilder`, Supported formats are: PNG, JPG, DDS, WEBP and KTX2 |
| [setWrapS](#setwraps)(TextureWrapMode) |  |
| [setWrapT](#setwrapt)(TextureWrapMode) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [withCoordinateSet](#withcoordinateset)(int) |  |
| [withFallbackImage](#withfallbackimage)(ImageBuilder) |  |
| [withPrimaryImage](#withprimaryimage)(ImageBuilder) |  |
| [withSampler](#withsampler)(TextureWrapMode, TextureWrapMode) |  |
| [withSampler](#withsampler_1)(TextureWrapMode, TextureWrapMode, TextureMipMapFilter) |  |
| [withSampler](#withsampler_2)(TextureWrapMode, TextureWrapMode, TextureMipMapFilter, TextureInterpolationFilter) |  |
| [withTransform](#withtransform)(float, float) |  |
| [withTransform](#withtransform_1)(float, float, float) |  |
| [withTransform](#withtransform_2)(float, float, float, float) |  |
| [withTransform](#withtransform_3)(float, float, float, float, float) |  |
| [withTransform](#withtransform_4)(float, float, float, float, float, Nullable&lt;Integer&gt;) |  |
| [withTransform](#withtransform_5)(Vector2, Vector2) |  |
| [withTransform](#withtransform_6)(Vector2, Vector2, float) |  |
| [withTransform](#withtransform_7)(Vector2, Vector2, float, Nullable&lt;Integer&gt;) |  |

### areEqualByContent(TextureBuilder, TextureBuilder) {#areequalbycontent}

```java
public static boolean areEqualByContent(TextureBuilder x, TextureBuilder y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | TextureBuilder |  |
| y | TextureBuilder |  |

**Returns:** boolean

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getContentComparer() {#getcontentcomparer}

```java
public static com.aspose.ms.System.Collections.Generic.IGenericEqualityComparer<TextureBuilder> getContentComparer()
```

**Returns:** IGenericEqualityComparer<[TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)>

### getContentHashCode(TextureBuilder) {#getcontenthashcode}

```java
public static int getContentHashCode(TextureBuilder x)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | TextureBuilder |  |

**Returns:** int

### getCoordinateSet() {#getcoordinateset}

```java
public final int getCoordinateSet()
```

**Returns:** int

### getFallbackImage() {#getfallbackimage}

Returns the fallback image bytes to use by this [`TextureBuilder`](../texturebuilder/),
Supported formats are: PNG, JPG.

```java
public final ImageBuilder getFallbackImage()
```

**Returns:** the fallback image bytes to use by this [`TextureBuilder`](../texturebuilder/), Supported formats are: PNG, JPG.

### getMagFilter() {#getmagfilter}

```java
public final TextureInterpolationFilter getMagFilter()
```

**Returns:** [TextureInterpolationFilter](../../../com.aspose.cad.fileformats.glb/textureinterpolationfilter/)

### getMinFilter() {#getminfilter}

```java
public final TextureMipMapFilter getMinFilter()
```

**Returns:** [TextureMipMapFilter](../../../com.aspose.cad.fileformats.glb/texturemipmapfilter/)

### getPrimaryImage() {#getprimaryimage}

Returns the default image bytes to use by this [`TextureBuilder`](../texturebuilder/),
Supported formats are: PNG, JPG, DDS, WEBP and KTX2

```java
public final ImageBuilder getPrimaryImage()
```

**Returns:** the default image bytes to use by this [`TextureBuilder`](../texturebuilder/), Supported formats are: PNG, JPG, DDS, WEBP and KTX2.

### getTransform() {#gettransform}

```java
public final TextureTransformBuilder getTransform()
```

**Returns:** [TextureTransformBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturetransformbuilder/)

### getWrapS() {#getwraps}

```java
public final TextureWrapMode getWrapS()
```

**Returns:** [TextureWrapMode](../../../com.aspose.cad.fileformats.glb/texturewrapmode/)

### getWrapT() {#getwrapt}

```java
public final TextureWrapMode getWrapT()
```

**Returns:** [TextureWrapMode](../../../com.aspose.cad.fileformats.glb/texturewrapmode/)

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

### setCoordinateSet(int) {#setcoordinateset}

```java
public final void setCoordinateSet(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setFallbackImage(ImageBuilder) {#setfallbackimage}

Sets the fallback image bytes to use by this [`TextureBuilder`](../texturebuilder/),
Supported formats are: PNG, JPG.

```java
public final void setFallbackImage(ImageBuilder value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ImageBuilder | the fallback image bytes to use by this `TextureBuilder`, Supported formats are: PNG, JPG. |

### setMagFilter(TextureInterpolationFilter) {#setmagfilter}

```java
public final void setMagFilter(TextureInterpolationFilter value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TextureInterpolationFilter |  |

### setMinFilter(TextureMipMapFilter) {#setminfilter}

```java
public final void setMinFilter(TextureMipMapFilter value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TextureMipMapFilter |  |

### setPrimaryImage(ImageBuilder) {#setprimaryimage}

Sets the default image bytes to use by this [`TextureBuilder`](../texturebuilder/),
Supported formats are: PNG, JPG, DDS, WEBP and KTX2

```java
public final void setPrimaryImage(ImageBuilder value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ImageBuilder | the default image bytes to use by this `TextureBuilder`, Supported formats are: PNG, JPG, DDS, WEBP and KTX2. |

### setWrapS(TextureWrapMode) {#setwraps}

```java
public final void setWrapS(TextureWrapMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TextureWrapMode |  |

### setWrapT(TextureWrapMode) {#setwrapt}

```java
public final void setWrapT(TextureWrapMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TextureWrapMode |  |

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

### withCoordinateSet(int) {#withcoordinateset}

```java
public final TextureBuilder withCoordinateSet(int cset)
```

| Parameter | Type | Description |
| --- | --- | --- |
| cset | int |  |

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

### withFallbackImage(ImageBuilder) {#withfallbackimage}

```java
public final TextureBuilder withFallbackImage(ImageBuilder image)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image | ImageBuilder |  |

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

### withPrimaryImage(ImageBuilder) {#withprimaryimage}

```java
public final TextureBuilder withPrimaryImage(ImageBuilder image)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image | ImageBuilder |  |

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

### withSampler(TextureWrapMode, TextureWrapMode) {#withsampler}

```java
public final TextureBuilder withSampler(TextureWrapMode ws, TextureWrapMode wt)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ws | TextureWrapMode |  |
| wt | TextureWrapMode |  |

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

### withSampler(TextureWrapMode, TextureWrapMode, TextureMipMapFilter) {#withsampler_1}

```java
public final TextureBuilder withSampler(TextureWrapMode ws, TextureWrapMode wt, TextureMipMapFilter min)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ws | TextureWrapMode |  |
| wt | TextureWrapMode |  |
| min | TextureMipMapFilter |  |

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

### withSampler(TextureWrapMode, TextureWrapMode, TextureMipMapFilter, TextureInterpolationFilter) {#withsampler_2}

```java
public final TextureBuilder withSampler(TextureWrapMode ws, TextureWrapMode wt, TextureMipMapFilter min, TextureInterpolationFilter mag)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ws | TextureWrapMode |  |
| wt | TextureWrapMode |  |
| min | TextureMipMapFilter |  |
| mag | TextureInterpolationFilter |  |

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

### withTransform(float, float) {#withtransform}

```java
public final TextureBuilder withTransform(float offsetX, float offsetY)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offsetX | float |  |
| offsetY | float |  |

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

### withTransform(float, float, float) {#withtransform_1}

```java
public final TextureBuilder withTransform(float offsetX, float offsetY, float scaleX)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offsetX | float |  |
| offsetY | float |  |
| scaleX | float |  |

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

### withTransform(float, float, float, float) {#withtransform_2}

```java
public final TextureBuilder withTransform(float offsetX, float offsetY, float scaleX, float scaleY)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offsetX | float |  |
| offsetY | float |  |
| scaleX | float |  |
| scaleY | float |  |

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

### withTransform(float, float, float, float, float) {#withtransform_3}

```java
public final TextureBuilder withTransform(float offsetX, float offsetY, float scaleX, float scaleY, float rotation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offsetX | float |  |
| offsetY | float |  |
| scaleX | float |  |
| scaleY | float |  |
| rotation | float |  |

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

### withTransform(float, float, float, float, float, Nullable&lt;Integer&gt;) {#withtransform_4}

```java
public final TextureBuilder withTransform(float offsetX, float offsetY, float scaleX, float scaleY, float rotation, com.aspose.ms.System.Nullable<Integer> coordSetOverride)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offsetX | float |  |
| offsetY | float |  |
| scaleX | float |  |
| scaleY | float |  |
| rotation | float |  |
| coordSetOverride | Nullable<Integer> |  |

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

### withTransform(Vector2, Vector2) {#withtransform_5}

```java
public final TextureBuilder withTransform(Vector2 offset, Vector2 scale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | Vector2 |  |
| scale | Vector2 |  |

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

### withTransform(Vector2, Vector2, float) {#withtransform_6}

```java
public final TextureBuilder withTransform(Vector2 offset, Vector2 scale, float rotation)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | Vector2 |  |
| scale | Vector2 |  |
| rotation | float |  |

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

### withTransform(Vector2, Vector2, float, Nullable&lt;Integer&gt;) {#withtransform_7}

```java
public final TextureBuilder withTransform(Vector2 offset, Vector2 scale, float rotation, com.aspose.ms.System.Nullable<Integer> coordSetOverride)
```

| Parameter | Type | Description |
| --- | --- | --- |
| offset | Vector2 |  |
| scale | Vector2 |  |
| rotation | float |  |
| coordSetOverride | Nullable<Integer> |  |

**Returns:** [TextureBuilder](../../../com.aspose.cad.fileformats.glb.materials/texturebuilder/)

### See Also

* class [BaseBuilder](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/)
* namespace [com.aspose.cad.fileformats.glb.materials](../../com.aspose.cad.fileformats.glb.materials/)
* assembly [Aspose.CAD](../../)

