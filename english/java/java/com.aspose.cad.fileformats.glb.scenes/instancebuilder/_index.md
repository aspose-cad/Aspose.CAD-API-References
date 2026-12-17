---
title: "InstanceBuilder Class"
linktitle: "InstanceBuilder"
articleTitle: "InstanceBuilder"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.scenes.InstanceBuilder class. Represents an element within `SceneBuilder.Instances`(SceneBuilder.getInstances())"
type: docs
weight: 80
url: "/java/com.aspose.cad.fileformats.glb.scenes/instancebuilder/"
keywords: "InstanceBuilder, com.aspose.cad.fileformats.glb.scenes, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## InstanceBuilder class

Represents an element within `SceneBuilder.Instances`([`SceneBuilder.getInstances()`](../scenebuilder/getinstances/))

```java
public final class InstanceBuilder
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getContent](#getcontent)() | Returns the content of this instance.` ` It can be one of those types:` ` - [`FixedTransformer`](../fixedtransformer/)` ` - [`RigidTransformer`](../rigidtransformer/)` ` - [`SkinnedTransformer`](../skinnedtransformer/)` ` |
| [getExtras](#getextras)() | Returns the custom data of this object. |
| [getMaterials](#getmaterials)() | Returns the materials used by `Content`([`InstanceBuilder.getContent()`](./getcontent/)/[`InstanceBuilder.setContent(ContentTransformer)`](./setcontent/)). |
| [getName](#getname)() | Returns the display text name of this object, or null. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [remove](#remove)() | Removes this instance from its parent [`SceneBuilder`](../scenebuilder/). |
| [setContent](#setcontent)(ContentTransformer) | Sets the content of this instance.` ` It can be one of those types:` ` - [`FixedTransformer`](../fixedtransformer/)` ` - [`RigidTransformer`](../rigidtransformer/)` ` - [`SkinnedTransformer`](../skinnedtransformer/)` ` |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [withExtras](#withextras)(JsonContent) |  |
| [withName](#withname)(String) |  |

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

### getContent() {#getcontent}

Returns the content of this instance.`
`
It can be one of those types:`
`
- [`FixedTransformer`](../fixedtransformer/)`
`
- [`RigidTransformer`](../rigidtransformer/)`
`
- [`SkinnedTransformer`](../skinnedtransformer/)`
`

```java
public ContentTransformer getContent()
```

**Returns:** the content of this instance. It can be one of those types: - [`FixedTransformer`](../fixedtransformer/) - [`RigidTransformer`](../rigidtransformer/) - [`SkinnedTransformer`](../skinnedtransformer/).

### getExtras() {#getextras}

Returns the custom data of this object.

```java
public JsonContent getExtras()
```

**Returns:** the custom data of this object.

### getMaterials() {#getmaterials}

Returns the materials used by `Content`([`InstanceBuilder.getContent()`](./getcontent/)/[`InstanceBuilder.setContent(ContentTransformer)`](./setcontent/)).

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<MaterialBuilder> getMaterials()
```

**Returns:** the materials used by `Content`([`InstanceBuilder.getContent()`](./getcontent/)/[`InstanceBuilder.setContent(ContentTransformer)`](./setcontent/)).

### getName() {#getname}

Returns the display text name of this object, or null.

`**⚠️ DO NOT USE AS AN OBJECT ID ⚠️**` see remarks.

glTF does not define any rule for object names.`
`
This means that names can be null or non unique.`
`
So don't use names for anything other than object name display.`
`
If you need to reference objects by some ID, use lookup tables instead.

```java
public String getName()
```

**Returns:** the display text name of this object, or null. `⚠️ DO NOT USE AS AN OBJECT ID ⚠️ ` see remarks. glTF does not define any rule for object names. This means that names can be null or non unique. So don't use names for anything other than object name display. If you need to reference objects by some ID, use lookup tables instead.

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

### remove() {#remove}

Removes this instance from its parent [`SceneBuilder`](../scenebuilder/).

```java
public void remove()
```

### setContent(ContentTransformer) {#setcontent}

Sets the content of this instance.`
`
It can be one of those types:`
`
- [`FixedTransformer`](../fixedtransformer/)`
`
- [`RigidTransformer`](../rigidtransformer/)`
`
- [`SkinnedTransformer`](../skinnedtransformer/)`
`

```java
public void setContent(ContentTransformer value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ContentTransformer | the content of this instance. It can be one of those types: - [`FixedTransformer`](../fixedtransformer/) - [`RigidTransformer`](../rigidtransformer/) - [`SkinnedTransformer`](../skinnedtransformer/). |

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

### withExtras(JsonContent) {#withextras}

```java
public InstanceBuilder withExtras(JsonContent extras)
```

| Parameter | Type | Description |
| --- | --- | --- |
| extras | JsonContent |  |

**Returns:** [InstanceBuilder](../../../com.aspose.cad.fileformats.glb.scenes/instancebuilder/)

### withName(String) {#withname}

```java
public InstanceBuilder withName(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |

**Returns:** [InstanceBuilder](../../../com.aspose.cad.fileformats.glb.scenes/instancebuilder/)

### See Also

* namespace [com.aspose.cad.fileformats.glb.scenes](../../com.aspose.cad.fileformats.glb.scenes/)
* assembly [Aspose.CAD](../../)

