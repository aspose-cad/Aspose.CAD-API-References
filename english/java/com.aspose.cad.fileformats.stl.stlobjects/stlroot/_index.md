---
title: "StlRoot Class"
linktitle: "StlRoot"
articleTitle: "StlRoot"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stl.stlobjects.StlRoot class. Represents root information for STL drawing. StlRoot contains data about vertices, materials, and sh..."
type: docs
weight: 50
url: "/java/com.aspose.cad.fileformats.stl.stlobjects/stlroot/"
keywords: "StlRoot, com.aspose.cad.fileformats.stl.stlobjects, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StlRoot class

Represents root information for STL drawing.
StlRoot contains data about vertices, materials, and shapes.
Each shape contains information about set of faces with corresponding material, vertex and normal indices.

```java
public class StlRoot
```

## Constructors

| Name | Description |
| --- | --- |
| [StlRoot](#constructor)() | Initializes a new instance of the class. |

## Methods

| Name | Description |
| --- | --- |
| [addVertex](#addvertex)(VertexDataUnit) | Add vertex. |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getShapes](#getshapes)() | Returns the shapes. |
| [getVertices](#getvertices)() | Returns the vertices. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setShapes](#setshapes)(List&lt;StlShape&gt;) | Sets the shapes. |
| [setVertices](#setvertices)(Dictionary&lt;Integer,VertexDataUnit&gt;) | Sets the vertices. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StlRoot() {#constructor}

Initializes a new instance of the class.

### addVertex(VertexDataUnit) {#addvertex}

Add vertex.

```java
public final int addVertex(VertexDataUnit stlVertex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stlVertex | VertexDataUnit | The vertex. |

**Returns:** The index of added vertex in collection.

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

### getShapes() {#getshapes}

Returns the shapes.

The shapes.

```java
public final List<StlShape> getShapes()
```

**Returns:** the shapes.

### getVertices() {#getvertices}

Returns the vertices.

The vertices.

```java
public final com.aspose.ms.System.Collections.Generic.Dictionary<Integer,VertexDataUnit> getVertices()
```

**Returns:** the vertices.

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

### setShapes(List&lt;StlShape&gt;) {#setshapes}

Sets the shapes.

The shapes.

```java
public final void setShapes(List<StlShape> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<StlShape> | the shapes. |

### setVertices(Dictionary&lt;Integer,VertexDataUnit&gt;) {#setvertices}

Sets the vertices.

The vertices.

```java
public final void setVertices(com.aspose.ms.System.Collections.Generic.Dictionary<Integer,VertexDataUnit> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Dictionary<Integer,VertexDataUnit> | the vertices. |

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

* namespace [com.aspose.cad.fileformats.stl.stlobjects](../../com.aspose.cad.fileformats.stl.stlobjects/)
* assembly [Aspose.CAD](../../)

