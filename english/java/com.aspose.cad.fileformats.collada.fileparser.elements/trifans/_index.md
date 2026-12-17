---
title: "Trifans Class"
linktitle: "Trifans"
articleTitle: "Trifans"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Trifans class. The TRIFANS. The TRIFANS element provides the information needed to bind vertex attribu..."
type: docs
weight: 1300
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/trifans/"
keywords: "Trifans, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Trifans class

The TRIFANS.
The TRIFANS element provides the information needed to bind vertex attributes together and then organize those vertices into connected triangles.
Each triangle described by the mesh has three vertices.
The first triangle is formed from first, second, and third vertices.
Each subsequent triangle is formed from the current vertex, reusing the first and the previous vertices.

```java
public class Trifans extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Trifans](#constructor)() | Initializes a new instance of the Trifans class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() | Returns the count. The count attribute indicates the number of triangle fan primitives. Required attribute. |
| [getExtra](#getextra)() | Returns the extra. |
| [getInput](#getinput)() | Returns the input. The input element may occur any number of times. This input is a local input with the offset and set attributes |
| [getMaterial](#getmaterial)() | Returns the material. The material attribute declares a symbol for a material. This symbol is bound to a material at the time of instantiation. If the material attribute is not specified then the lighting and shading results are application defined. Optional attribute |
| [getName](#getname)() | Returns the name. The name attribute is the text string name of this element. Optional attribute. |
| [getPrimitives](#getprimitives)() | Returns the primitives. The TRIFANS element may have any number of primitives elements. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCount](#setcount)(long) | Sets the count. The count attribute indicates the number of triangle fan primitives. Required attribute. |
| [setExtra](#setextra)(Extra[]) | Sets the extra. |
| [setInput](#setinput)(InputLocalOffset[]) | Sets the input. The input element may occur any number of times. This input is a local input with the offset and set attributes |
| [setMaterial](#setmaterial)(String) | Sets the material. The material attribute declares a symbol for a material. This symbol is bound to a material at the time of instantiation. If the material attribute is not specified then the lighting and shading results are application defined. Optional attribute |
| [setName](#setname)(String) | Sets the name. The name attribute is the text string name of this element. Optional attribute. |
| [setPrimitives](#setprimitives)(Primitives[]) | Sets the primitives. The TRIFANS element may have any number of primitives elements. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Trifans() {#constructor}

Initializes a new instance of the Trifans class.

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

Returns the count. The count attribute indicates the number of triangle fan primitives. Required attribute.

```java
public final long getCount()
```

**Returns:** the count. The count attribute indicates the number of triangle fan primitives. Required attribute.

### getExtra() {#getextra}

Returns the extra.

```java
public final Extra[] getExtra()
```

**Returns:** the extra.

### getInput() {#getinput}

Returns the input. The input element may occur any number of times. This input is a local input with the offset and set attributes

```java
public final InputLocalOffset[] getInput()
```

**Returns:** the input. The input element may occur any number of times. This input is a local input with the offset and set attributes.

### getMaterial() {#getmaterial}

Returns the material. The material attribute declares a symbol for a material. This symbol is bound to a material at the time of instantiation. If the material attribute is not specified then the lighting and shading results are application defined. Optional attribute

```java
public final String getMaterial()
```

**Returns:** the material. The material attribute declares a symbol for a material. This symbol is bound to a material at the time of instantiation. If the material attribute is not specified then the lighting and shading results are application defined. Optional attribute.

### getName() {#getname}

Returns the name. The name attribute is the text string name of this element. Optional attribute.

```java
public final String getName()
```

**Returns:** the name. The name attribute is the text string name of this element. Optional attribute.

### getPrimitives() {#getprimitives}

Returns the primitives. The TRIFANS element may have any number of primitives elements.

```java
public final Primitives[] getPrimitives()
```

**Returns:** the primitives. The TRIFANS element may have any number of primitives elements.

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

Sets the count. The count attribute indicates the number of triangle fan primitives. Required attribute.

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

### setInput(InputLocalOffset[]) {#setinput}

Sets the input. The input element may occur any number of times. This input is a local input with the offset and set attributes

```java
public final void setInput(InputLocalOffset[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InputLocalOffset[] | The value to set. |

### setMaterial(String) {#setmaterial}

Sets the material. The material attribute declares a symbol for a material. This symbol is bound to a material at the time of instantiation. If the material attribute is not specified then the lighting and shading results are application defined. Optional attribute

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

### setPrimitives(Primitives[]) {#setprimitives}

Sets the primitives. The TRIFANS element may have any number of primitives elements.

```java
public final void setPrimitives(Primitives[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Primitives[] | The value to set. |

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

