---
title: "TextureSampler Class"
linktitle: "TextureSampler"
articleTitle: "TextureSampler"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.TextureSampler class. Texture sampler properties for filtering and wrapping modes."
type: docs
weight: 520
url: "/java/com.aspose.cad.fileformats.glb/texturesampler/"
keywords: "TextureSampler, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TextureSampler class

[Texture](../texture/) sampler properties for filtering and wrapping modes.

```java
public final class TextureSampler extends LogicalChildOfRoot
```

## Methods

| Name | Description |
| --- | --- |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#_setlogicalparent)(GlbData, int) |  |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb.collections/ichildof/#_setlogicalparent)(TParent, int) |  |
| static [areEqualByContent](#areequalbycontent)(TextureSampler, TextureSampler) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| static [getContentComparer](#getcontentcomparer)() |  |
| [getContentHashCode](#getcontenthashcode)() |  |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getLogicalIndex](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalindex)() | Returns the zero-based index of this object in the Logical resources of [`GlbData`](../glbdata/). |
| [getLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalparent)() | Returns the [`GlbData`](../glbdata/) instance that owns this object. |
| [getMagFilter](#getmagfilter)() | Returns the texture magnification filter. |
| [getMinFilter](#getminfilter)() | Returns the texture minification filter. |
| [getName](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getname)() | Returns the display text name, or null. |
| [getWrapS](#getwraps)() |  |
| [getWrapT](#getwrapt)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| static [renameLogicalElements](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#renamelogicalelements)(IGenericEnumerable&lt;T&gt;, String) | Renames all the unnamed and duplicate name items in the collection so all the items have a unique valid name. |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [setName](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#setname)(String) | Sets the display text name, or null. |
| [toString](#tostring)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### areEqualByContent(TextureSampler, TextureSampler) {#areequalbycontent}

```java
public static boolean areEqualByContent(TextureSampler x, TextureSampler y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | TextureSampler |  |
| y | TextureSampler |  |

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
public static com.aspose.ms.System.Collections.Generic.IGenericEqualityComparer<TextureSampler> getContentComparer()
```

**Returns:** IGenericEqualityComparer<[TextureSampler](../../../com.aspose.cad.fileformats.glb/texturesampler/)>

### getContentHashCode() {#getcontenthashcode}

```java
public int getContentHashCode()
```

**Returns:** int

### getMagFilter() {#getmagfilter}

Returns the texture magnification filter.

If value is Default, it must be interpreted by the runtime as "best fit"

```java
public TextureInterpolationFilter getMagFilter()
```

**Returns:** the texture magnification filter. If value is Default, it must be interpreted by the runtime as "best fit".

### getMinFilter() {#getminfilter}

Returns the texture minification filter.

If value is Default, it must be interpreted by the runtime as "best fit"

```java
public TextureMipMapFilter getMinFilter()
```

**Returns:** the texture minification filter. If value is Default, it must be interpreted by the runtime as "best fit".

### getWrapS() {#getwraps}

```java
public TextureWrapMode getWrapS()
```

**Returns:** [TextureWrapMode](../../../com.aspose.cad.fileformats.glb/texturewrapmode/)

### getWrapT() {#getwrapt}

```java
public TextureWrapMode getWrapT()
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

* class [LogicalChildOfRoot](../logicalchildofroot/)
* namespace [com.aspose.cad.fileformats.glb](../../com.aspose.cad.fileformats.glb/)
* assembly [Aspose.CAD](../../)

