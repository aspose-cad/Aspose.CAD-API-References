---
title: "Faces Class"
linktitle: "Faces"
articleTitle: "Faces"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Faces class. The faces. Faces are limited by one or more wires."
type: docs
weight: 410
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/faces/"
keywords: "Faces, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Faces class

The faces.
Faces are limited by one or more wires.

```java
public class Faces extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Faces](#constructor)() | Initializes a new instance of the Faces class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() | Returns the count. The number of faces. Required. |
| [getExtra](#getextra)() | Returns the extra. |
| [getId](#getid)() | Returns the id. The text string containing the unique identifier of the faces element. This value must be unique within the instance document. Required. |
| [getInput](#getinput)() | Returns the input. Two input elements are needed to define a face, one for referencing the surface and one for referencing the wires themselves. The third is needed for the orientation of each wires. |
| [getName](#getname)() | Returns the name. The text string name of the element. Optional. |
| [getPrimitives](#getprimitives)() | Returns the primitives. The indices for referencing the surface and wires for each face. |
| [getWiresCount](#getwirescount)() | Returns the wires count. Contains a list of integers describing the number of wires for each face. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCount](#setcount)(long) | Sets the count. The number of faces. Required. |
| [setExtra](#setextra)(Extra[]) | Sets the extra. |
| [setId](#setid)(String) | Sets the id. The text string containing the unique identifier of the faces element. This value must be unique within the instance document. Required. |
| [setInput](#setinput)(InputLocalOffset[]) | Sets the input. Two input elements are needed to define a face, one for referencing the surface and one for referencing the wires themselves. The third is needed for the orientation of each wires. |
| [setName](#setname)(String) | Sets the name. The text string name of the element. Optional. |
| [setPrimitives](#setprimitives)(Primitives) | Sets the primitives. The indices for referencing the surface and wires for each face. |
| [setWiresCount](#setwirescount)(String) | Sets the wires count. Contains a list of integers describing the number of wires for each face. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Faces() {#constructor}

Initializes a new instance of the Faces class.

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

### getCount() {#getcount}

Returns the count. The number of faces. Required.

```java
public final long getCount()
```

**Returns:** the count. The number of faces. Required.

### getExtra() {#getextra}

Returns the extra.

```java
public final Extra[] getExtra()
```

**Returns:** the extra.

### getId() {#getid}

Returns the id. The text string containing the unique identifier of the faces element. This value must be unique within the instance document. Required.

```java
public final String getId()
```

**Returns:** the id. The text string containing the unique identifier of the faces element. This value must be unique within the instance document. Required.

### getInput() {#getinput}

Returns the input. Two input elements are needed to define a face, one for referencing the surface and one for referencing the wires themselves. The third is needed for the orientation of each wires.

```java
public final InputLocalOffset[] getInput()
```

**Returns:** the input. Two input elements are needed to define a face, one for referencing the surface and one for referencing the wires themselves. The third is needed for the orientation of each wires.

### getName() {#getname}

Returns the name. The text string name of the element. Optional.

```java
public final String getName()
```

**Returns:** the name. The text string name of the element. Optional.

### getPrimitives() {#getprimitives}

Returns the primitives. The indices for referencing the surface and wires for each face.

```java
public final Primitives getPrimitives()
```

**Returns:** the primitives. The indices for referencing the surface and wires for each face.

### getWiresCount() {#getwirescount}

Returns the wires count. Contains a list of integers describing the number of wires for each face.

```java
public final String getWiresCount()
```

**Returns:** the wires count. Contains a list of integers describing the number of wires for each face.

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

### setCount(long) {#setcount}

Sets the count. The number of faces. Required.

```java
public final void setCount(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | The value to set. |

### setExtra(Extra[]) {#setextra}

Sets the extra.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | The value to set. |

### setId(String) {#setid}

Sets the id. The text string containing the unique identifier of the faces element. This value must be unique within the instance document. Required.

```java
public final void setId(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setInput(InputLocalOffset[]) {#setinput}

Sets the input. Two input elements are needed to define a face, one for referencing the surface and one for referencing the wires themselves. The third is needed for the orientation of each wires.

```java
public final void setInput(InputLocalOffset[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InputLocalOffset[] | The value to set. |

### setName(String) {#setname}

Sets the name. The text string name of the element. Optional.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setPrimitives(Primitives) {#setprimitives}

Sets the primitives. The indices for referencing the surface and wires for each face.

```java
public final void setPrimitives(Primitives value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Primitives | The value to set. |

### setWiresCount(String) {#setwirescount}

Sets the wires count. Contains a list of integers describing the number of wires for each face.

```java
public final void setWiresCount(String value)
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

