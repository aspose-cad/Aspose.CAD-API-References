---
title: "Skin Class"
linktitle: "Skin"
articleTitle: "Skin"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.Skin class. Joints and matrices defining a skin."
type: docs
weight: 480
url: "/java/com.aspose.cad.fileformats.glb/skin/"
keywords: "Skin, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Skin class

Joints and matrices defining a skin.

```java
public final class Skin extends LogicalChildOfRoot
```

## Methods

| Name | Description |
| --- | --- |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#_setlogicalparent)(GlbData, int) |  |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb.collections/ichildof/)(TParent, int) |  |
| [bindJoints](#bindjoints)(Node...) |  |
| [bindJoints](#bindjoints_1)(Matrix4x4, Node...) | Binds a bone armature of [`Node`](../node/) to the associated skinned mesh. |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getInverseBindMatricesAccessor](#getinversebindmatricesaccessor)() |  |
| [getJointsCount](#getjointscount)() | Returns the number of joints |
| [getLogicalIndex](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalindex)() | Returns the zero-based index of this object in the Logical resources of [`GlbData`](../glbdata/). |
| [getLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getlogicalparent)() | Returns the [`GlbData`](../glbdata/) instance that owns this object. |
| [getName](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#getname)() | Returns the display text name, or null. |
| [getSkeleton](#getskeleton)() | Returns the Skeleton [`Node`](../node/), which represents the root of a joints hierarchy. |
| [getVisualParents](#getvisualparents)() | Returns a collection of [`Node`](../node/) instances using this `Skin`. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| static [renameLogicalElements](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#renamelogicalelements)(IGenericEnumerable&lt;T&gt;, String) | Renames all the unnamed and duplicate name items in the collection so all the items have a unique valid name. |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [setName](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#setname)(String) | Sets the display text name, or null. |
| [setSkeleton](#setskeleton)(Node) | Sets the Skeleton [`Node`](../node/), which represents the root of a joints hierarchy. |
| [toString](#tostring)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### bindJoints(Node...) {#bindjoints}

```java
public void bindJoints(Node... joints)
```

| Parameter | Type | Description |
| --- | --- | --- |
| joints | Node... |  |

### bindJoints(Matrix4x4, Node...) {#bindjoints_1}

Binds a bone armature of [`Node`](../node/) to the associated skinned mesh.

```java
public void bindJoints(Matrix4x4 meshBindTransform, Node... joints)
```

| Parameter | Type | Description |
| --- | --- | --- |
| meshBindTransform | Matrix4x4 | The world transform matrix of the mesh at the time of binding. |
| joints | Node... | A collection of [`Node`](../node/) joints. |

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

### getInverseBindMatricesAccessor() {#getinversebindmatricesaccessor}

```java
public Accessor getInverseBindMatricesAccessor()
```

**Returns:** [Accessor](../../com.aspose.cad.fileformats.glb/accessor/)

### getJointsCount() {#getjointscount}

Returns the number of joints

```java
public int getJointsCount()
```

**Returns:** the number of joints.

### getSkeleton() {#getskeleton}

Returns the Skeleton [`Node`](../node/), which represents the root of a joints hierarchy.

```java
public Node getSkeleton()
```

**Returns:** the Skeleton [`Node`](../node/), which represents the root of a joints hierarchy.

### getVisualParents() {#getvisualparents}

Returns a collection of [`Node`](../node/) instances using this [`Skin`](../skin/).

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Node> getVisualParents()
```

**Returns:** a collection of [`Node`](../node/) instances using this [`Skin`](../skin/).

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

### setSkeleton(Node) {#setskeleton}

Sets the Skeleton [`Node`](../node/), which represents the root of a joints hierarchy.

```java
public void setSkeleton(Node value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Node | the Skeleton [`Node`](../node/), which represents the root of a joints hierarchy. |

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

