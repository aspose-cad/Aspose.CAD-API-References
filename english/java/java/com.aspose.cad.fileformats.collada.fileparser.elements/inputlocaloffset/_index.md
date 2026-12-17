---
title: "InputLocalOffset Class"
linktitle: "InputLocalOffset"
articleTitle: "InputLocalOffset"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.InputLocalOffset class. The input local offset. The input_local_offset_type element is used to represe..."
type: docs
weight: 560
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/inputlocaloffset/"
keywords: "InputLocalOffset, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## InputLocalOffset class

The input local offset.
The input_local_offset_type element is used to represent indexed inputs that can only reference resources declared in the same document.

```java
public class InputLocalOffset extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [InputLocalOffset](#constructor)() | Initializes a new instance of the InputLocalOffset class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getOffset](#getoffset)() | Returns the offset. The offset attribute represents the offset into the list of indices. If two input elements share the same offset, they will be indexed the same. This works as a simple form of compression for the list of indices as well as defining the order the inputs should be used in. Required attribute. |
| [getSemantic](#getsemantic)() | Returns the semantic. The semantic attribute is the user-defined meaning of the input connection. Required attribute. |
| [getSetSpecified](#getsetspecified)() | Returns a value indicating whether set specified. |
| [getSingleSet](#getsingleset)() | Returns the single set. The set attribute indicates which inputs should be grouped together as a single set. This is helpful when multiple inputs share the same semantics. |
| [getSource](#getsource)() | Returns the source. The source attribute indicates the location of the data source. Required attribute. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setOffset](#setoffset)(long) | Sets the offset. The offset attribute represents the offset into the list of indices. If two input elements share the same offset, they will be indexed the same. This works as a simple form of compression for the list of indices as well as defining the order the inputs should be used in. Required attribute. |
| [setSemantic](#setsemantic)(String) | Sets the semantic. The semantic attribute is the user-defined meaning of the input connection. Required attribute. |
| [setSetSpecified](#setsetspecified)(boolean) | Sets a value indicating whether set specified. |
| [setSingleSet](#setsingleset)(long) | Sets the single set. The set attribute indicates which inputs should be grouped together as a single set. This is helpful when multiple inputs share the same semantics. |
| [setSource](#setsource)(String) | Sets the source. The source attribute indicates the location of the data source. Required attribute. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### InputLocalOffset() {#constructor}

Initializes a new instance of the InputLocalOffset class.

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

### getOffset() {#getoffset}

Returns the offset. The offset attribute represents the offset into the list of indices. If two input elements share the same offset, they will be indexed the same. This works as a simple form of compression for the list of indices as well as defining the order the inputs should be used in. Required attribute.

```java
public final long getOffset()
```

**Returns:** the offset. The offset attribute represents the offset into the list of indices. If two input elements share the same offset, they will be indexed the same. This works as a simple form of compression for the list of indices as well as defining the order the inputs should be used in. Required attribute.

### getSemantic() {#getsemantic}

Returns the semantic. The semantic attribute is the user-defined meaning of the input connection. Required attribute.

```java
public final String getSemantic()
```

**Returns:** the semantic. The semantic attribute is the user-defined meaning of the input connection. Required attribute.

### getSetSpecified() {#getsetspecified}

Returns a value indicating whether set specified.

```java
public final boolean getSetSpecified()
```

**Returns:** a value indicating whether set specified.

### getSingleSet() {#getsingleset}

Returns the single set. The set attribute indicates which inputs should be grouped together as a single set. This is helpful when multiple inputs share the same semantics.

```java
public final long getSingleSet()
```

**Returns:** the single set. The set attribute indicates which inputs should be grouped together as a single set. This is helpful when multiple inputs share the same semantics.

### getSource() {#getsource}

Returns the source. The source attribute indicates the location of the data source. Required attribute.

```java
public final String getSource()
```

**Returns:** the source. The source attribute indicates the location of the data source. Required attribute.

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

### setOffset(long) {#setoffset}

Sets the offset. The offset attribute represents the offset into the list of indices. If two input elements share the same offset, they will be indexed the same. This works as a simple form of compression for the list of indices as well as defining the order the inputs should be used in. Required attribute.

```java
public final void setOffset(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | the offset. The offset attribute represents the offset into the list of indices. If two input elements share the same offset, they will be indexed the same. This works as a simple form of compression for the list of indices as well as defining the order the inputs should be used in. Required attribute. |

### setSemantic(String) {#setsemantic}

Sets the semantic. The semantic attribute is the user-defined meaning of the input connection. Required attribute.

```java
public final void setSemantic(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the semantic. The semantic attribute is the user-defined meaning of the input connection. Required attribute. |

### setSetSpecified(boolean) {#setsetspecified}

Sets a value indicating whether set specified.

```java
public final void setSetSpecified(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setSingleSet(long) {#setsingleset}

Sets the single set. The set attribute indicates which inputs should be grouped together as a single set. This is helpful when multiple inputs share the same semantics.

```java
public final void setSingleSet(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | the single set. The set attribute indicates which inputs should be grouped together as a single set. This is helpful when multiple inputs share the same semantics. |

### setSource(String) {#setsource}

Sets the source. The source attribute indicates the location of the data source. Required attribute.

```java
public final void setSource(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the source. The source attribute indicates the location of the data source. Required attribute. |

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

