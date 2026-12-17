---
title: "ConvexMesh Class"
linktitle: "ConvexMesh"
articleTitle: "ConvexMesh"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.ConvexMesh class. The convex mesh. The definition of the convex_mesh element is identical to the mesh ..."
type: docs
weight: 220
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/convexmesh/"
keywords: "ConvexMesh, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ConvexMesh class

The convex mesh.
The definition of the convex_mesh element is identical to the mesh element with the exception
that instead of a complete description(source, vertices, polygons etc.), it may simply point to another geometry to derive its shape.
The latter case means that the convex hull of that geometry should be computed and is indicated by the optional "convex_hull_of" attribute.

```java
public class ConvexMesh extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [ConvexMesh](#constructor)() | Initializes a new instance of the ConvexMesh class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getConvexHullOf](#getconvexhullof)() | Returns the convex hull of. |
| [getExtra](#getextra)() | Returns the extra. |
| [getItems](#getitems)() | Returns the items. |
| [getSource](#getsource)() | Returns the source. |
| [getVertices](#getvertices)() | Returns the vertices. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setConvexHullOf](#setconvexhullof)(String) | Sets the convex hull of. |
| [setExtra](#setextra)(Extra[]) | Sets the extra. |
| [setItems](#setitems)(Object[]) | Sets the items. |
| [setSource](#setsource)(Source[]) | Sets the source. |
| [setVertices](#setvertices)(Vertices) | Sets the vertices. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### ConvexMesh() {#constructor}

Initializes a new instance of the ConvexMesh class.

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

### getConvexHullOf() {#getconvexhullof}

Returns the convex hull of.

```java
public final String getConvexHullOf()
```

**Returns:** the convex hull of.

### getExtra() {#getextra}

Returns the extra.

```java
public final Extra[] getExtra()
```

**Returns:** the extra.

### getItems() {#getitems}

Returns the items.

```java
public final Object[] getItems()
```

**Returns:** the items.

### getSource() {#getsource}

Returns the source.

```java
public final Source[] getSource()
```

**Returns:** the source.

### getVertices() {#getvertices}

Returns the vertices.

```java
public final Vertices getVertices()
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

### setConvexHullOf(String) {#setconvexhullof}

Sets the convex hull of.

```java
public final void setConvexHullOf(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setExtra(Extra[]) {#setextra}

Sets the extra.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | The value to set. |

### setItems(Object[]) {#setitems}

Sets the items.

```java
public final void setItems(Object[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object[] | The value to set. |

### setSource(Source[]) {#setsource}

Sets the source.

```java
public final void setSource(Source[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Source[] | The value to set. |

### setVertices(Vertices) {#setvertices}

Sets the vertices.

```java
public final void setVertices(Vertices value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vertices | The value to set. |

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

