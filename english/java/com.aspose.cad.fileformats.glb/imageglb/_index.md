---
title: "ImageGlb Class"
linktitle: "ImageGlb"
articleTitle: "ImageGlb"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.ImageGlb class. Image data used to create a texture. Image MAY be referenced by an URI (or IRI) or a buffer view index."
type: docs
weight: 290
url: "/java/com.aspose.cad.fileformats.glb/imageglb/"
keywords: "ImageGlb, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ImageGlb class

Image data used to create a texture. Image **MAY** be referenced by an URI (or IRI) or a buffer view index.

```java
public final class ImageGlb extends LogicalChildOfRoot
```

## Methods

| Name | Description |
| --- | --- |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#_setlogicalparent)(GlbData, int) |  |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb.collections/ichildof/)(TParent, int) |  |
| [equals](#equals)(Object) |  |
| [getAlternateWriteFileName](#getalternatewritefilename)() | When set to a FileName or a relative File Path, it will be used as the file name of the texture being written.` ` When null, a default file name will be used. |
| [getClass](#getclass)() |  |
| [getContent](#getcontent)() | Returns the in-memory representation of the image file. |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getLogicalIndex](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalindex)() | Returns the zero-based index of this object in the Logical resources of [`GlbData`](../glbdata/). |
| [getLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalparent)() | Returns the [`GlbData`](../glbdata/) instance that owns this object. |
| [getName](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getname)() | Returns the display text name, or null. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| static [renameLogicalElements](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#renamelogicalelements)(IGenericEnumerable&lt;T&gt;, String) | Renames all the unnamed and duplicate name items in the collection so all the items have a unique valid name. |
| [setAlternateWriteFileName](#setalternatewritefilename)(String) | When set to a FileName or a relative File Path, it will be used as the file name of the texture being written.` ` When null, a default file name will be used. |
| [setContent](#setcontent)(MemoryImage) | Sets the in-memory representation of the image file. |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [setName](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#setname)(String) | Sets the display text name, or null. |
| [toString](#tostring)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAlternateWriteFileName() {#getalternatewritefilename}

When set to a FileName or a relative File Path,
it will be used as the file name of the texture being written.`
`
When null, a default file name will be used.

if not sure about the image extension, using .* as extension will replace
the extension with the appropiate one at the time of writing.

For more advanced scenarios, you can also use: `WriteSettings.ImageWriteCallback`([`WriteSettings.getImageWriteCallback_internalized()`](../writesettings/)/[`WriteSettings.setImageWriteCallback_internalized(ImageWriterCallback)`](../writesettings/))

```java
public String getAlternateWriteFileName()
```

**Returns:** when set to a FileName or a relative File Path, it will be used as the file name of the texture being written. When null, a default file name will be used. if not sure about the image extension, using .* as extension will replace the extension with the appropiate one at the time of writing. For more advanced scenarios, you can also use: `WriteSettings.ImageWriteCallback`([`WriteSettings.getImageWriteCallback_internalized()`](../writesettings/)/[`WriteSettings.setImageWriteCallback_internalized(ImageWriterCallback)`](../writesettings/)).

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

### setAlternateWriteFileName(String) {#setalternatewritefilename}

When set to a FileName or a relative File Path,
it will be used as the file name of the texture being written.`
`
When null, a default file name will be used.

if not sure about the image extension, using .* as extension will replace
the extension with the appropiate one at the time of writing.

For more advanced scenarios, you can also use: `WriteSettings.ImageWriteCallback`([`WriteSettings.getImageWriteCallback_internalized()`](../writesettings/)/[`WriteSettings.setImageWriteCallback_internalized(ImageWriterCallback)`](../writesettings/))

```java
public void setAlternateWriteFileName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | when set to a FileName or a relative File Path, it will be used as the file name of the texture being written. When null, a default file name will be used. if not sure about the image extension, using .* as extension will replace the extension with the appropiate one at the time of writing. For more advanced scenarios, you can also use: `WriteSettings.ImageWriteCallback`([`WriteSettings.getImageWriteCallback_internalized()`](../writesettings/)/[`WriteSettings.setImageWriteCallback_internalized(ImageWriterCallback)`](../writesettings/)). |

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

