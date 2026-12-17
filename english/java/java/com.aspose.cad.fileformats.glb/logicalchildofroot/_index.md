---
title: "LogicalChildOfRoot Class"
linktitle: "LogicalChildOfRoot"
articleTitle: "LogicalChildOfRoot"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.LogicalChildOfRoot class. All gltf elements stored in ModelRoot must inherit from this class."
type: docs
weight: 320
url: "/java/com.aspose.cad.fileformats.glb/logicalchildofroot/"
keywords: "LogicalChildOfRoot, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## LogicalChildOfRoot class

All gltf elements stored in ModelRoot must inherit from this class.

```java
public abstract class LogicalChildOfRoot extends ExtraProperties implements IChildOf<GlbData>
```

## Methods

| Name | Description |
| --- | --- |
| [_SetLogicalParent](#_setlogicalparent)(GlbData, int) |  |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb.collections/ichildof/#_setlogicalparent)(TParent, int) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getLogicalIndex](#getlogicalindex)() | Returns the zero-based index of this object in the Logical resources of [`GlbData`](../glbdata/). |
| [getLogicalParent](#getlogicalparent)() | Returns the [`GlbData`](../glbdata/) instance that owns this object. |
| [getName](#getname)() | Returns the display text name, or null. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| static [renameLogicalElements](#renamelogicalelements)(IGenericEnumerable&lt;T&gt;, String) | Renames all the unnamed and duplicate name items in the collection so all the items have a unique valid name. |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [setName](#setname)(String) | Sets the display text name, or null. |
| [toString](#tostring)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### _SetLogicalParent(GlbData, int) {#_setlogicalparent}

```java
public final void _SetLogicalParent(GlbData parent, int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parent | GlbData |  |
| index | int |  |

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

### getLogicalIndex() {#getlogicalindex}

Returns the zero-based index of this object in the Logical resources of [`GlbData`](../glbdata/).

```java
public final int getLogicalIndex()
```

**Returns:** the zero-based index of this object in the Logical resources of [`GlbData`](../glbdata/).

### getLogicalParent() {#getlogicalparent}

Returns the [`GlbData`](../glbdata/) instance that owns this object.

```java
public final GlbData getLogicalParent()
```

**Returns:** the [`GlbData`](../glbdata/) instance that owns this object.

### getName() {#getname}

Returns the display text name, or null.

`**⚠️ DO NOT USE AS AN OBJECT ID ⚠️**` see remarks.

glTF does not define any rule for object names.`
`
This means that names can be null or non unique.`
`
So don't use `Name`([`LogicalChildOfRoot.getName()`](./getname/)/[`LogicalChildOfRoot.setName(String)`](./setname/)) for anything other than object name display.`
`
If you need to reference objects by some ID, use lookup tables instead.

```java
public final String getName()
```

**Returns:** the display text name, or null. `⚠️ DO NOT USE AS AN OBJECT ID ⚠️ ` see remarks. glTF does not define any rule for object names. This means that names can be null or non unique. So don't use `Name`([`LogicalChildOfRoot.getName()`](./getname/)/[`LogicalChildOfRoot.setName(String)`](./setname/)) for anything other than object name display. If you need to reference objects by some ID, use lookup tables instead.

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

### renameLogicalElements(IGenericEnumerable&lt;T&gt;, String) {#renamelogicalelements}

Renames all the unnamed and duplicate name items in the collection so all the items have a unique valid name.

```java
public static <T extends LogicalChildOfRoot> void renameLogicalElements(com.aspose.ms.System.Collections.Generic.IGenericEnumerable<T> collection, String namePrefix)
```

| Parameter | Type | Description |
| --- | --- | --- |
| collection | IGenericEnumerable<T> | The source collection. |
| namePrefix | String | The name prefix to use. |

**Returns:** <T extends LogicalChildOfRoot> void

### setName(String) {#setname}

Sets the display text name, or null.

`**⚠️ DO NOT USE AS AN OBJECT ID ⚠️**` see remarks.

glTF does not define any rule for object names.`
`
This means that names can be null or non unique.`
`
So don't use `Name`([`LogicalChildOfRoot.getName()`](./getname/)/[`LogicalChildOfRoot.setName(String)`](./setname/)) for anything other than object name display.`
`
If you need to reference objects by some ID, use lookup tables instead.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the display text name, or null. `⚠️ DO NOT USE AS AN OBJECT ID ⚠️ ` see remarks. glTF does not define any rule for object names. This means that names can be null or non unique. So don't use `Name`([`LogicalChildOfRoot.getName()`](./getname/)/[`LogicalChildOfRoot.setName(String)`](./setname/)) for anything other than object name display. If you need to reference objects by some ID, use lookup tables instead. |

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

