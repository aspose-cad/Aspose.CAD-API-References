---
title: "Render Class"
linktitle: "Render"
articleTitle: "Render"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Render class. The evaluate scene render. Describes one effect pass to evaluate a scene."
type: docs
weight: 1000
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/render/"
keywords: "Render, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Render class

The evaluate scene render.
Describes one effect pass to evaluate a scene.

```java
public class Render extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Render](#constructor)() | Initializes a new instance of the Render class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getCameraNode](#getcameranode)() | Returns the camera node. Refers to a node that contains a camera describing the viewpoint from which to render this composition step. Optional. |
| [getClass](#getclass)() |  |
| [getExtra](#getextra)() | Returns the extra. |
| [getInstanceMaterial](#getinstancematerial)() | Returns the instance material. Specifies which effect to render in this composition step while evaluating the scene. |
| [getLayer](#getlayer)() | Returns the layer. Specifies which layer or layers to render in this composition step while evaluating the scene. |
| [getName](#getname)() | Returns the name. The text string name of this element. Optional. |
| [getSid](#getsid)() | Returns the sid. A text string value containing the scoped identifier of this element. This value must be unique within the scope of the parent element. Optional. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCameraNode](#setcameranode)(String) | Sets the camera node. Refers to a node that contains a camera describing the viewpoint from which to render this composition step. Optional. |
| [setExtra](#setextra)(Extra[]) | Sets the extra. |
| [setInstanceMaterial](#setinstancematerial)(InstanceMaterialRendering) | Sets the instance material. Specifies which effect to render in this composition step while evaluating the scene. |
| [setLayer](#setlayer)(String[]) | Sets the layer. Specifies which layer or layers to render in this composition step while evaluating the scene. |
| [setName](#setname)(String) | Sets the name. The text string name of this element. Optional. |
| [setSid](#setsid)(String) | Sets the sid. A text string value containing the scoped identifier of this element. This value must be unique within the scope of the parent element. Optional. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Render() {#constructor}

Initializes a new instance of the Render class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getCameraNode() {#getcameranode}

Returns the camera node. Refers to a node that contains a camera describing the viewpoint from which to render this composition step. Optional.

```java
public final String getCameraNode()
```

**Returns:** the camera node. Refers to a node that contains a camera describing the viewpoint from which to render this composition step. Optional.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getExtra() {#getextra}

Returns the extra.

```java
public final Extra[] getExtra()
```

**Returns:** the extra.

### getInstanceMaterial() {#getinstancematerial}

Returns the instance material. Specifies which effect to render in this composition step while evaluating the scene.

```java
public final InstanceMaterialRendering getInstanceMaterial()
```

**Returns:** the instance material. Specifies which effect to render in this composition step while evaluating the scene.

### getLayer() {#getlayer}

Returns the layer. Specifies which layer or layers to render in this composition step while evaluating the scene.

```java
public final String[] getLayer()
```

**Returns:** the layer. Specifies which layer or layers to render in this composition step while evaluating the scene.

### getName() {#getname}

Returns the name. The text string name of this element. Optional.

```java
public final String getName()
```

**Returns:** the name. The text string name of this element. Optional.

### getSid() {#getsid}

Returns the sid. A text string value containing the scoped identifier of this element. This value must be unique within the scope of the parent element. Optional.

```java
public final String getSid()
```

**Returns:** the sid. A text string value containing the scoped identifier of this element. This value must be unique within the scope of the parent element. Optional.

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

### setCameraNode(String) {#setcameranode}

Sets the camera node. Refers to a node that contains a camera describing the viewpoint from which to render this composition step. Optional.

```java
public final void setCameraNode(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the camera node. Refers to a node that contains a camera describing the viewpoint from which to render this composition step. Optional. |

### setExtra(Extra[]) {#setextra}

Sets the extra.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | the extra. |

### setInstanceMaterial(InstanceMaterialRendering) {#setinstancematerial}

Sets the instance material. Specifies which effect to render in this composition step while evaluating the scene.

```java
public final void setInstanceMaterial(InstanceMaterialRendering value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InstanceMaterialRendering | the instance material. Specifies which effect to render in this composition step while evaluating the scene. |

### setLayer(String[]) {#setlayer}

Sets the layer. Specifies which layer or layers to render in this composition step while evaluating the scene.

```java
public final void setLayer(String[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String[] | the layer. Specifies which layer or layers to render in this composition step while evaluating the scene. |

### setName(String) {#setname}

Sets the name. The text string name of this element. Optional.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the name. The text string name of this element. Optional. |

### setSid(String) {#setsid}

Sets the sid. A text string value containing the scoped identifier of this element. This value must be unique within the scope of the parent element. Optional.

```java
public final void setSid(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the sid. A text string value containing the scoped identifier of this element. This value must be unique within the scope of the parent element. Optional. |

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

