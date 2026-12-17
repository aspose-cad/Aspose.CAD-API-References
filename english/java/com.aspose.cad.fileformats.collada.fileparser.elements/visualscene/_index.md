---
title: "VisualScene Class"
linktitle: "VisualScene"
articleTitle: "VisualScene"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.VisualScene class. The visual scene. The visual_scene element declares the base of the visual_scene hi..."
type: docs
weight: 1330
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/visualscene/"
keywords: "VisualScene, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## VisualScene class

The visual scene.
The visual_scene element declares the base of the visual_scene hierarchy or scene graph.
The scene contains elements that comprise much of the visual and transformational information content as created by the authoring tools.

```java
public class VisualScene extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [VisualScene](#constructor)() | Initializes a new instance of the VisualScene class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAsset](#getasset)() | Returns the asset. The visual_scene element may contain an asset element. |
| [getClass](#getclass)() |  |
| [getEvaluateScene](#getevaluatescene)() | Returns the evaluate scene. The evaluate_scene element declares information specifying how to evaluate this visual_scene. There may be any number of evaluate_scene elements. They are evaluated in order and particular one may be disabled via setting enabled=false. |
| [getExtra](#getextra)() | Returns the extra. The extra element may appear any number of times. |
| [getId](#getid)() | Returns the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute. |
| [getName](#getname)() | Returns the name. The name attribute is the text string name of this element. Optional attribute. |
| [getNode](#getnode)() | Returns the node. The visual_scene element must have at least one node element. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAsset](#setasset)(Asset) | Sets the asset. The visual_scene element may contain an asset element. |
| [setEvaluateScene](#setevaluatescene)(EvaluateScene[]) | Sets the evaluate scene. The evaluate_scene element declares information specifying how to evaluate this visual_scene. There may be any number of evaluate_scene elements. They are evaluated in order and particular one may be disabled via setting enabled=false. |
| [setExtra](#setextra)(Extra[]) | Sets the extra. The extra element may appear any number of times. |
| [setId](#setid)(String) | Sets the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute. |
| [setName](#setname)(String) | Sets the name. The name attribute is the text string name of this element. Optional attribute. |
| [setNode](#setnode)(Node[]) | Sets the node. The visual_scene element must have at least one node element. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### VisualScene() {#constructor}

Initializes a new instance of the VisualScene class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAsset() {#getasset}

Returns the asset. The visual_scene element may contain an asset element.

```java
public final Asset getAsset()
```

**Returns:** the asset. The visual_scene element may contain an asset element.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getEvaluateScene() {#getevaluatescene}

Returns the evaluate scene. The evaluate_scene element declares information specifying how to evaluate this visual_scene. There may be any number of evaluate_scene elements. They are evaluated in order and particular one may be disabled via setting enabled=false.

```java
public final EvaluateScene[] getEvaluateScene()
```

**Returns:** the evaluate scene. The evaluate_scene element declares information specifying how to evaluate this visual_scene. There may be any number of evaluate_scene elements. They are evaluated in order and particular one may be disabled via setting enabled=false.

### getExtra() {#getextra}

Returns the extra. The extra element may appear any number of times.

```java
public final Extra[] getExtra()
```

**Returns:** the extra. The extra element may appear any number of times.

### getId() {#getid}

Returns the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute.

```java
public final String getId()
```

**Returns:** the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute.

### getName() {#getname}

Returns the name. The name attribute is the text string name of this element. Optional attribute.

```java
public final String getName()
```

**Returns:** the name. The name attribute is the text string name of this element. Optional attribute.

### getNode() {#getnode}

Returns the node. The visual_scene element must have at least one node element.

```java
public final Node[] getNode()
```

**Returns:** the node. The visual_scene element must have at least one node element.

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

### setAsset(Asset) {#setasset}

Sets the asset. The visual_scene element may contain an asset element.

```java
public final void setAsset(Asset value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Asset | The value to set. |

### setEvaluateScene(EvaluateScene[]) {#setevaluatescene}

Sets the evaluate scene. The evaluate_scene element declares information specifying how to evaluate this visual_scene. There may be any number of evaluate_scene elements. They are evaluated in order and particular one may be disabled via setting enabled=false.

```java
public final void setEvaluateScene(EvaluateScene[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | EvaluateScene[] | The value to set. |

### setExtra(Extra[]) {#setextra}

Sets the extra. The extra element may appear any number of times.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | The value to set. |

### setId(String) {#setid}

Sets the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Optional attribute.

```java
public final void setId(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setName(String) {#setname}

Sets the name. The name attribute is the text string name of this element. Optional attribute.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setNode(Node[]) {#setnode}

Sets the node. The visual_scene element must have at least one node element.

```java
public final void setNode(Node[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Node[] | The value to set. |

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

* class [ColladaElement](../colladaelement/)
* namespace [com.aspose.cad.fileformats.collada.fileparser.elements](../../com.aspose.cad.fileformats.collada.fileparser.elements/)
* assembly [Aspose.CAD](../../)

