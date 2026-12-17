---
title: "Animation Class"
linktitle: "Animation"
articleTitle: "Animation"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.Animation class. A keyframe animation."
type: docs
weight: 50
url: "/java/com.aspose.cad.fileformats.glb/animation/"
keywords: "Animation, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Animation class

A keyframe animation.

```java
public final class Animation extends LogicalChildOfRoot
```

## Methods

| Name | Description |
| --- | --- |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#_setlogicalparent)(GlbData, int) |  |
| [_SetLogicalParent](../../com.aspose.cad.fileformats.glb.collections/ichildof/#_setlogicalparent)(TParent, int) |  |
| [createMorphChannel](#createmorphchannel)(Node, IGenericDictionary&lt;Float,SparseWeight8&gt;, int) |  |
| [createMorphChannel](#createmorphchannel_1)(Node, IGenericDictionary&lt;Float,SparseWeight8&gt;, int, boolean) |  |
| [createMorphChannel_Rename_Namesake](#createmorphchannel_rename_namesake)(Node, IGenericDictionary&lt;Float,TWeights&gt;, int) |  |
| [createMorphChannel_Rename_Namesake](#createmorphchannel_rename_namesake_1)(Node, IGenericDictionary&lt;Float,TWeights&gt;, int, boolean) |  |
| [createRotationChannel](#createrotationchannel)(Node, IGenericDictionary&lt;Float,Quaternion&gt;) |  |
| [createRotationChannel](#createrotationchannel_1)(Node, IGenericDictionary&lt;Float,Quaternion&gt;, boolean) |  |
| [createScaleChannel](#createscalechannel)(Node, IGenericDictionary&lt;Float,Vector3&gt;) |  |
| [createScaleChannel](#createscalechannel_1)(Node, IGenericDictionary&lt;Float,Vector3&gt;, boolean) |  |
| [createTranslationChannel](#createtranslationchannel)(Node, IGenericDictionary&lt;Float,Vector3&gt;) |  |
| [createTranslationChannel](#createtranslationchannel_1)(Node, IGenericDictionary&lt;Float,Vector3&gt;, boolean) |  |
| [equals](#equals)(Object) |  |
| [findChannels](#findchannels)(Node) |  |
| [findMorphChannel](#findmorphchannel)(Node) |  |
| [findRotationChannel](#findrotationchannel)(Node) |  |
| [findScaleChannel](#findscalechannel)(Node) |  |
| [findTranslationChannel](#findtranslationchannel)(Node) |  |
| [getChannels](#getchannels)() |  |
| [getClass](#getclass)() |  |
| [getDuration](#getduration)() |  |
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
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [setName](../../com.aspose.cad.fileformats.glb/logicalchildofroot/#setname)(String) | Sets the display text name, or null. |
| [toString](#tostring)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### createMorphChannel(Node, IGenericDictionary&lt;Float,SparseWeight8&gt;, int) {#createmorphchannel}

```java
public void createMorphChannel(Node node, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,SparseWeight8> keyframes, int morphCount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| keyframes | IGenericDictionary<Float,SparseWeight8> |  |
| morphCount | int |  |

### createMorphChannel(Node, IGenericDictionary&lt;Float,SparseWeight8&gt;, int, boolean) {#createmorphchannel_1}

```java
public void createMorphChannel(Node node, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,SparseWeight8> keyframes, int morphCount, boolean linear)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| keyframes | IGenericDictionary<Float,SparseWeight8> |  |
| morphCount | int |  |
| linear | boolean |  |

### createMorphChannel_Rename_Namesake(Node, IGenericDictionary&lt;Float,TWeights&gt;, int) {#createmorphchannel_rename_namesake}

```java
public <TWeights extends com.aspose.ms.System.Collections.Generic.IGenericList<Float>> void createMorphChannel_Rename_Namesake(Node node, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,TWeights> keyframes, int morphCount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| keyframes | IGenericDictionary<Float,TWeights> |  |
| morphCount | int |  |

**Returns:** IGenericList<Float>> void

### createMorphChannel_Rename_Namesake(Node, IGenericDictionary&lt;Float,TWeights&gt;, int, boolean) {#createmorphchannel_rename_namesake_1}

```java
public <TWeights extends com.aspose.ms.System.Collections.Generic.IGenericList<Float>> void createMorphChannel_Rename_Namesake(Node node, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,TWeights> keyframes, int morphCount, boolean linear)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| keyframes | IGenericDictionary<Float,TWeights> |  |
| morphCount | int |  |
| linear | boolean |  |

**Returns:** IGenericList<Float>> void

### createRotationChannel(Node, IGenericDictionary&lt;Float,Quaternion&gt;) {#createrotationchannel}

```java
public void createRotationChannel(Node node, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,Quaternion> keyframes)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| keyframes | IGenericDictionary<Float,Quaternion> |  |

### createRotationChannel(Node, IGenericDictionary&lt;Float,Quaternion&gt;, boolean) {#createrotationchannel_1}

```java
public void createRotationChannel(Node node, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,Quaternion> keyframes, boolean linear)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| keyframes | IGenericDictionary<Float,Quaternion> |  |
| linear | boolean |  |

### createScaleChannel(Node, IGenericDictionary&lt;Float,Vector3&gt;) {#createscalechannel}

```java
public void createScaleChannel(Node node, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,Vector3> keyframes)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| keyframes | IGenericDictionary<Float,Vector3> |  |

### createScaleChannel(Node, IGenericDictionary&lt;Float,Vector3&gt;, boolean) {#createscalechannel_1}

```java
public void createScaleChannel(Node node, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,Vector3> keyframes, boolean linear)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| keyframes | IGenericDictionary<Float,Vector3> |  |
| linear | boolean |  |

### createTranslationChannel(Node, IGenericDictionary&lt;Float,Vector3&gt;) {#createtranslationchannel}

```java
public void createTranslationChannel(Node node, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,Vector3> keyframes)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| keyframes | IGenericDictionary<Float,Vector3> |  |

### createTranslationChannel(Node, IGenericDictionary&lt;Float,Vector3&gt;, boolean) {#createtranslationchannel_1}

```java
public void createTranslationChannel(Node node, com.aspose.ms.System.Collections.Generic.IGenericDictionary<Float,Vector3> keyframes, boolean linear)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |
| keyframes | IGenericDictionary<Float,Vector3> |  |
| linear | boolean |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### findChannels(Node) {#findchannels}

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<AnimationChannel> findChannels(Node node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |

**Returns:** IGenericEnumerable<[AnimationChannel](../../../com.aspose.cad.fileformats.glb/animationchannel/)>

### findMorphChannel(Node) {#findmorphchannel}

```java
public AnimationChannel findMorphChannel(Node node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |

**Returns:** [AnimationChannel](../../../com.aspose.cad.fileformats.glb/animationchannel/)

### findRotationChannel(Node) {#findrotationchannel}

```java
public AnimationChannel findRotationChannel(Node node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |

**Returns:** [AnimationChannel](../../../com.aspose.cad.fileformats.glb/animationchannel/)

### findScaleChannel(Node) {#findscalechannel}

```java
public AnimationChannel findScaleChannel(Node node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |

**Returns:** [AnimationChannel](../../../com.aspose.cad.fileformats.glb/animationchannel/)

### findTranslationChannel(Node) {#findtranslationchannel}

```java
public AnimationChannel findTranslationChannel(Node node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node |  |

**Returns:** [AnimationChannel](../../../com.aspose.cad.fileformats.glb/animationchannel/)

### getChannels() {#getchannels}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<AnimationChannel> getChannels()
```

**Returns:** IGenericList<[AnimationChannel](../../../com.aspose.cad.fileformats.glb/animationchannel/)>

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDuration() {#getduration}

```java
public float getDuration()
```

**Returns:** float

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

* class [LogicalChildOfRoot](../logicalchildofroot/)
* namespace [com.aspose.cad.fileformats.glb](../../com.aspose.cad.fileformats.glb/)
* assembly [Aspose.CAD](../../)

