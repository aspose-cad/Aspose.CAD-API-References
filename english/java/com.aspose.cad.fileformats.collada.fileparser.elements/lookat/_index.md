---
title: "Lookat Class"
linktitle: "Lookat"
articleTitle: "Lookat"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Lookat class. The look at. The look at element contains a position and orientation transformation suit..."
type: docs
weight: 790
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/lookat/"
keywords: "Lookat, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Lookat class

The look at.
The look at element contains a position and orientation transformation suitable for aiming a camera.
The look at element contains three mathematical vectors within it that describe:
1. The position of the object;
2. The position of the interest point;
3. The direction that points up.

```java
public class Lookat extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Lookat](#constructor)() | Initializes a new instance of the Lookat class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getSid](#getsid)() | Returns the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute. |
| [getText](#gettext)() | Returns the look at value as text float3x3. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setSid](#setsid)(String) | Sets the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute. |
| [setText](#settext)(String) | Sets the look at value as text float3x3. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Lookat() {#constructor}

Initializes a new instance of the Lookat class.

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

### getSid() {#getsid}

Returns the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute.

```java
public final String getSid()
```

**Returns:** the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute.

### getText() {#gettext}

Returns the look at value as text float3x3.

```java
public final String getText()
```

**Returns:** the look at value as text float3x3.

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

### setSid(String) {#setsid}

Sets the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute.

```java
public final void setSid(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the sid. The sid attribute is a text string value containing the sub-identifier of this element. This value must be unique within the scope of the parent element.Optional attribute. |

### setText(String) {#settext}

Sets the look at value as text float3x3.

```java
public final void setText(String value)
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

