---
title: "AnimationChannel Class"
linktitle: "AnimationChannel"
articleTitle: "AnimationChannel"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.AnimationChannel class."
type: docs
weight: 60
url: "/java/com.aspose.cad.fileformats.glb/animationchannel/"
keywords: "AnimationChannel, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## AnimationChannel class



```java
public final class AnimationChannel extends ExtraProperties implements IChildOf<Animation>
```

## Methods

| Name | Description |
| --- | --- |
| [_SetLogicalParent](#_setlogicalparent)(Animation, int) |  |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb.collections/ichildof/#_setlogicalparent)(TParent, int) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#getextras)() | Returns the extras content of this instance. |
| [getLogicalIndex](#getlogicalindex)() | Returns the zero-based index of this [`Animation`](../animation/) at `GlbData.LogicalAnimations`([`GlbData.getLogicalAnimations()`](../glbdata/getlogicalanimations/)) |
| [getLogicalParent](#getlogicalparent)() | Returns the [`Animation`](../animation/) instance that owns this object. |
| [getTargetNode](#gettargetnode)() | Returns the [`Node`](../node/) which property is to be bound with this animation. |
| [getTargetNodePath](#gettargetnodepath)() | Returns which property of the [`Node`](../node/) pointed by `TargetNode`([`AnimationChannel.getTargetNode()`](./gettargetnode/)) is to be bound with this animation. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [toString](#tostring)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### _SetLogicalParent(Animation, int) {#_setlogicalparent}

```java
public void _SetLogicalParent(Animation parent, int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| parent | Animation |  |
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

Returns the zero-based index of this [`Animation`](../animation/) at `GlbData.LogicalAnimations`([`GlbData.getLogicalAnimations()`](../glbdata/getlogicalanimations/))

```java
public int getLogicalIndex()
```

**Returns:** the zero-based index of this [`Animation`](../animation/) at `GlbData.LogicalAnimations`([`GlbData.getLogicalAnimations()`](../glbdata/getlogicalanimations/)).

### getLogicalParent() {#getlogicalparent}

Returns the [`Animation`](../animation/) instance that owns this object.

```java
public Animation getLogicalParent()
```

**Returns:** the [`Animation`](../animation/) instance that owns this object.

### getTargetNode() {#gettargetnode}

Returns the [`Node`](../node/) which property is to be bound with this animation.

```java
public Node getTargetNode()
```

**Returns:** the [`Node`](../node/) which property is to be bound with this animation.

### getTargetNodePath() {#gettargetnodepath}

Returns which property of the [`Node`](../node/) pointed by `TargetNode`([`AnimationChannel.getTargetNode()`](./gettargetnode/)) is to be bound with this animation.

```java
public PropertyPath getTargetNodePath()
```

**Returns:** which property of the [`Node`](../node/) pointed by `TargetNode`([`AnimationChannel.getTargetNode()`](./gettargetnode/)) is to be bound with this animation.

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

* class [ExtraProperties](../extraproperties/)
* interface [IChildOf](../../com.aspose.cad.fileformats.glb.collections/ichildof/)
* namespace [com.aspose.cad.fileformats.glb](../../com.aspose.cad.fileformats.glb/)
* assembly [Aspose.CAD](../../)

