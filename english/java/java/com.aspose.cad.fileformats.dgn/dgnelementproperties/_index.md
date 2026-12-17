---
title: "DgnElementProperties Class"
linktitle: "DgnElementProperties"
articleTitle: "DgnElementProperties"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.DgnElementProperties class. Represents element properties"
type: docs
weight: 60
url: "/java/com.aspose.cad.fileformats.dgn/dgnelementproperties/"
keywords: "DgnElementProperties, com.aspose.cad.fileformats.dgn, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DgnElementProperties class

Represents element properties

```java
public class DgnElementProperties
```

## Constructors

| Name | Description |
| --- | --- |
| [DgnElementProperties](#constructor)(int, byte[]) | Initializes a new instance of the `DgnElementProperties` class |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAttribute](#getattribute)() | Returns the Attribute data of a file element |
| [getClass](#getclass)() |  |
| [getClassElement](#getclasselement)() | Returns class element |
| [getOrientation](#getorientation)() | Returns element orientation |
| [hashCode](#hashcode)() |  |
| [isAttributeDataPresent](#isattributedatapresent)() | Returns a value indicating whether element has attribute data present |
| [isLocked](#islocked)() | Returns a value indicating whether element is locked |
| [isModified](#ismodified)() | Returns a value indicating whether element is modified |
| [isNew](#isnew)() | Returns a value indicating whether element is new |
| [isPlanar](#isplanar)() | Returns a value indicating whether element is planar |
| [isSnapable](#issnapable)() | Returns a value indicating whether element could be snapped |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAttribute](#setattribute)(byte[]) | Sets the Attribute data of a file element |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DgnElementProperties(int, byte[]) {#constructor}

Initializes a new instance of the `DgnElementProperties` class

| Parameter | Type | Description |
| --- | --- | --- |
| rawData | int | raw data of property context |
| data | byte[] |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAttribute() {#getattribute}

Returns the Attribute data of a file element

```java
public byte[] getAttribute()
```

**Returns:** the Attribute data of a file element.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getClassElement() {#getclasselement}

Returns class element

```java
public short getClassElement()
```

**Returns:** class element.

### getOrientation() {#getorientation}

Returns element orientation

```java
public DgnElementOrientation getOrientation()
```

**Returns:** element orientation.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isAttributeDataPresent() {#isattributedatapresent}

Returns a value indicating whether element has attribute data present

```java
public boolean isAttributeDataPresent()
```

**Returns:** a value indicating whether element has attribute data present.

### isLocked() {#islocked}

Returns a value indicating whether element is locked

```java
public boolean isLocked()
```

**Returns:** a value indicating whether element is locked.

### isModified() {#ismodified}

Returns a value indicating whether element is modified

```java
public boolean isModified()
```

**Returns:** a value indicating whether element is modified.

### isNew() {#isnew}

Returns a value indicating whether element is new

```java
public boolean isNew()
```

**Returns:** a value indicating whether element is new.

### isPlanar() {#isplanar}

Returns a value indicating whether element is planar

```java
public boolean isPlanar()
```

**Returns:** a value indicating whether element is planar.

### isSnapable() {#issnapable}

Returns a value indicating whether element could be snapped

```java
public boolean isSnapable()
```

**Returns:** a value indicating whether element could be snapped.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setAttribute(byte[]) {#setattribute}

Sets the Attribute data of a file element

```java
public void setAttribute(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | the Attribute data of a file element. |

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

* namespace [com.aspose.cad.fileformats.dgn](../../com.aspose.cad.fileformats.dgn/)
* assembly [Aspose.CAD](../../)

