---
title: "MeshPrimitiveDracoMesh Class"
linktitle: "MeshPrimitiveDracoMesh"
articleTitle: "MeshPrimitiveDracoMesh"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.MeshPrimitiveDracoMesh class. Geometry to be rendered with the given material."
type: docs
weight: 380
url: "/java/com.aspose.cad.fileformats.glb/meshprimitivedracomesh/"
keywords: "MeshPrimitiveDracoMesh, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## MeshPrimitiveDracoMesh class

Geometry to be rendered with the given material.

```java
public final class MeshPrimitiveDracoMesh extends ExtraProperties implements IChildOf<Mesh>
```

## Methods

| Name | Description |
| --- | --- |
| [_SetLogicalParent](#_setlogicalparent)(Mesh, int) |  |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb.collections/ichildof/#_setlogicalparent)(TParent, int) |  |
| [equals](#equals)(Object) |  |
| [getBufferViews](#getbufferviews)(boolean, boolean, boolean) |  |
| [getClass](#getclass)() |  |
| [getDrawPrimitiveType](#getdrawprimitivetype)() |  |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getIndexAccessor](#getindexaccessor)() |  |
| [getIndexAccessor_Rename_Namesake](#getindexaccessor_rename_namesake)() |  |
| [getIndices](#getindices)() | Returns the raw list of indices of this primitive. |
| [getLogicalIndex](#getlogicalindex)() | Returns the zero-based index of this `MeshPrimitiveDracoMesh` at `Mesh.Primitives`([`Mesh.getPrimitives()`](../mesh/getprimitives/)). |
| [getLogicalParent](#getlogicalparent)() | Returns the [`Mesh`](../mesh/) instance that owns this `MeshPrimitiveDracoMesh` instance. |
| [getMaterial](#getmaterial)() | Returns the `Material`([`MeshPrimitiveDracoMesh.getMaterial()`](./getmaterial/)/[`MeshPrimitiveDracoMesh.setMaterial(Material)`](./setmaterial/)) instance, or null. |
| [getMorphTargetAccessors](#getmorphtargetaccessors)(int) |  |
| [getMorphTargetsCount](#getmorphtargetscount)() |  |
| [getPointIndices](#getpointindices)() | Decodes the raw indices and returns a list of indexed points. |
| [getVertexAccessor](#getvertexaccessor)(String) |  |
| [getVertexAccessors](#getvertexaccessors)() |  |
| [getVertexAccessorsByBuffer](#getvertexaccessorsbybuffer)(BufferView) |  |
| [getVertices](#getvertices)(String) |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| [setDrawPrimitiveType](#setdrawprimitivetype)(PrimitiveType) |  |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [setIndexAccessor](#setindexaccessor)(Accessor) |  |
| [setIndexAccessor_Rename_Namesake](#setindexaccessor_rename_namesake)(Accessor) |  |
| [setMaterial](#setmaterial)(Material) | Sets the `Material`([`MeshPrimitiveDracoMesh.getMaterial()`](./getmaterial/)/[`MeshPrimitiveDracoMesh.setMaterial(Material)`](./setmaterial/)) instance, or null. |
| [setMorphTargetAccessors](#setmorphtargetaccessors)(int, IGenericDictionary&lt;String,Accessor&gt;) |  |
| [setVertexAccessor](#setvertexaccessor)(String, Accessor) |  |
| [toString](#tostring)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### _SetLogicalParent(Mesh, int) {#_setlogicalparent}

```java
public void _SetLogicalParent(Mesh parent, int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parent | Mesh |  |
| index | int |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBufferViews(boolean, boolean, boolean) {#getbufferviews}

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<BufferView> getBufferViews(boolean includeIndices, boolean includeVertices, boolean includeMorphs)
```

| Parameter | Type | Description |
| --- | --- | --- |
| includeIndices | boolean |  |
| includeVertices | boolean |  |
| includeMorphs | boolean |  |

**Returns:** IGenericEnumerable<[BufferView](../../../com.aspose.cad.fileformats.glb/bufferview/)>

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDrawPrimitiveType() {#getdrawprimitivetype}

```java
public PrimitiveType getDrawPrimitiveType()
```

**Returns:** [PrimitiveType](../../../com.aspose.cad.fileformats.glb/primitivetype/)

### getIndexAccessor() {#getindexaccessor}

```java
public Accessor getIndexAccessor()
```

**Returns:** [Accessor](../../../com.aspose.cad.fileformats.glb/accessor/)

### getIndexAccessor_Rename_Namesake() {#getindexaccessor_rename_namesake}

```java
public Accessor getIndexAccessor_Rename_Namesake()
```

**Returns:** [Accessor](../../../com.aspose.cad.fileformats.glb/accessor/)

### getIndices() {#getindices}

Returns the raw list of indices of this primitive.

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Long> getIndices()
```

**Returns:** A list of indices, or null.

### getLogicalIndex() {#getlogicalindex}

Returns the zero-based index of this [`MeshPrimitiveDracoMesh`](../meshprimitivedracomesh/) at `Mesh.Primitives`([`Mesh.getPrimitives()`](../mesh/getprimitives/)).

```java
public int getLogicalIndex()
```

**Returns:** the zero-based index of this [`MeshPrimitiveDracoMesh`](../meshprimitivedracomesh/) at `Mesh.Primitives`([`Mesh.getPrimitives()`](../mesh/getprimitives/)).

### getLogicalParent() {#getlogicalparent}

Returns the [`Mesh`](../mesh/) instance that owns this [`MeshPrimitiveDracoMesh`](../meshprimitivedracomesh/) instance.

```java
public Mesh getLogicalParent()
```

**Returns:** the [`Mesh`](../mesh/) instance that owns this [`MeshPrimitiveDracoMesh`](../meshprimitivedracomesh/) instance.

### getMaterial() {#getmaterial}

Returns the `Material`([`MeshPrimitiveDracoMesh.getMaterial()`](./getmaterial/)/[`MeshPrimitiveDracoMesh.setMaterial(Material)`](./setmaterial/)) instance, or null.

```java
public Material getMaterial()
```

**Returns:** the `Material`([`MeshPrimitiveDracoMesh.getMaterial()`](./getmaterial/)/[`MeshPrimitiveDracoMesh.setMaterial(Material)`](./setmaterial/)) instance, or null.

### getMorphTargetAccessors(int) {#getmorphtargetaccessors}

```java
public com.aspose.ms.System.Collections.Generic.IGenericDictionary<String,Accessor> getMorphTargetAccessors(int targetIdx)
```

| Parameter | Type | Description |
| --- | --- | --- |
| targetIdx | int |  |

**Returns:** IGenericDictionary<[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [Accessor](../../../com.aspose.cad.fileformats.glb/accessor/)>

### getMorphTargetsCount() {#getmorphtargetscount}

```java
public int getMorphTargetsCount()
```

**Returns:** int

### getPointIndices() {#getpointindices}

Decodes the raw indices and returns a list of indexed points.

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Integer> getPointIndices()
```

**Returns:** A sequence of indexed points.

### getVertexAccessor(String) {#getvertexaccessor}

```java
public Accessor getVertexAccessor(String attributeKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| attributeKey | String |  |

**Returns:** [Accessor](../../../com.aspose.cad.fileformats.glb/accessor/)

### getVertexAccessors() {#getvertexaccessors}

```java
public com.aspose.ms.System.Collections.Generic.IGenericDictionary<String,Accessor> getVertexAccessors()
```

**Returns:** IGenericDictionary<[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [Accessor](../../../com.aspose.cad.fileformats.glb/accessor/)>

### getVertexAccessorsByBuffer(BufferView) {#getvertexaccessorsbybuffer}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<com.aspose.ms.System.Collections.Generic.KeyValuePair<String,Accessor>> getVertexAccessorsByBuffer(BufferView vb)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vb | BufferView |  |

**Returns:** IGenericList<KeyValuePair<[String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html), [Accessor](../../../com.aspose.cad.fileformats.glb/accessor/)>>

### getVertices(String) {#getvertices}

```java
public MemoryAccessor getVertices(String attributeKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| attributeKey | String |  |

**Returns:** [MemoryAccessor](../../../com.aspose.cad.fileformats.glb.memory/memoryaccessor/)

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

### setDrawPrimitiveType(PrimitiveType) {#setdrawprimitivetype}

```java
public void setDrawPrimitiveType(PrimitiveType value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | PrimitiveType |  |

### setIndexAccessor(Accessor) {#setindexaccessor}

```java
public void setIndexAccessor(Accessor accessor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| accessor | Accessor |  |

### setIndexAccessor_Rename_Namesake(Accessor) {#setindexaccessor_rename_namesake}

```java
public void setIndexAccessor_Rename_Namesake(Accessor value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Accessor |  |

### setMaterial(Material) {#setmaterial}

Sets the `Material`([`MeshPrimitiveDracoMesh.getMaterial()`](./getmaterial/)/[`MeshPrimitiveDracoMesh.setMaterial(Material)`](./setmaterial/)) instance, or null.

```java
public void setMaterial(Material value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Material | the `Material`([`MeshPrimitiveDracoMesh.getMaterial()`](./getmaterial/)/[`MeshPrimitiveDracoMesh.setMaterial(Material)`](./setmaterial/)) instance, or null. |

### setMorphTargetAccessors(int, IGenericDictionary&lt;String,Accessor&gt;) {#setmorphtargetaccessors}

```java
public void setMorphTargetAccessors(int targetIdx, com.aspose.ms.System.Collections.Generic.IGenericDictionary<String,Accessor> accessors)
```

| Parameter | Type | Description |
| --- | --- | --- |
| targetIdx | int |  |
| accessors | IGenericDictionary<String,Accessor> |  |

### setVertexAccessor(String, Accessor) {#setvertexaccessor}

```java
public void setVertexAccessor(String attributeKey, Accessor accessor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| attributeKey | String |  |
| accessor | Accessor |  |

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

* class [ExtraProperties](../extraproperties/)
* interface [IChildOf](../../com.aspose.cad.fileformats.glb.collections/ichildof/)
* namespace [com.aspose.cad.fileformats.glb](../../com.aspose.cad.fileformats.glb/)
* assembly [Aspose.CAD](../../)

