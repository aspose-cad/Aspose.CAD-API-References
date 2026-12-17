---
title: "BufferView Class"
linktitle: "BufferView"
articleTitle: "BufferView"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.BufferView class. A view into a buffer generally representing a subset of the buffer."
type: docs
weight: 120
url: "/java/com.aspose.cad.fileformats.glb/bufferview/"
keywords: "BufferView, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## BufferView class

A view into a buffer generally representing a subset of the buffer.

```java
public final class BufferView extends LogicalChildOfRoot
```

## Methods

| Name | Description |
| --- | --- |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#_setlogicalparent)(GlbData, int) |  |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb.collections/ichildof/#_setlogicalparent)(TParent, int) |  |
| [equals](#equals)(Object) |  |
| [findAccessors](#findaccessors)() | Finds all the accessors using this BufferView |
| [findImages](#findimages)() |  |
| [getByteStride](#getbytestride)() | Returns the number of bytes between the beginnings of successive elements, or Zero. |
| [getClass](#getclass)() |  |
| [getContent](#getcontent)() | Returns the actual bytes defined by this `BufferView` |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getLogicalIndex](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalindex)() | Returns the zero-based index of this object in the Logical resources of [`GlbData`](../glbdata/). |
| [getLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalparent)() | Returns the [`GlbData`](../glbdata/) instance that owns this object. |
| [getName](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getname)() | Returns the display text name, or null. |
| [hashCode](#hashcode)() |  |
| [isDataBuffer](#isdatabuffer)() | Returns a value indicating whether this `BufferView` defines a general purpose data buffer. |
| [isIndexBuffer](#isindexbuffer)() | Returns a value indicating whether this `BufferView` defines a GPU Ready Index Buffer. |
| [isInterleaved](#isinterleaved)(IGenericEnumerable&lt;Accessor&gt;) | Checks if `accessors` use this buffer in interleaved arrangement |
| [isVertexBuffer](#isvertexbuffer)() | Returns a value indicating whether this `BufferView` defines a GPU Ready Vertex Buffer. |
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

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### findAccessors() {#findaccessors}

Finds all the accessors using this BufferView

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Accessor> findAccessors()
```

**Returns:** A collection of accessors

### findImages() {#findimages}

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<ImageGlb> findImages()
```

**Returns:** IGenericEnumerable<[ImageGlb](../../../com.aspose.cad.fileformats.glb/imageglb/)>

### getByteStride() {#getbytestride}

Returns the number of bytes between the beginnings of successive elements, or Zero.

```java
public int getByteStride()
```

**Returns:** the number of bytes between the beginnings of successive elements, or Zero.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getContent() {#getcontent}

Returns the actual bytes defined by this [`BufferView`](../bufferview/)

```java
public com.aspose.ms.System.ArraySegment<Byte> getContent()
```

**Returns:** the actual bytes defined by this [`BufferView`](../bufferview/).

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isDataBuffer() {#isdatabuffer}

Returns a value indicating whether this [`BufferView`](../bufferview/) defines a general purpose data buffer.

```java
public boolean isDataBuffer()
```

**Returns:** a value indicating whether this [`BufferView`](../bufferview/) defines a general purpose data buffer.

### isIndexBuffer() {#isindexbuffer}

Returns a value indicating whether this [`BufferView`](../bufferview/) defines a GPU Ready Index Buffer.

```java
public boolean isIndexBuffer()
```

**Returns:** a value indicating whether this [`BufferView`](../bufferview/) defines a GPU Ready Index Buffer.

### isInterleaved(IGenericEnumerable&lt;Accessor&gt;) {#isinterleaved}

Checks if `accessors` use this buffer in interleaved arrangement

```java
public boolean isInterleaved(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Accessor> accessors)
```

| Parameter | Type | Description |
| --- | --- | --- |
| accessors | IGenericEnumerable<Accessor> | A collection of accessors that use this buffer |

**Returns:** true if the buffer is interleaved

### isVertexBuffer() {#isvertexbuffer}

Returns a value indicating whether this [`BufferView`](../bufferview/) defines a GPU Ready Vertex Buffer.

```java
public boolean isVertexBuffer()
```

**Returns:** a value indicating whether this [`BufferView`](../bufferview/) defines a GPU Ready Vertex Buffer.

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

