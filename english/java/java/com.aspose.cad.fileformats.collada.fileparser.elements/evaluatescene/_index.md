---
title: "EvaluateScene Class"
linktitle: "EvaluateScene"
articleTitle: "EvaluateScene"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.EvaluateScene class. The evaluate scene. The evaluate_scene element declares information specifying ho..."
type: docs
weight: 390
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/evaluatescene/"
keywords: "EvaluateScene, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## EvaluateScene class

The evaluate scene.
The evaluate_scene element declares information specifying how to evaluate this visual_scene.
There may be any number of evaluate_scene elements.
They are evaluated in order and particular one may be disabled via setting enabled=false.

```java
public class EvaluateScene extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [EvaluateScene](#constructor)() | Initializes a new instance of the `EvaluateScene` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAsset](#getasset)() | Returns the asset. |
| [getClass](#getclass)() |  |
| [getEnable](#getenable)() | Returns a value indicating whether evaluate is enable. Allow this to be disabled and hence skipped during evaluation. This is useful for debug |
| [getExtra](#getextra)() | Returns the extra. The extra element may appear any number of times. |
| [getId](#getid)() | Returns the id. |
| [getName](#getname)() | Returns the name. |
| [getRender](#getrender)() | Returns the render. The render element describes one effect pass to evaluate the scene. There must be at least one render element. |
| [getSid](#getsid)() | Returns the sid. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAsset](#setasset)(Asset) | Sets the asset. |
| [setEnable](#setenable)(boolean) | Sets a value indicating whether evaluate is enable. Allow this to be disabled and hence skipped during evaluation. This is useful for debug |
| [setExtra](#setextra)(Extra[]) | Sets the extra. The extra element may appear any number of times. |
| [setId](#setid)(String) | Sets the id. |
| [setName](#setname)(String) | Sets the name. |
| [setRender](#setrender)(Render[]) | Sets the render. The render element describes one effect pass to evaluate the scene. There must be at least one render element. |
| [setSid](#setsid)(String) | Sets the sid. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### EvaluateScene() {#constructor}

Initializes a new instance of the [`EvaluateScene`](../evaluatescene/) class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAsset() {#getasset}

Returns the asset.

```java
public final Asset getAsset()
```

**Returns:** the asset.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getEnable() {#getenable}

Returns a value indicating whether evaluate is enable. Allow this to be disabled and hence skipped during evaluation. This is useful for debug

```java
public final boolean getEnable()
```

**Returns:** a value indicating whether evaluate is enable. Allow this to be disabled and hence skipped during evaluation. This is useful for debug.

### getExtra() {#getextra}

Returns the extra. The extra element may appear any number of times.

```java
public final Extra[] getExtra()
```

**Returns:** the extra. The extra element may appear any number of times.

### getId() {#getid}

Returns the id.

```java
public final String getId()
```

**Returns:** the id.

### getName() {#getname}

Returns the name.

```java
public final String getName()
```

**Returns:** the name.

### getRender() {#getrender}

Returns the render. The render element describes one effect pass to evaluate the scene. There must be at least one render element.

```java
public final Render[] getRender()
```

**Returns:** the render. The render element describes one effect pass to evaluate the scene. There must be at least one render element.

### getSid() {#getsid}

Returns the sid.

```java
public final String getSid()
```

**Returns:** the sid.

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

Sets the asset.

```java
public final void setAsset(Asset value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Asset | the asset. |

### setEnable(boolean) {#setenable}

Sets a value indicating whether evaluate is enable. Allow this to be disabled and hence skipped during evaluation. This is useful for debug

```java
public final void setEnable(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether evaluate is enable. Allow this to be disabled and hence skipped during evaluation. This is useful for debug. |

### setExtra(Extra[]) {#setextra}

Sets the extra. The extra element may appear any number of times.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | the extra. The extra element may appear any number of times. |

### setId(String) {#setid}

Sets the id.

```java
public final void setId(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the id. |

### setName(String) {#setname}

Sets the name.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the name. |

### setRender(Render[]) {#setrender}

Sets the render. The render element describes one effect pass to evaluate the scene. There must be at least one render element.

```java
public final void setRender(Render[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Render[] | the render. The render element describes one effect pass to evaluate the scene. There must be at least one render element. |

### setSid(String) {#setsid}

Sets the sid.

```java
public final void setSid(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the sid. |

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

