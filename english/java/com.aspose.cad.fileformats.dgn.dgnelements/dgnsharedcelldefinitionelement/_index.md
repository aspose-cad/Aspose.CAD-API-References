---
title: "DgnSharedCellDefinitionElement Class"
linktitle: "DgnSharedCellDefinitionElement"
articleTitle: "DgnSharedCellDefinitionElement"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.dgnelements.DgnSharedCellDefinitionElement class. Represents shared cell definition element"
type: docs
weight: 230
url: "/java/com.aspose.cad.fileformats.dgn.dgnelements/dgnsharedcelldefinitionelement/"
keywords: "DgnSharedCellDefinitionElement, com.aspose.cad.fileformats.dgn.dgnelements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DgnSharedCellDefinitionElement class

Represents shared cell definition element

```java
public class DgnSharedCellDefinitionElement extends DgnElementBase implements ICompositeDgnElement
```

## Methods

| Name | Description |
| --- | --- |
| [addChild](#addchild)(DgnElementBase) | Adds element as a child |
| [equals](#equals)(Object) |  |
| [getChilds](#getchilds)() | Returns childs of the composite element |
| [getClass](#getclass)() |  |
| [getId](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getMetadata](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getmetadata)() | Returns element metadata |
| [getName](#getname)() | Returns the name. |
| [getTotallength](#gettotallength)() | Returns cell total length |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### addChild(DgnElementBase) {#addchild}

Adds element as a child

```java
public final void addChild(DgnElementBase child)
```

| Parameter | Type | Description |
| --- | --- | --- |
| child | DgnElementBase | element to add as a child |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getChilds() {#getchilds}

Returns childs of the composite element

```java
public final List<IDrawingEntity> getChilds()
```

**Returns:** childs of the composite element.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getName() {#getname}

Returns the name.

```java
public final String getName()
```

**Returns:** The name.

### getTotallength() {#gettotallength}

Returns cell total length

```java
public final int getTotallength()
```

**Returns:** cell total length.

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
* interface [ICompositeDgnElement](../icompositedgnelement/)
* namespace [com.aspose.cad.fileformats.dgn.dgnelements](../../com.aspose.cad.fileformats.dgn.dgnelements/)
* assembly [Aspose.CAD](../../)

