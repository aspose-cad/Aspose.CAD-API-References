---
title: "ImageBuilder Class"
linktitle: "ImageBuilder"
articleTitle: "ImageBuilder"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.materials.ImageBuilder class. Represents an image that can be used at `TextureBuilder.PrimaryImage`(TextureBuilder.getPrimaryI..."
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.glb.materials/imagebuilder/"
keywords: "ImageBuilder, com.aspose.cad.fileformats.glb.materials, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ImageBuilder class

Represents an image that can be used at `TextureBuilder.PrimaryImage`([`TextureBuilder.getPrimaryImage()`](../texturebuilder/getprimaryimage/)/[`TextureBuilder.setPrimaryImage(ImageBuilder)`](../texturebuilder/setprimaryimage/)) and `TextureBuilder.FallbackImage`([`TextureBuilder.getFallbackImage()`](../texturebuilder/getfallbackimage/)/[`TextureBuilder.setFallbackImage(ImageBuilder)`](../texturebuilder/setfallbackimage/)).

```java
public final class ImageBuilder extends BaseBuilder
```

## Methods

| Name | Description |
| --- | --- |
| static [areEqualByContent](#areequalbycontent)(ImageBuilder, ImageBuilder) |  |
| [equals](#equals)(Object) |  |
| static [from](#from)(MemoryImage) |  |
| static [from](#from_1)(MemoryImage, String) |  |
| static [from](#from_2)(MemoryImage, String, JsonContent) |  |
| [getAlternateWriteFileName](#getalternatewritefilename)() | When set to a FileName or a relative File Path, it will be used to write the texture. |
| [getClass](#getclass)() |  |
| [getContent](#getcontent)() | Returns the in-memory representation of the image file. |
| static [getContentHashCode](#getcontenthashcode)(ImageBuilder) |  |
| [getExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getextras)() | Returns the custom data of this object. |
| [getName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#getname)() | Returns the display text name, or null. |
| [hashCode](#hashcode)() |  |
| static [isEmpty](#isempty)(ImageBuilder) |  |
| static [isValid](#isvalid)(ImageBuilder) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAlternateWriteFileName](#setalternatewritefilename)(String) | When set to a FileName or a relative File Path, it will be used to write the texture. |
| [setContent](#setcontent)(MemoryImage) | Sets the in-memory representation of the image file. |
| [setExtras](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setextras)(JsonContent) | Sets the custom data of this object. |
| [setName](../../com.aspose.cad.fileformats.glb.geometry/basebuilder/#setname)(String) | Sets the display text name, or null. |
| [toString](#tostring)() |  |
| static [to_ImageBuilder](#to_imagebuilder)(ArraySegment&lt;Byte&gt;) |  |
| static [to_ImageBuilder](#to_imagebuilder_1)(byte[]) |  |
| static [to_ImageBuilder](#to_imagebuilder_2)(String) |  |
| static [to_ImageBuilder](#to_imagebuilder_3)(MemoryImage) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### areEqualByContent(ImageBuilder, ImageBuilder) {#areequalbycontent}

```java
public static boolean areEqualByContent(ImageBuilder x, ImageBuilder y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | ImageBuilder |  |
| y | ImageBuilder |  |

**Returns:** boolean

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### from(MemoryImage) {#from}

```java
public static ImageBuilder from(MemoryImage content)
```

| Parameter | Type | Description |
| --- | --- | --- |
| content | MemoryImage |  |

**Returns:** [ImageBuilder](../../../com.aspose.cad.fileformats.glb.materials/imagebuilder/)

### from(MemoryImage, String) {#from_1}

```java
public static ImageBuilder from(MemoryImage content, String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| content | MemoryImage |  |
| name | String |  |

**Returns:** [ImageBuilder](../../../com.aspose.cad.fileformats.glb.materials/imagebuilder/)

### from(MemoryImage, String, JsonContent) {#from_2}

```java
public static ImageBuilder from(MemoryImage content, String name, JsonContent extras)
```

| Parameter | Type | Description |
| --- | --- | --- |
| content | MemoryImage |  |
| name | String |  |
| extras | JsonContent |  |

**Returns:** [ImageBuilder](../../../com.aspose.cad.fileformats.glb.materials/imagebuilder/)

### getAlternateWriteFileName() {#getalternatewritefilename}

When set to a FileName or a relative File Path, it will be used to write the texture.

When null, the default file name will be used.

if not sure about the image extension, using ".*" as extension will replace
the extension with the appropiate one before writing.

```java
public String getAlternateWriteFileName()
```

**Returns:** when set to a FileName or a relative File Path, it will be used to write the texture. When null, the default file name will be used. if not sure about the image extension, using ".*" as extension will replace the extension with the appropiate one before writing.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getContent() {#getcontent}

Returns the in-memory representation of the image file.

```java
public MemoryImage getContent()
```

**Returns:** the in-memory representation of the image file.

### getContentHashCode(ImageBuilder) {#getcontenthashcode}

```java
public static int getContentHashCode(ImageBuilder x)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | ImageBuilder |  |

**Returns:** int

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isEmpty(ImageBuilder) {#isempty}

```java
public static boolean isEmpty(ImageBuilder ib)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ib | ImageBuilder |  |

**Returns:** boolean

### isValid(ImageBuilder) {#isvalid}

```java
public static boolean isValid(ImageBuilder ib)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ib | ImageBuilder |  |

**Returns:** boolean

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setAlternateWriteFileName(String) {#setalternatewritefilename}

When set to a FileName or a relative File Path, it will be used to write the texture.

When null, the default file name will be used.

if not sure about the image extension, using ".*" as extension will replace
the extension with the appropiate one before writing.

```java
public void setAlternateWriteFileName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | when set to a FileName or a relative File Path, it will be used to write the texture. When null, the default file name will be used. if not sure about the image extension, using ".*" as extension will replace the extension with the appropiate one before writing. |

### setContent(MemoryImage) {#setcontent}

Sets the in-memory representation of the image file.

```java
public void setContent(MemoryImage value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | MemoryImage | the in-memory representation of the image file. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### to_ImageBuilder(ArraySegment&lt;Byte&gt;) {#to_imagebuilder}

```java
public static ImageBuilder to_ImageBuilder(com.aspose.ms.System.ArraySegment<Byte> image)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image | ArraySegment<Byte> |  |

**Returns:** [ImageBuilder](../../../com.aspose.cad.fileformats.glb.materials/imagebuilder/)

### to_ImageBuilder(byte[]) {#to_imagebuilder_1}

```java
public static ImageBuilder to_ImageBuilder(byte[] image)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image | byte[] |  |

**Returns:** [ImageBuilder](../../../com.aspose.cad.fileformats.glb.materials/imagebuilder/)

### to_ImageBuilder(String) {#to_imagebuilder_2}

```java
public static ImageBuilder to_ImageBuilder(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String |  |

**Returns:** [ImageBuilder](../../../com.aspose.cad.fileformats.glb.materials/imagebuilder/)

### to_ImageBuilder(MemoryImage) {#to_imagebuilder_3}

```java
public static ImageBuilder to_ImageBuilder(MemoryImage content)
```

| Parameter | Type | Description |
| --- | --- | --- |
| content | MemoryImage |  |

**Returns:** [ImageBuilder](../../../com.aspose.cad.fileformats.glb.materials/imagebuilder/)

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
* namespace [com.aspose.cad.fileformats.glb.materials](../../com.aspose.cad.fileformats.glb.materials/)
* assembly [Aspose.CAD](../../)

