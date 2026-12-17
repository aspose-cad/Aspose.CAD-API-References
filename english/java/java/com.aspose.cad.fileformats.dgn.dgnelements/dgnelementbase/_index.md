---
title: "DgnElementBase Class"
linktitle: "DgnElementBase"
articleTitle: "DgnElementBase"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.dgnelements.DgnElementBase class. Represents base class for all elements"
type: docs
weight: 150
url: "/java/com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/"
keywords: "DgnElementBase, com.aspose.cad.fileformats.dgn.dgnelements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DgnElementBase class

Represents base class for all elements

```java
public abstract class DgnElementBase implements IDrawingEntity
```

## Constructors

| Name | Description |
| --- | --- |
| [DgnElementBase](#constructor)() | Initializes a new instance of the DgnElementBase class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getId](#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getMetadata](#getmetadata)() | Returns element metadata |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DgnElementBase() {#constructor}

Initializes a new instance of the DgnElementBase class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getChilds() {#getchilds}

Gets the collection of a nested entities.

```java
public List<IDrawingEntity> getChilds()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[IDrawingEntity](../../../com.aspose.cad/idrawingentity/)>

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getId() {#getid}

Gets the unique identifier of an object inside a drawing.

```java
public String getId()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getMetadata() {#getmetadata}

Returns element metadata

```java
public final DgnElementMetadata getMetadata()
```

**Returns:** element metadata.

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

* interface [IDrawingEntity](../../com.aspose.cad/idrawingentity/)
* namespace [com.aspose.cad.fileformats.dgn.dgnelements](../../com.aspose.cad.fileformats.dgn.dgnelements/)
* assembly [Aspose.CAD](../../)

