---
title: "Scene Class"
linktitle: "Scene"
articleTitle: "Scene"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Scene class. The scene. The scene embodies the entire set of information that can be visualized from t..."
type: docs
weight: 1030
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/scene/"
keywords: "Scene, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Scene class

The scene.
The scene embodies the entire set of information that can be visualized from the contents of a COLLADA resource.
The scene element declares the base of the scene hierarchy or scene graph.
The scene contains elements that comprise much of the visual and transformational information content as created by the authoring tools.

```java
public class Scene extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Scene](#constructor)() | Initializes a new instance of the Scene class. |

## Methods

| Name | Description |
| --- | --- |
| [createNode](#createnode)() |  |
| [createNode](#createnode_1)(String) | Creates a new [`Node`](../../com.aspose.cad.fileformats.glb/node/) instance, adds it to `GlbData.LogicalNodes`([`GlbData.getLogicalNodes()`](../../com.aspose.cad.fileformats.glb/glbdata/#getlogicalnodes)) and references it as a child in the current graph. |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(Object) |  |
| [getClass](#getclass)() |  |
| [getClass](#getclass_1)() |  |
| [getExtra](#getextra)() | Returns the extra. The extra element may appear any number of times. |
| [getInstancePhysicsScene](#getinstancephysicsscene)() | Returns the instance physics scene. The instance_physics_scene element declares the instantiation of a COLLADA physics_scene resource. The instance_physics_scene element may appear any number of times. |
| [getInstanceVisualScene](#getinstancevisualscene)() | Returns the instance visual scene. The instance_visual_scene element declares the instantiation of a COLLADA visual_scene resource. The instance_visual_scene element may only appear once. |
| [getVisualChildren](#getvisualchildren)() |  |
| [hashCode](#hashcode)() |  |
| [hashCode](#hashcode_1)() |  |
| [notify](#notify)() |  |
| [notify](#notify_1)() |  |
| [notifyAll](#notifyall)() |  |
| [notifyAll](#notifyall_1)() |  |
| [setExtra](#setextra)(Extra[]) | Sets the extra. The extra element may appear any number of times. |
| [setInstancePhysicsScene](#setinstancephysicsscene)(InstanceWithExtra[]) | Sets the instance physics scene. The instance_physics_scene element declares the instantiation of a COLLADA physics_scene resource. The instance_physics_scene element may appear any number of times. |
| [setInstanceVisualScene](#setinstancevisualscene)(InstanceVisualScene) | Sets the instance visual scene. The instance_visual_scene element declares the instantiation of a COLLADA visual_scene resource. The instance_visual_scene element may only appear once. |
| [toString](#tostring)() |  |
| [toString](#tostring_1)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [wait](#wait_3)() |  |
| [wait](#wait_4)(long) |  |
| [wait](#wait_5)(long, int) |  |

### Scene() {#constructor}

Initializes a new instance of the Scene class.

### createNode() {#createnode}

```java
public Node createNode()
```

**Returns:** [Node](../../com.aspose.cad.fileformats.glb/node/)

### createNode(String) {#createnode_1}

Creates a new [`Node`](../../com.aspose.cad.fileformats.glb/node/) instance,
adds it to `GlbData.LogicalNodes`([`GlbData.getLogicalNodes()`](../../com.aspose.cad.fileformats.glb/glbdata/#getlogicalnodes))
and references it as a child in the current graph.

```java
public Node createNode(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | The name of the instance. |

**Returns:** A [`Node`](../../com.aspose.cad.fileformats.glb/node/) instance.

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

### getInstancePhysicsScene() {#getinstancephysicsscene}

Returns the instance physics scene. The instance_physics_scene element declares the instantiation of a COLLADA physics_scene resource. The instance_physics_scene element may appear any number of times.

```java
public final InstanceWithExtra[] getInstancePhysicsScene()
```

**Returns:** the instance physics scene. The instance_physics_scene element declares the instantiation of a COLLADA physics_scene resource. The instance_physics_scene element may appear any number of times.

### getInstanceVisualScene() {#getinstancevisualscene}

Returns the instance visual scene. The instance_visual_scene element declares the instantiation of a COLLADA visual_scene resource. The instance_visual_scene element may only appear once.

```java
public final InstanceVisualScene getInstanceVisualScene()
```

**Returns:** the instance visual scene. The instance_visual_scene element declares the instantiation of a COLLADA visual_scene resource. The instance_visual_scene element may only appear once.

### getVisualChildren() {#getvisualchildren}

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Node> getVisualChildren()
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

### setInstancePhysicsScene(InstanceWithExtra[]) {#setinstancephysicsscene}

Sets the instance physics scene. The instance_physics_scene element declares the instantiation of a COLLADA physics_scene resource. The instance_physics_scene element may appear any number of times.

```java
public final void setInstancePhysicsScene(InstanceWithExtra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InstanceWithExtra[] | The value to set. |

### setInstanceVisualScene(InstanceVisualScene) {#setinstancevisualscene}

Sets the instance visual scene. The instance_visual_scene element declares the instantiation of a COLLADA visual_scene resource. The instance_visual_scene element may only appear once.

```java
public final void setInstanceVisualScene(InstanceVisualScene value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InstanceVisualScene | The value to set. |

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

