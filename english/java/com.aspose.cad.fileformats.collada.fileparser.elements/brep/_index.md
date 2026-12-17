---
title: "Brep Class"
linktitle: "Brep"
articleTitle: "Brep"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Brep class. The BREP. Describes a boundary representation (BREP) structure."
type: docs
weight: 100
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/brep/"
keywords: "Brep, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Brep class

The BREP.
Describes a boundary representation (BREP) structure.

```java
public class Brep extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Brep](#constructor)() | Initializes a new instance of the Brep class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getCurves](#getcurves)() | Returns the curves. The curves element holds all the curves that are needed for the BREP structure. Here are the curves that describes the kind of an edge, but here are also the curves that are needed to create a extrusion for a surface. This element is needed, if the edges element is present. |
| [getEdges](#getedges)() | Returns the edges. This element defines all the edges of the BREP structure. |
| [getExtra](#getextra)() | Returns the extra. |
| [getFaces](#getfaces)() | Returns the faces. This element defines all the faces of the BREP structure. |
| [getParametricCurves](#getparametriccurves)() | Returns the parametric curves. |
| [getShells](#getshells)() | Returns the shells. This element defines all the shells of the BREP structure. |
| [getSolids](#getsolids)() | Returns the solids. This element defines all the solids of the BREP structure. |
| [getSource](#getsource)() | Returns the source. The source elements define the access of the elements vertices, edges and faces to their geometric entities. At least one source element is needed for the vertices. If there are edges a second source element is needed for accessing the curves in the curve element by an IDREF_array. If there are faces the third source element is needed for accessing the surfaces in the surface element by an IDREF_array. |
| [getSurfaceCurves](#getsurfacecurves)() | Returns the surface curves. Contains all 2D curves used in this B-rep. This includes surfaces that describe the kind of the face. This element is required if the faces element is present. |
| [getSurfaces](#getsurfaces)() | Returns the surfaces. The surfaces element holds all the surfaces that are needed for the BREP structure. Here are the surfaces that describes the kind of a face. This element is needed, if the faces element is present. |
| [getVertices](#getvertices)() | Returns the vertices. This element defines all the vertices of an BREP structure. Vertices are the base topological entity for all BREP structures, so this element is ever needed. |
| [getWires](#getwires)() | Returns the wires. This element defines all the wires of the BREP structure. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCurves](#setcurves)(Curves) | Sets the curves. The curves element holds all the curves that are needed for the BREP structure. Here are the curves that describes the kind of an edge, but here are also the curves that are needed to create a extrusion for a surface. This element is needed, if the edges element is present. |
| [setEdges](#setedges)(Edges) | Sets the edges. This element defines all the edges of the BREP structure. |
| [setExtra](#setextra)(Extra[]) | Sets the extra. |
| [setFaces](#setfaces)(Faces) | Sets the faces. This element defines all the faces of the BREP structure. |
| [setParametricCurves](#setparametriccurves)(ParametricCurves) | Sets the parametric curves. |
| [setShells](#setshells)(Shells) | Sets the shells. This element defines all the shells of the BREP structure. |
| [setSolids](#setsolids)(Solids) | Sets the solids. This element defines all the solids of the BREP structure. |
| [setSource](#setsource)(Source[]) | Sets the source. The source elements define the access of the elements vertices, edges and faces to their geometric entities. At least one source element is needed for the vertices. If there are edges a second source element is needed for accessing the curves in the curve element by an IDREF_array. If there are faces the third source element is needed for accessing the surfaces in the surface element by an IDREF_array. |
| [setSurfaceCurves](#setsurfacecurves)(SurfaceCurves) | Sets the surface curves. Contains all 2D curves used in this B-rep. This includes surfaces that describe the kind of the face. This element is required if the faces element is present. |
| [setSurfaces](#setsurfaces)(Surfaces) | Sets the surfaces. The surfaces element holds all the surfaces that are needed for the BREP structure. Here are the surfaces that describes the kind of a face. This element is needed, if the faces element is present. |
| [setVertices](#setvertices)(Vertices) | Sets the vertices. This element defines all the vertices of an BREP structure. Vertices are the base topological entity for all BREP structures, so this element is ever needed. |
| [setWires](#setwires)(Wires) | Sets the wires. This element defines all the wires of the BREP structure. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Brep() {#constructor}

Initializes a new instance of the Brep class.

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

### getCurves() {#getcurves}

Returns the curves. The curves element holds all the curves that are needed for the BREP structure. Here are the curves that describes the kind of an edge, but here are also the curves that are needed to create a extrusion for a surface. This element is needed, if the edges element is present.

```java
public final Curves getCurves()
```

**Returns:** the curves. The curves element holds all the curves that are needed for the BREP structure. Here are the curves that describes the kind of an edge, but here are also the curves that are needed to create a extrusion for a surface. This element is needed, if the edges element is present.

### getEdges() {#getedges}

Returns the edges. This element defines all the edges of the BREP structure.

```java
public final Edges getEdges()
```

**Returns:** the edges. This element defines all the edges of the BREP structure.

### getExtra() {#getextra}

Returns the extra.

```java
public final Extra[] getExtra()
```

**Returns:** the extra.

### getFaces() {#getfaces}

Returns the faces. This element defines all the faces of the BREP structure.

```java
public final Faces getFaces()
```

**Returns:** the faces. This element defines all the faces of the BREP structure.

### getParametricCurves() {#getparametriccurves}

Returns the parametric curves.

```java
public final ParametricCurves getParametricCurves()
```

**Returns:** the parametric curves.

### getShells() {#getshells}

Returns the shells. This element defines all the shells of the BREP structure.

```java
public final Shells getShells()
```

**Returns:** the shells. This element defines all the shells of the BREP structure.

### getSolids() {#getsolids}

Returns the solids. This element defines all the solids of the BREP structure.

```java
public final Solids getSolids()
```

**Returns:** the solids. This element defines all the solids of the BREP structure.

### getSource() {#getsource}

Returns the source. The source elements define the access of the elements vertices, edges and faces to their geometric entities. At least one source element is needed for the vertices. If there are edges a second source element is needed for accessing the curves in the curve element by an IDREF_array. If there are faces the third source element is needed for accessing the surfaces in the surface element by an IDREF_array.

```java
public final Source[] getSource()
```

**Returns:** the source. The source elements define the access of the elements vertices, edges and faces to their geometric entities. At least one source element is needed for the vertices. If there are edges a second source element is needed for accessing the curves in the curve element by an IDREF_array. If there are faces the third source element is needed for accessing the surfaces in the surface element by an IDREF_array.

### getSurfaceCurves() {#getsurfacecurves}

Returns the surface curves. Contains all 2D curves used in this B-rep. This includes surfaces that describe the kind of the face. This element is required if the faces element is present.

```java
public final SurfaceCurves getSurfaceCurves()
```

**Returns:** the surface curves. Contains all 2D curves used in this B-rep. This includes surfaces that describe the kind of the face. This element is required if the faces element is present.

### getSurfaces() {#getsurfaces}

Returns the surfaces. The surfaces element holds all the surfaces that are needed for the BREP structure. Here are the surfaces that describes the kind of a face. This element is needed, if the faces element is present.

```java
public final Surfaces getSurfaces()
```

**Returns:** the surfaces. The surfaces element holds all the surfaces that are needed for the BREP structure. Here are the surfaces that describes the kind of a face. This element is needed, if the faces element is present.

### getVertices() {#getvertices}

Returns the vertices. This element defines all the vertices of an BREP structure. Vertices are the base topological entity for all BREP structures, so this element is ever needed.

```java
public final Vertices getVertices()
```

**Returns:** the vertices. This element defines all the vertices of an BREP structure. Vertices are the base topological entity for all BREP structures, so this element is ever needed.

### getWires() {#getwires}

Returns the wires. This element defines all the wires of the BREP structure.

```java
public final Wires getWires()
```

**Returns:** the wires. This element defines all the wires of the BREP structure.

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

### setCurves(Curves) {#setcurves}

Sets the curves. The curves element holds all the curves that are needed for the BREP structure. Here are the curves that describes the kind of an edge, but here are also the curves that are needed to create a extrusion for a surface. This element is needed, if the edges element is present.

```java
public final void setCurves(Curves value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Curves | The value to set. |

### setEdges(Edges) {#setedges}

Sets the edges. This element defines all the edges of the BREP structure.

```java
public final void setEdges(Edges value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Edges | The value to set. |

### setExtra(Extra[]) {#setextra}

Sets the extra.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | The value to set. |

### setFaces(Faces) {#setfaces}

Sets the faces. This element defines all the faces of the BREP structure.

```java
public final void setFaces(Faces value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Faces | The value to set. |

### setParametricCurves(ParametricCurves) {#setparametriccurves}

Sets the parametric curves.

```java
public final void setParametricCurves(ParametricCurves value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ParametricCurves | The value to set. |

### setShells(Shells) {#setshells}

Sets the shells. This element defines all the shells of the BREP structure.

```java
public final void setShells(Shells value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Shells | The value to set. |

### setSolids(Solids) {#setsolids}

Sets the solids. This element defines all the solids of the BREP structure.

```java
public final void setSolids(Solids value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Solids | The value to set. |

### setSource(Source[]) {#setsource}

Sets the source. The source elements define the access of the elements vertices, edges and faces to their geometric entities. At least one source element is needed for the vertices. If there are edges a second source element is needed for accessing the curves in the curve element by an IDREF_array. If there are faces the third source element is needed for accessing the surfaces in the surface element by an IDREF_array.

```java
public final void setSource(Source[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Source[] | The value to set. |

### setSurfaceCurves(SurfaceCurves) {#setsurfacecurves}

Sets the surface curves. Contains all 2D curves used in this B-rep. This includes surfaces that describe the kind of the face. This element is required if the faces element is present.

```java
public final void setSurfaceCurves(SurfaceCurves value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | SurfaceCurves | The value to set. |

### setSurfaces(Surfaces) {#setsurfaces}

Sets the surfaces. The surfaces element holds all the surfaces that are needed for the BREP structure. Here are the surfaces that describes the kind of a face. This element is needed, if the faces element is present.

```java
public final void setSurfaces(Surfaces value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Surfaces | The value to set. |

### setVertices(Vertices) {#setvertices}

Sets the vertices. This element defines all the vertices of an BREP structure. Vertices are the base topological entity for all BREP structures, so this element is ever needed.

```java
public final void setVertices(Vertices value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Vertices | The value to set. |

### setWires(Wires) {#setwires}

Sets the wires. This element defines all the wires of the BREP structure.

```java
public final void setWires(Wires value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Wires | The value to set. |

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

