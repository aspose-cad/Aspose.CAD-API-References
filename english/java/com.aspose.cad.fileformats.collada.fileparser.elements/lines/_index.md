---
title: "Lines Class"
linktitle: "Lines"
articleTitle: "Lines"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Lines class. The lines. The lines element provides the information needed to bind vertex attributes to..."
type: docs
weight: 770
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/lines/"
keywords: "Lines, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Lines class

The lines.
The lines element provides the information needed to bind vertex attributes together and then organize those vertices into individual lines.
Each line described by the mesh has two vertices.
The first line is formed from first and second vertices.
The second line is formed from the third and fourth vertices and so on.

```java
public class Lines extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Lines](#constructor)() | Initializes a new instance of the Lines class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() | Returns the count. The count attribute indicates the number of line primitives. Required attribute. |
| [getExtra](#getextra)() | Returns the extra. The extra element may appear any number of times. |
| [getInput](#getinput)() | Returns the input. The input element may occur any number of times. This input is a local input with the offset and set attributes. |
| [getMaterial](#getmaterial)() | Returns the material. |
| [getName](#getname)() | Returns the name. The name attribute is the text string name of this element. Optional attribute. |
| [getPrimitives](#getprimitives)() | Returns the primitives. The lines element may have zero or one primitives element. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCount](#setcount)(long) | Sets the count. The count attribute indicates the number of line primitives. Required attribute. |
| [setExtra](#setextra)(Extra[]) | Sets the extra. The extra element may appear any number of times. |
| [setInput](#setinput)(InputLocalOffset[]) | Sets the input. The input element may occur any number of times. This input is a local input with the offset and set attributes. |
| [setMaterial](#setmaterial)(String) | Sets the material. |
| [setName](#setname)(String) | Sets the name. The name attribute is the text string name of this element. Optional attribute. |
| [setPrimitives](#setprimitives)(Primitives) | Sets the primitives. The lines element may have zero or one primitives element. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Lines() {#constructor}

Initializes a new instance of the Lines class.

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

Returns the count. The count attribute indicates the number of line primitives. Required attribute.

```java
public final long getCount()
```

**Returns:** the count. The count attribute indicates the number of line primitives. Required attribute.

### getExtra() {#getextra}

Returns the extra. The extra element may appear any number of times.

```java
public final Extra[] getExtra()
```

**Returns:** the extra. The extra element may appear any number of times.

### getInput() {#getinput}

Returns the input. The input element may occur any number of times. This input is a local input with the offset and set attributes.

```java
public final InputLocalOffset[] getInput()
```

**Returns:** the input. The input element may occur any number of times. This input is a local input with the offset and set attributes.

### getMaterial() {#getmaterial}

Returns the material.

```java
public final String getMaterial()
```

**Returns:** the material.

### getName() {#getname}

Returns the name. The name attribute is the text string name of this element. Optional attribute.

```java
public final String getName()
```

**Returns:** the name. The name attribute is the text string name of this element. Optional attribute.

### getPrimitives() {#getprimitives}

Returns the primitives. The lines element may have zero or one primitives element.

```java
public final Primitives getPrimitives()
```

**Returns:** the primitives. The lines element may have zero or one primitives element.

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

Sets the count. The count attribute indicates the number of line primitives. Required attribute.

```java
public final void setCount(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | The value to set. |

### setExtra(Extra[]) {#setextra}

Sets the extra. The extra element may appear any number of times.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | The value to set. |

### setInput(InputLocalOffset[]) {#setinput}

Sets the input. The input element may occur any number of times. This input is a local input with the offset and set attributes.

```java
public final void setInput(InputLocalOffset[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InputLocalOffset[] | The value to set. |

### setMaterial(String) {#setmaterial}

Sets the material.

```java
public final void setMaterial(String value)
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

### setPrimitives(Primitives) {#setprimitives}

Sets the primitives. The lines element may have zero or one primitives element.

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

