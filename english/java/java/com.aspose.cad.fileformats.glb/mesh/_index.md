---
title: "Mesh Class"
linktitle: "Mesh"
articleTitle: "Mesh"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.Mesh class. A set of primitives to be rendered. Its global transform is defined by a node that references it."
type: docs
weight: 350
url: "/java/com.aspose.cad.fileformats.glb/mesh/"
keywords: "Mesh, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Mesh class

A set of primitives to be rendered.
Its global transform is defined by a node that references it.

```java
public final class Mesh extends LogicalChildOfRoot
```

## Constructors

| Name | Description |
| --- | --- |
| [Mesh](#constructor)() | Initializes a new instance of the Mesh class. |

## Methods

| Name | Description |
| --- | --- |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#_setlogicalparent)(GlbData, int) |  |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb.collections/ichildof/#_setlogicalparent)(TParent, int) |  |
| [createPrimitive](#createprimitive)() | Creates a new [`MeshPrimitive`](../meshprimitive/) instance and adds it to the current `Mesh`. |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(Object) |  |
| [getAllPrimitivesHaveJoints](#getallprimitiveshavejoints)() |  |
| [getClass](#getclass)() |  |
| [getClass](#getclass_1)() |  |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtra](#getextra)() | Returns the extra. The extra element may appear any number of times. |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getItems](#getitems)() | Returns the mesh items. |
| [getLogicalIndex](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalindex)() | Returns the zero-based index of this object in the Logical resources of [`GlbData`](../glbdata/). |
| [getLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalparent)() | Returns the [`GlbData`](../glbdata/) instance that owns this object. |
| [getMorphWeights](#getmorphweights)() |  |
| [getMorphWeights_Rename_Namesake](#getmorphweights_rename_namesake)() |  |
| [getName](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getname)() | Returns the display text name, or null. |
| [getPrimitives](#getprimitives)() |  |
| [getSource](#getsource)() | Returns the source. The mesh element must contain one or more source elements. |
| [getVertices](#getvertices)() | Returns the vertices. The mesh element must contain one vertices element. |
| [getVisualParents](#getvisualparents)() |  |
| [hashCode](#hashcode)() |  |
| [hashCode](#hashcode_1)() |  |
| [notify](#notify)() |  |
| [notify](#notify_1)() |  |
| [notifyAll](#notifyall)() |  |
| [notifyAll](#notifyall_1)() |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| static [renameLogicalElements](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#renamelogicalelements)(IGenericEnumerable&lt;T&gt;, String) | Renames all the unnamed and duplicate name items in the collection so all the items have a unique valid name. |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtra](#setextra)(Extra[]) | Sets the extra. The extra element may appear any number of times. |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [setItems](#setitems)(Object[]) | Sets the mesh items. |
| [setMorphWeights](#setmorphweights)(IGenericList&lt;Float&gt;) |  |
| [setMorphWeights](#setmorphweights_1)(SparseWeight8) |  |
| [setName](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#setname)(String) | Sets the display text name, or null. |
| [setSource](#setsource)(Source[]) | Sets the source. The mesh element must contain one or more source elements. |
| [setVertices](#setvertices)(Vertices) | Sets the vertices. The mesh element must contain one vertices element. |
| [toString](#tostring)() |  |
| [toString](#tostring_1)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [wait](#wait_3)() |  |
| [wait](#wait_4)(long) |  |
| [wait](#wait_5)(long, int) |  |

### Mesh() {#constructor}

Initializes a new instance of the Mesh class.

### createPrimitive() {#createprimitive}

Creates a new [`MeshPrimitive`](../meshprimitive/) instance
and adds it to the current [`Mesh`](../mesh/).

```java
public MeshPrimitive createPrimitive()
```

**Returns:** A [`MeshPrimitive`](../meshprimitive/) instance.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### equals(Object) {#equals_1}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAllPrimitivesHaveJoints() {#getallprimitiveshavejoints}

```java
public boolean getAllPrimitivesHaveJoints()
```

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getClass() {#getclass_1}

```java
public final Class getClass()
```

**Returns:** Class

### getExtra() {#getextra}

Returns the extra. The extra element may appear any number of times.

```java
public final Extra[] getExtra()
```

**Returns:** the extra. The extra element may appear any number of times.

### getItems() {#getitems}

Returns the mesh items.

```java
public final Object[] getItems()
```

**Returns:** the mesh items.

### getMorphWeights() {#getmorphweights}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Float> getMorphWeights()
```

**Returns:** IGenericList<Float>

### getMorphWeights_Rename_Namesake() {#getmorphweights_rename_namesake}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Float> getMorphWeights_Rename_Namesake()
```

**Returns:** IGenericList<Float>

### getPrimitives() {#getprimitives}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<MeshPrimitive> getPrimitives()
```

**Returns:** IGenericList<[MeshPrimitive](../../../com.aspose.cad.fileformats.glb/meshprimitive/)>

### getSource() {#getsource}

Returns the source. The mesh element must contain one or more source elements.

```java
public final Source[] getSource()
```

**Returns:** the source. The mesh element must contain one or more source elements.

### getVertices() {#getvertices}

Returns the vertices. The mesh element must contain one vertices element.

```java
public final Vertices getVertices()
```

**Returns:** the vertices. The mesh element must contain one vertices element.

### getVisualParents() {#getvisualparents}

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Node> getVisualParents()
```

**Returns:** IGenericEnumerable<[Node](../../../com.aspose.cad.fileformats.glb/node/)>

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### hashCode() {#hashcode_1}

```java
public int hashCode()
```

**Returns:** int

### notify() {#notify}

```java
public final void notify()
```

### notify() {#notify_1}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### notifyAll() {#notifyall_1}

```java
public final void notifyAll()
```

### setExtra(Extra[]) {#setextra}

Sets the extra. The extra element may appear any number of times.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | The value to set. |

### setItems(Object[]) {#setitems}

Sets the mesh items.

```java
public final void setItems(Object[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object[] | The value to set. |

### setMorphWeights(IGenericList&lt;Float&gt;) {#setmorphweights}

```java
public void setMorphWeights(com.aspose.ms.System.Collections.Generic.IGenericList<Float> weights)
```

| Parameter | Type | Description |
| --- | --- | --- |
| weights | IGenericList<Float> |  |

### setMorphWeights(SparseWeight8) {#setmorphweights_1}

```java
public void setMorphWeights(SparseWeight8 weights)
```

| Parameter | Type | Description |
| --- | --- | --- |
| weights | SparseWeight8 |  |

### setSource(Source[]) {#setsource}

Sets the source. The mesh element must contain one or more source elements.

```java
public final void setSource(Source[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Source[] | The value to set. |

### setVertices(Vertices) {#setvertices}

Sets the vertices. The mesh element must contain one vertices element.

```java
public final void setVertices(Vertices value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vertices | The value to set. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toString() {#tostring_1}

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

### wait() {#wait_3}

```java
public final void wait()
```

### wait(long) {#wait_4}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_5}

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

