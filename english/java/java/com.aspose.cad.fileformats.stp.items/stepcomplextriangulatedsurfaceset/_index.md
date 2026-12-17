---
title: "StepComplexTriangulatedSurfaceSet Class"
linktitle: "StepComplexTriangulatedSurfaceSet"
articleTitle: "StepComplexTriangulatedSurfaceSet"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stp.items.StepComplexTriangulatedSurfaceSet class. ComplexTriangulatedSurfaceSet class for STP file. Class represents complex tess..."
type: docs
weight: 230
url: "/java/com.aspose.cad.fileformats.stp.items/stepcomplextriangulatedsurfaceset/"
keywords: "StepComplexTriangulatedSurfaceSet, com.aspose.cad.fileformats.stp.items, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StepComplexTriangulatedSurfaceSet class

ComplexTriangulatedSurfaceSet class for STP file.
Class represents complex tessellated surface set.
A tessellated geometry can be defined either by a TRIANGULATED_FACE or by
a COMPLEX_TRIANGULATED_FACE. These entities are similar to the entities
TRIANGULATED_SURFACE_SET and COMPLEX_TRIANGULATED_SURFACE_SET.
The only difference between a tessellated face and a tessellated surface set
is that the tesselated face has an additional attribute GeometricLink.
This optional attribute can be used for preserving the exact definition of
the underlying exact geometry.

```java
public class StepComplexTriangulatedSurfaceSet extends StepTessellatedItem
```

## Constructors

| Name | Description |
| --- | --- |
| [StepComplexTriangulatedSurfaceSet](#constructor)(String, StepCoordinatesList, int, List&lt;double[]&gt;, List&lt;Integer&gt;, List&lt;int[]&gt;, List&lt;int[]&gt;) | Initializes a new instance of the StepComplexTriangulatedSurfaceSet class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [equals](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#equals)(StepRepresentationItem) |  |
| [getArea](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getarea)() | Returns the area of the entity. |
| [getChilds](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getCoordinates](#getcoordinates)() |  |
| [getId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getItemType](#getitemtype)() |  |
| [getLength](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getlength)() | Returns the length of the entity. |
| [getName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getname)() |  |
| [getNormals](#getnormals)() |  |
| [getPNIndex](#getpnindex)() |  |
| [getPNMax](#getpnmax)() |  |
| [getTriangleFans](#gettrianglefans)() |  |
| [getTriangleStrips](#gettrianglestrips)() |  |
| [getUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getuid)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCoordinates](#setcoordinates)(StepCoordinatesList) |  |
| [setName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setname)(String) |  |
| [setNormals](#setnormals)(List&lt;double[]&gt;) |  |
| [setPNIndex](#setpnindex)(List&lt;Integer&gt;) |  |
| [setPNMax](#setpnmax)(int) |  |
| [setTriangleFans](#settrianglefans)(List&lt;int[]&gt;) |  |
| [setTriangleStrips](#settrianglestrips)(List&lt;int[]&gt;) |  |
| [setUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setuid)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StepComplexTriangulatedSurfaceSet(String, StepCoordinatesList, int, List&lt;double[]&gt;, List&lt;Integer&gt;, List&lt;int[]&gt;, List&lt;int[]&gt;) {#constructor}

Initializes a new instance of the StepComplexTriangulatedSurfaceSet class.

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |
| coordinates | StepCoordinatesList |  |
| pNMax | int |  |
| normals | List<double[]> |  |
| pNIndex | List<Integer> |  |
| triangleStrips | List<int[]> |  |
| triangleFans | List<int[]> |  |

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

### getCoordinates() {#getcoordinates}

```java
public final StepCoordinatesList getCoordinates()
```

**Returns:** [StepCoordinatesList](../../../com.aspose.cad.fileformats.stp.items/stepcoordinateslist/)

### getItemType() {#getitemtype}

```java
public StepItemType getItemType()
```

**Returns:** [StepItemType](../../../com.aspose.cad.fileformats.stp.items/stepitemtype/)

### getNormals() {#getnormals}

```java
public final List<double[]> getNormals()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<double[]>

### getPNIndex() {#getpnindex}

```java
public final List<Integer> getPNIndex()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Integer](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html)>

### getPNMax() {#getpnmax}

```java
public final int getPNMax()
```

**Returns:** int

### getTriangleFans() {#gettrianglefans}

```java
public final List<int[]> getTriangleFans()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<int[]>

### getTriangleStrips() {#gettrianglestrips}

```java
public final List<int[]> getTriangleStrips()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<int[]>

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

### setCoordinates(StepCoordinatesList) {#setcoordinates}

```java
public final void setCoordinates(StepCoordinatesList value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StepCoordinatesList |  |

### setNormals(List&lt;double[]&gt;) {#setnormals}

```java
public final void setNormals(List<double[]> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<double[]> |  |

### setPNIndex(List&lt;Integer&gt;) {#setpnindex}

```java
public final void setPNIndex(List<Integer> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Integer> |  |

### setPNMax(int) {#setpnmax}

```java
public final void setPNMax(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setTriangleFans(List&lt;int[]&gt;) {#settrianglefans}

```java
public final void setTriangleFans(List<int[]> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<int[]> |  |

### setTriangleStrips(List&lt;int[]&gt;) {#settrianglestrips}

```java
public final void setTriangleStrips(List<int[]> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<int[]> |  |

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

* class [StepTessellatedItem](../steptessellateditem/)
* namespace [com.aspose.cad.fileformats.stp.items](../../com.aspose.cad.fileformats.stp.items/)
* assembly [Aspose.CAD](../../)

