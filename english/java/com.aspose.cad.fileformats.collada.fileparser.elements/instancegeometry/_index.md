---
title: "InstanceGeometry Class"
linktitle: "InstanceGeometry"
articleTitle: "InstanceGeometry"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.InstanceGeometry class. The instance geometry. The instance_geometry element declares the instantiatio..."
type: docs
weight: 590
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/instancegeometry/"
keywords: "InstanceGeometry, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## InstanceGeometry class

The instance geometry.
The instance_geometry element declares the instantiation of a COLLADA geometry resource.

```java
public class InstanceGeometry extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [InstanceGeometry](#constructor)() | Initializes a new instance of the InstanceGeometry class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBindMaterial](#getbindmaterial)() | Returns the bind material. Bind a specific material to a piece of geometry, binding varying and uniform parameters at the same time. |
| [getClass](#getclass)() |  |
| [getExtra](#getextra)() | Returns the extra. The extra element may appear any number of times. |
| [getName](#getname)() | Returns the name. The name attribute is the text string name of this element. Optional attribute. |
| [getSid](#getsid)() | Returns the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute. |
| [getUrl](#geturl)() | Returns the url. The url attribute refers to resource. This may refer to a local resource using a relative URL fragment identifier that begins with the "#" character. The url attribute may refer to an external resource using an absolute or relative URL. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setBindMaterial](#setbindmaterial)(BindMaterial) | Sets the bind material. Bind a specific material to a piece of geometry, binding varying and uniform parameters at the same time. |
| [setExtra](#setextra)(Extra[]) | Sets the extra. The extra element may appear any number of times. |
| [setName](#setname)(String) | Sets the name. The name attribute is the text string name of this element. Optional attribute. |
| [setSid](#setsid)(String) | Sets the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute. |
| [setUrl](#seturl)(String) | Sets the url. The url attribute refers to resource. This may refer to a local resource using a relative URL fragment identifier that begins with the "#" character. The url attribute may refer to an external resource using an absolute or relative URL. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### InstanceGeometry() {#constructor}

Initializes a new instance of the InstanceGeometry class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBindMaterial() {#getbindmaterial}

Returns the bind material. Bind a specific material to a piece of geometry, binding varying and uniform parameters at the same time.

```java
public final BindMaterial getBindMaterial()
```

**Returns:** the bind material. Bind a specific material to a piece of geometry, binding varying and uniform parameters at the same time.

### getClass() {#getclass}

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

### getName() {#getname}

Returns the name. The name attribute is the text string name of this element. Optional attribute.

```java
public final String getName()
```

**Returns:** the name. The name attribute is the text string name of this element. Optional attribute.

### getSid() {#getsid}

Returns the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute.

```java
public final String getSid()
```

**Returns:** the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute.

### getUrl() {#geturl}

Returns the url. The url attribute refers to resource. This may refer to a local resource using a relative URL fragment identifier that begins with the "#" character. The url attribute may refer to an external resource using an absolute or relative URL.

```java
public final String getUrl()
```

**Returns:** the url. The url attribute refers to resource. This may refer to a local resource using a relative URL fragment identifier that begins with the "#" character. The url attribute may refer to an external resource using an absolute or relative URL.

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

### setBindMaterial(BindMaterial) {#setbindmaterial}

Sets the bind material. Bind a specific material to a piece of geometry, binding varying and uniform parameters at the same time.

```java
public final void setBindMaterial(BindMaterial value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | BindMaterial | The value to set. |

### setExtra(Extra[]) {#setextra}

Sets the extra. The extra element may appear any number of times.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | The value to set. |

### setName(String) {#setname}

Sets the name. The name attribute is the text string name of this element. Optional attribute.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setSid(String) {#setsid}

Sets the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute.

```java
public final void setSid(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setUrl(String) {#seturl}

Sets the url. The url attribute refers to resource. This may refer to a local resource using a relative URL fragment identifier that begins with the "#" character. The url attribute may refer to an external resource using an absolute or relative URL.

```java
public final void setUrl(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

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

