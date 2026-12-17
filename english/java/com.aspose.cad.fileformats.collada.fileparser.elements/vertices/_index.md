---
title: "Vertices Class"
linktitle: "Vertices"
articleTitle: "Vertices"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Vertices class. The vertices. The vertices element declares the attributes and identity of mesh-vertic..."
type: docs
weight: 1320
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/vertices/"
keywords: "Vertices, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Vertices class

The vertices.
The vertices element declares the attributes and identity of mesh-vertices.
The vertices element describes mesh-vertices in a mesh geometry.
The mesh-vertices represent the position(identity) of the vertices comprising the mesh and other vertex attributes that are invariant to tessellation.

```java
public class Vertices extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Vertices](#constructor)() | Initializes a new instance of the Vertices class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getExtra](#getextra)() | Returns the extra. The extra element may appear any number of times. |
| [getId](#getid)() | Returns the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Required attribute. |
| [getInput](#getinput)() | Returns the input. The input element must occur at least one time. These inputs are local inputs. |
| [getName](#getname)() | Returns the name. The name attribute is the text string name of this element. Optional attribute. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setExtra](#setextra)(Extra[]) | Sets the extra. The extra element may appear any number of times. |
| [setId](#setid)(String) | Sets the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Required attribute. |
| [setInput](#setinput)(InputLocal[]) | Sets the input. The input element must occur at least one time. These inputs are local inputs. |
| [setName](#setname)(String) | Sets the name. The name attribute is the text string name of this element. Optional attribute. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Vertices() {#constructor}

Initializes a new instance of the Vertices class.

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

### getExtra() {#getextra}

Returns the extra. The extra element may appear any number of times.

```java
public final Extra[] getExtra()
```

**Returns:** the extra. The extra element may appear any number of times.

### getId() {#getid}

Returns the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Required attribute.

```java
public final String getId()
```

**Returns:** the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Required attribute.

### getInput() {#getinput}

Returns the input. The input element must occur at least one time. These inputs are local inputs.

```java
public final InputLocal[] getInput()
```

**Returns:** the input. The input element must occur at least one time. These inputs are local inputs.

### getName() {#getname}

Returns the name. The name attribute is the text string name of this element. Optional attribute.

```java
public final String getName()
```

**Returns:** the name. The name attribute is the text string name of this element. Optional attribute.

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

### setExtra(Extra[]) {#setextra}

Sets the extra. The extra element may appear any number of times.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | the extra. The extra element may appear any number of times. |

### setId(String) {#setid}

Sets the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Required attribute.

```java
public final void setId(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the id. The id attribute is a text string containing the unique identifier of this element. This value must be unique within the instance document. Required attribute. |

### setInput(InputLocal[]) {#setinput}

Sets the input. The input element must occur at least one time. These inputs are local inputs.

```java
public final void setInput(InputLocal[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InputLocal[] | the input. The input element must occur at least one time. These inputs are local inputs. |

### setName(String) {#setname}

Sets the name. The name attribute is the text string name of this element. Optional attribute.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the name. The name attribute is the text string name of this element. Optional attribute. |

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

