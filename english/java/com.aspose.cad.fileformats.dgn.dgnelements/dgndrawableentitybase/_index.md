---
title: "DgnDrawableEntityBase Class"
linktitle: "DgnDrawableEntityBase"
articleTitle: "DgnDrawableEntityBase"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.dgnelements.DgnDrawableEntityBase class. Represents base class for drawing Dgn elements"
type: docs
weight: 130
url: "/java/com.aspose.cad.fileformats.dgn.dgnelements/dgndrawableentitybase/"
keywords: "DgnDrawableEntityBase, com.aspose.cad.fileformats.dgn.dgnelements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DgnDrawableEntityBase class

Represents base class for drawing Dgn elements

```java
public abstract class DgnDrawableEntityBase extends DgnElementBase
```

## Constructors

| Name | Description |
| --- | --- |
| [DgnDrawableEntityBase](#constructor)() | Initializes a new instance of the DgnDrawableEntityBase class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getId](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| abstract [getMaxPoint](#getmaxpoint)() | Returns the max point of object. |
| [getMetadata](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getmetadata)() | Returns element metadata |
| abstract [getMinPoint](#getminpoint)() | Returns the min point of object. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DgnDrawableEntityBase() {#constructor}

Initializes a new instance of the DgnDrawableEntityBase class.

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

### getMaxPoint() {#getmaxpoint}

Returns the max point of object.

```java
public abstract Cad3DPoint getMaxPoint()
```

**Returns:** Max point of object.

### getMinPoint() {#getminpoint}

Returns the min point of object.

```java
public abstract Cad3DPoint getMinPoint()
```

**Returns:** Min point of object.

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

* class [DgnElementBase](../dgnelementbase/)
* namespace [com.aspose.cad.fileformats.dgn.dgnelements](../../com.aspose.cad.fileformats.dgn.dgnelements/)
* assembly [Aspose.CAD](../../)

