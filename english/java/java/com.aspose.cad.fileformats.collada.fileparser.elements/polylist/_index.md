---
title: "Polylist Class"
linktitle: "Polylist"
articleTitle: "Polylist"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Polylist class. The POLYLIST. The POLYLIST element provides the information needed to bind vertex attr..."
type: docs
weight: 940
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/polylist/"
keywords: "Polylist, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Polylist class

The POLYLIST.
The POLYLIST element provides the information needed to bind vertex attributes together and then organize those vertices into individual polygons.
The polygons described in POLYLIST can contain arbitrary numbers of vertices.
Unlike the polygons element, the POLYLIST element cannot contain polygons with holes.

```java
public class Polylist extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Polylist](#constructor)() | Initializes a new instance of the Polylist class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() | Returns the count. The count attribute indicates the number of polygon primitives. Required attribute. |
| [getExtra](#getextra)() | Returns the extra. The extra element may appear any number of times. |
| [getInput](#getinput)() | Returns the input. The input element may occur any number of times. This input is a local input with the offset and set attributes. |
| [getMaterial](#getmaterial)() | Returns the material. |
| [getName](#getname)() | Returns the name. The name attribute is the text string name of this element. Optional attribute. |
| [getPrimitives](#getprimitives)() | Returns the primitives. The POLYLIST element may have zero or one primitives element. |
| [getVerticesCount](#getverticescount)() | Returns the vertices count. The vertices count element contains a list of integers describing the number of sides for each polygon described by the POLYLIST element. The vertices count element may occur once. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCount](#setcount)(long) | Sets the count. The count attribute indicates the number of polygon primitives. Required attribute. |
| [setExtra](#setextra)(Extra[]) | Sets the extra. The extra element may appear any number of times. |
| [setInput](#setinput)(InputLocalOffset[]) | Sets the input. The input element may occur any number of times. This input is a local input with the offset and set attributes. |
| [setMaterial](#setmaterial)(String) | Sets the material. |
| [setName](#setname)(String) | Sets the name. The name attribute is the text string name of this element. Optional attribute. |
| [setPrimitives](#setprimitives)(Primitives) | Sets the primitives. The POLYLIST element may have zero or one primitives element. |
| [setVerticesCount](#setverticescount)(String) | Sets the vertices count. The vertices count element contains a list of integers describing the number of sides for each polygon described by the POLYLIST element. The vertices count element may occur once. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Polylist() {#constructor}

Initializes a new instance of the Polylist class.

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

Returns the count. The count attribute indicates the number of polygon primitives. Required attribute.

```java
public final long getCount()
```

**Returns:** the count. The count attribute indicates the number of polygon primitives. Required attribute.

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

Returns the primitives. The POLYLIST element may have zero or one primitives element.

```java
public final Primitives getPrimitives()
```

**Returns:** the primitives. The POLYLIST element may have zero or one primitives element.

### getVerticesCount() {#getverticescount}

Returns the vertices count. The vertices count element contains a list of integers describing the number of sides for each polygon described by the POLYLIST element. The vertices count element may occur once.

```java
public final String getVerticesCount()
```

**Returns:** the vertices count. The vertices count element contains a list of integers describing the number of sides for each polygon described by the POLYLIST element. The vertices count element may occur once.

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

Sets the count. The count attribute indicates the number of polygon primitives. Required attribute.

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

Sets the primitives. The POLYLIST element may have zero or one primitives element.

```java
public final void setPrimitives(Primitives value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Primitives | The value to set. |

### setVerticesCount(String) {#setverticescount}

Sets the vertices count. The vertices count element contains a list of integers describing the number of sides for each polygon described by the POLYLIST element. The vertices count element may occur once.

```java
public final void setVerticesCount(String value)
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

