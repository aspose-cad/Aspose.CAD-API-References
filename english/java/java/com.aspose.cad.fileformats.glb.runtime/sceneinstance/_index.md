---
title: "SceneInstance Class"
linktitle: "SceneInstance"
articleTitle: "SceneInstance"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.runtime.SceneInstance class. Represents a specific and independent state of a `SceneTemplate`."
type: docs
weight: 90
url: "/java/com.aspose.cad.fileformats.glb.runtime/sceneinstance/"
keywords: "SceneInstance, com.aspose.cad.fileformats.glb.runtime, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## SceneInstance class

Represents a specific and independent state of a `SceneTemplate`.

```java
public final class SceneInstance implements com.aspose.ms.System.Collections.Generic.IGenericList<DrawableInstance>
```

## Methods

| Name | Description |
| --- | --- |
| [addItem](#additem)(DrawableInstance) |  |
| [clear](#clear)() |  |
| [containsItem](#containsitem)(DrawableInstance) |  |
| [copyToTArray](#copytotarray)(DrawableInstance[], int) |  |
| [equals](#equals)(Object) |  |
| [getArmature](#getarmature)() |  |
| [getClass](#getclass)() |  |
| [getDrawableInstance](#getdrawableinstance)(int) | Returns a [`DrawableInstance`](../drawableinstance/) object, where: - Name is the name of this drawable instance. Originally, it was the name of [`Node`](../../com.aspose.cad.fileformats.glb/node/). - MeshIndex is the logical Index of a [`Mesh`](../../com.aspose.cad.fileformats.glb/mesh/) in `GlbData.LogicalMeshes`([`GlbData.getLogicalMeshes()`](../../com.aspose.cad.fileformats.glb/glbdata/getlogicalmeshes/)). - Transform is an `IGeometryTransform` that can be used to transform the [`Mesh`](../../com.aspose.cad.fileformats.glb/mesh/) into world space. |
| [getDrawableInstances](#getdrawableinstances)() | Deprecated. |
| [getDrawableInstancesCount](#getdrawableinstancescount)() | Deprecated. Use .Count |
| [get_Item](#get_item)(int) | `` |
| [hashCode](#hashcode)() |  |
| [indexOfItem](#indexofitem)(DrawableInstance) |  |
| [insertItem](#insertitem)(int, DrawableInstance) |  |
| [isReadOnly](#isreadonly)() |  |
| [iterator](#iterator)() |  |
| [iterator_Rename_Namesake](#iterator_rename_namesake)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeAt](#removeat)(int) |  |
| [removeItem](#removeitem)(DrawableInstance) |  |
| [set_Item](#set_item)(int, DrawableInstance) |  |
| [size](#size)() | `` |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### addItem(DrawableInstance) {#additem}

```java
public void addItem(DrawableInstance item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | DrawableInstance |  |

### clear() {#clear}

```java
public void clear()
```

### containsItem(DrawableInstance) {#containsitem}

```java
public boolean containsItem(DrawableInstance item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | DrawableInstance |  |

**Returns:** boolean

### copyToTArray(DrawableInstance[], int) {#copytotarray}

```java
public void copyToTArray(DrawableInstance[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | DrawableInstance[] |  |
| arrayIndex | int |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getArmature() {#getarmature}

```java
public ArmatureInstance getArmature()
```

**Returns:** [ArmatureInstance](../../../com.aspose.cad.fileformats.glb.runtime/armatureinstance/)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDrawableInstance(int) {#getdrawableinstance}

Returns a [`DrawableInstance`](../drawableinstance/) object, where:
- Name is the name of this drawable instance. Originally, it was the name of [`Node`](../../com.aspose.cad.fileformats.glb/node/).
- MeshIndex is the logical Index of a [`Mesh`](../../com.aspose.cad.fileformats.glb/mesh/) in `GlbData.LogicalMeshes`([`GlbData.getLogicalMeshes()`](../../com.aspose.cad.fileformats.glb/glbdata/getlogicalmeshes/)).
- Transform is an `IGeometryTransform` that can be used to transform the [`Mesh`](../../com.aspose.cad.fileformats.glb/mesh/) into world space.

```java
public DrawableInstance getDrawableInstance(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The index of the drawable reference, from 0 to `DrawableInstancesCount`([`SceneInstance.getDrawableInstancesCount()`](./getdrawableinstancescount/)) |

**Returns:** [`DrawableInstance`](../drawableinstance/) object.

### getDrawableInstances() {#getdrawableinstances}

Deprecated.

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<DrawableInstance> getDrawableInstances()
```

**Returns:** IGenericEnumerable<[DrawableInstance](../../../com.aspose.cad.fileformats.glb.runtime/drawableinstance/)>

### getDrawableInstancesCount() {#getdrawableinstancescount}

Deprecated. Use .Count

```java
public int getDrawableInstancesCount()
```

**Returns:** the value returned by this method.

### get_Item(int) {#get_item}

``

```java
public DrawableInstance get_Item(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

**Returns:** .

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### indexOfItem(DrawableInstance) {#indexofitem}

```java
public int indexOfItem(DrawableInstance item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | DrawableInstance |  |

**Returns:** int

### insertItem(int, DrawableInstance) {#insertitem}

```java
public void insertItem(int index, DrawableInstance item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| item | DrawableInstance |  |

### isReadOnly() {#isreadonly}

```java
public boolean isReadOnly()
```

**Returns:** boolean

### iterator() {#iterator}

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerator<DrawableInstance> iterator()
```

**Returns:** IGenericEnumerator<[DrawableInstance](../../../com.aspose.cad.fileformats.glb.runtime/drawableinstance/)>

### iterator_Rename_Namesake() {#iterator_rename_namesake}

```java
public com.aspose.ms.System.Collections.IEnumerator iterator_Rename_Namesake()
```

**Returns:** IEnumerator

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### removeAt(int) {#removeat}

```java
public void removeAt(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

### removeItem(DrawableInstance) {#removeitem}

```java
public boolean removeItem(DrawableInstance item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | DrawableInstance |  |

**Returns:** boolean

### set_Item(int, DrawableInstance) {#set_item}

```java
public void set_Item(int index, DrawableInstance value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| value | DrawableInstance |  |

### size() {#size}

``

```java
public int size()
```

**Returns:** int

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

* namespace [com.aspose.cad.fileformats.glb.runtime](../../com.aspose.cad.fileformats.glb.runtime/)
* assembly [Aspose.CAD](../../)

