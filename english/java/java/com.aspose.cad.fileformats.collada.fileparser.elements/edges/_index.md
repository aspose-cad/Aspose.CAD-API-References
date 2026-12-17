---
title: "Edges Class"
linktitle: "Edges"
articleTitle: "Edges"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Edges class. The edges. Edges are limited by two vertices and have a curve for a geometric representat..."
type: docs
weight: 270
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/edges/"
keywords: "Edges, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Edges class

The edges.
Edges are limited by two vertices and have a curve for a geometric representation.
The segment of the curve is also limited by its start and end parameters.

```java
public class Edges extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Edges](#constructor)() | Initializes a new instance of the Edges class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() | Returns the count. |
| [getExtra](#getextra)() | Returns the extra. |
| [getId](#getid)() | Returns the id. A text string containing the unique identifier of this element. This value must be unique within the instance document. Required. |
| [getInput](#getinput)() | Returns the input. Five input elements are needed to define an edge, one for referencing the curve, two for referencing the two vertices, one for the orientation of the first vertex(the second is the opposite of the first) and one for the parametric values of the curve. |
| [getName](#getname)() | Returns the name. |
| [getPrimitives](#getprimitives)() | Returns the primitives. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCount](#setcount)(long) | Sets the count. |
| [setExtra](#setextra)(Extra[]) | Sets the extra. |
| [setId](#setid)(String) | Sets the id. A text string containing the unique identifier of this element. This value must be unique within the instance document. Required. |
| [setInput](#setinput)(InputLocalOffset[]) | Sets the input. Five input elements are needed to define an edge, one for referencing the curve, two for referencing the two vertices, one for the orientation of the first vertex(the second is the opposite of the first) and one for the parametric values of the curve. |
| [setName](#setname)(String) | Sets the name. |
| [setPrimitives](#setprimitives)(Primitives) | Sets the primitives. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Edges() {#constructor}

Initializes a new instance of the Edges class.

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

Returns the count.

```java
public final long getCount()
```

**Returns:** the count.

### getExtra() {#getextra}

Returns the extra.

```java
public final Extra[] getExtra()
```

**Returns:** the extra.

### getId() {#getid}

Returns the id. A text string containing the unique identifier of this element. This value must be unique within the instance document. Required.

```java
public final String getId()
```

**Returns:** the id. A text string containing the unique identifier of this element. This value must be unique within the instance document. Required.

### getInput() {#getinput}

Returns the input. Five input elements are needed to define an edge, one for referencing the curve, two for referencing the two vertices, one for the orientation of the first vertex(the second is the opposite of the first) and one for the parametric values of the curve.

```java
public final InputLocalOffset[] getInput()
```

**Returns:** the input. Five input elements are needed to define an edge, one for referencing the curve, two for referencing the two vertices, one for the orientation of the first vertex(the second is the opposite of the first) and one for the parametric values of the curve.

### getName() {#getname}

Returns the name.

```java
public final String getName()
```

**Returns:** the name.

### getPrimitives() {#getprimitives}

Returns the primitives.

```java
public final Primitives getPrimitives()
```

**Returns:** the primitives.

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

Sets the count.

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

Sets the id. A text string containing the unique identifier of this element. This value must be unique within the instance document. Required.

```java
public final void setId(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setInput(InputLocalOffset[]) {#setinput}

Sets the input. Five input elements are needed to define an edge, one for referencing the curve, two for referencing the two vertices, one for the orientation of the first vertex(the second is the opposite of the first) and one for the parametric values of the curve.

```java
public final void setInput(InputLocalOffset[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InputLocalOffset[] | The value to set. |

### setName(String) {#setname}

Sets the name.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setPrimitives(Primitives) {#setprimitives}

Sets the primitives.

```java
public final void setPrimitives(Primitives value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Primitives | The value to set. |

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

