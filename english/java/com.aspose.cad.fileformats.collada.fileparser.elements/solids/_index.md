---
title: "Solids Class"
linktitle: "Solids"
articleTitle: "Solids"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Solids class. The solids. This element defines all the solids used in the BREP structure"
type: docs
weight: 1070
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/solids/"
keywords: "Solids, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Solids class

The solids.
This element defines all the solids used in the BREP structure

```java
public class Solids extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Solids](#constructor)() | Initializes a new instance of the Solids class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getCount](#getcount)() | Returns the count. The number of solids. Required. |
| [getExtra](#getextra)() | Returns the extra. |
| [getId](#getid)() | Returns the id. A text string containing the unique identifier of this element. This value must be unique within the instance document. Required. |
| [getInput](#getinput)() | Returns the input. One input elements is needed to define a solid by its shells. The second is need for the orientation of the shells. |
| [getName](#getname)() | Returns the name. The text string name of the element. Optional. |
| [getPrimitives](#getprimitives)() | Returns the primitives. The indices of the shells for each solid. |
| [getShellCount](#getshellcount)() | Returns the shell count. Contains a list of integers describing the number of shells for each solid. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCount](#setcount)(long) | Sets the count. The number of solids. Required. |
| [setExtra](#setextra)(Extra[]) | Sets the extra. |
| [setId](#setid)(String) | Sets the id. A text string containing the unique identifier of this element. This value must be unique within the instance document. Required. |
| [setInput](#setinput)(InputLocalOffset[]) | Sets the input. One input elements is needed to define a solid by its shells. The second is need for the orientation of the shells. |
| [setName](#setname)(String) | Sets the name. The text string name of the element. Optional. |
| [setPrimitives](#setprimitives)(Primitives) | Sets the primitives. The indices of the shells for each solid. |
| [setShellCount](#setshellcount)(String) | Sets the shell count. Contains a list of integers describing the number of shells for each solid. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Solids() {#constructor}

Initializes a new instance of the Solids class.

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

Returns the count. The number of solids. Required.

```java
public final long getCount()
```

**Returns:** the count. The number of solids. Required.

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

Returns the input. One input elements is needed to define a solid by its shells. The second is need for the orientation of the shells.

```java
public final InputLocalOffset[] getInput()
```

**Returns:** the input. One input elements is needed to define a solid by its shells. The second is need for the orientation of the shells.

### getName() {#getname}

Returns the name. The text string name of the element. Optional.

```java
public final String getName()
```

**Returns:** the name. The text string name of the element. Optional.

### getPrimitives() {#getprimitives}

Returns the primitives. The indices of the shells for each solid.

```java
public final Primitives getPrimitives()
```

**Returns:** the primitives. The indices of the shells for each solid.

### getShellCount() {#getshellcount}

Returns the shell count. Contains a list of integers describing the number of shells for each solid.

```java
public final String getShellCount()
```

**Returns:** the shell count. Contains a list of integers describing the number of shells for each solid.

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

Sets the count. The number of solids. Required.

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

Sets the input. One input elements is needed to define a solid by its shells. The second is need for the orientation of the shells.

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

Sets the primitives. The indices of the shells for each solid.

```java
public final void setPrimitives(Primitives value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Primitives | The value to set. |

### setShellCount(String) {#setshellcount}

Sets the shell count. Contains a list of integers describing the number of shells for each solid.

```java
public final void setShellCount(String value)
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

