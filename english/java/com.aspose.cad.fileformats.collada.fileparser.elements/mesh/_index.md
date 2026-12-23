---
title: "Mesh Class"
linktitle: "Mesh"
articleTitle: "Mesh"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Mesh class. The mesh. The mesh element contains vertex and primitive information sufficient to describ..."
type: docs
weight: 820
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/mesh/"
keywords: "Mesh, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Mesh class

The mesh.
The mesh element contains vertex and primitive information sufficient to describe basic geometric meshes.

```java
public class Mesh extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Mesh](#constructor)() | Initializes a new instance of the Mesh class. |

## Methods

| Name | Description |
| --- | --- |
| [createPrimitive](#createprimitive)() | Creates a new [`MeshPrimitive`](../../com.aspose.cad.fileformats.glb/meshprimitive/) instance and adds it to the current `Mesh`. |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(Object) |  |
| [getAllPrimitivesHaveJoints](#getallprimitiveshavejoints)() |  |
| [getClass](#getclass)() |  |
| [getClass](#getclass_1)() |  |
| [getExtra](#getextra)() | Returns the extra. The extra element may appear any number of times. |
| [getItems](#getitems)() | Returns the mesh items. |
| [getMorphWeights](#getmorphweights)() |  |
| [getMorphWeights_Rename_Namesake](#getmorphweights_rename_namesake)() |  |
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
| [setExtra](#setextra)(Extra[]) | Sets the extra. The extra element may appear any number of times. |
| [setItems](#setitems)(Object[]) | Sets the mesh items. |
| [setMorphWeights](#setmorphweights)(IGenericList&lt;Float&gt;) |  |
| [setMorphWeights](#setmorphweights_1)(SparseWeight8) |  |
| [setSource](#setsource)(Source[]) | Sets the source. The mesh element must contain one or more source elements. |
| [setVertices](#setvertices)(Vertices) | Sets the vertices. The mesh element must contain one vertices element. |
| [toString](#tostring)() |  |
| [toString](#tostring_1)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [wait](#wait_3)() |  |
| [wait](#wait_4)(long) |  |
| [wait](#wait_5)(long, int) |  |

### Mesh() {#constructor}

Initializes a new instance of the Mesh class.

### createPrimitive() {#createprimitive}

Creates a new [`MeshPrimitive`](../../com.aspose.cad.fileformats.glb/meshprimitive/) instance
and adds it to the current [`Mesh`](../../com.aspose.cad.fileformats.glb/mesh/).

```java
public MeshPrimitive createPrimitive()
```

**Returns:** A [`MeshPrimitive`](../../com.aspose.cad.fileformats.glb/meshprimitive/) instance.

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

**Returns:** IGenericList<[MeshPrimitive](../../com.aspose.cad.fileformats.glb/meshprimitive/)>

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

**Returns:** IGenericEnumerable<[Node](../../com.aspose.cad.fileformats.glb/node/)>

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

* class [ColladaElement](../colladaelement/)
* namespace [com.aspose.cad.fileformats.collada.fileparser.elements](../../com.aspose.cad.fileformats.collada.fileparser.elements/)
* assembly [Aspose.CAD](../../)

