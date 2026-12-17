---
title: "Texture Class"
linktitle: "Texture"
articleTitle: "Texture"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.Texture class. A texture and its sampler."
type: docs
weight: 490
url: "/java/com.aspose.cad.fileformats.glb/texture/"
keywords: "Texture, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Texture class

A texture and its sampler.

```java
public final class Texture extends LogicalChildOfRoot
```

## Methods

| Name | Description |
| --- | --- |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#_setlogicalparent)(GlbData, int) |  |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb.collections/ichildof/#_setlogicalparent)(TParent, int) |  |
| [clearImages](#clearimages)() |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getFallbackImage](#getfallbackimage)() |  |
| [getLogicalIndex](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalindex)() | Returns the zero-based index of this object in the Logical resources of [`GlbData`](../glbdata/). |
| [getLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalparent)() | Returns the [`GlbData`](../glbdata/) instance that owns this object. |
| [getName](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getname)() | Returns the display text name, or null. |
| [getPrimaryImage](#getprimaryimage)() |  |
| [getSampler](#getsampler)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| static [renameLogicalElements](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#renamelogicalelements)(IGenericEnumerable&lt;T&gt;, String) | Renames all the unnamed and duplicate name items in the collection so all the items have a unique valid name. |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [setImage](#setimage)(ImageGlb) |  |
| [setImages](#setimages)(ImageGlb, ImageGlb) |  |
| [setName](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#setname)(String) | Sets the display text name, or null. |
| [setSampler](#setsampler)(TextureSampler) |  |
| [toString](#tostring)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### clearImages() {#clearimages}

```java
public void clearImages()
```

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

### getFallbackImage() {#getfallbackimage}

```java
public ImageGlb getFallbackImage()
```

**Returns:** [ImageGlb](../../../com.aspose.cad.fileformats.glb/imageglb/)

### getPrimaryImage() {#getprimaryimage}

```java
public ImageGlb getPrimaryImage()
```

**Returns:** [ImageGlb](../../../com.aspose.cad.fileformats.glb/imageglb/)

### getSampler() {#getsampler}

```java
public TextureSampler getSampler()
```

**Returns:** [TextureSampler](../../../com.aspose.cad.fileformats.glb/texturesampler/)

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

### setImage(ImageGlb) {#setimage}

```java
public void setImage(ImageGlb primaryImage)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primaryImage | ImageGlb |  |

### setImages(ImageGlb, ImageGlb) {#setimages}

```java
public void setImages(ImageGlb primaryImage, ImageGlb fallbackImage)
```

| Parameter | Type | Description |
| --- | --- | --- |
| primaryImage | ImageGlb |  |
| fallbackImage | ImageGlb |  |

### setSampler(TextureSampler) {#setsampler}

```java
public void setSampler(TextureSampler value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | TextureSampler |  |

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

