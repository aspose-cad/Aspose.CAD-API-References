---
title: "StepTriangulatedSurfaceSet Class"
linktitle: "StepTriangulatedSurfaceSet"
articleTitle: "StepTriangulatedSurfaceSet"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stp.items.StepTriangulatedSurfaceSet class. TriangulatedSurfaceSet class for STP file."
type: docs
weight: 1070
url: "/java/com.aspose.cad.fileformats.stp.items/steptriangulatedsurfaceset/"
keywords: "StepTriangulatedSurfaceSet, com.aspose.cad.fileformats.stp.items, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StepTriangulatedSurfaceSet class

TriangulatedSurfaceSet class for STP file.

```java
public class StepTriangulatedSurfaceSet extends StepTessellatedItem
```

## Constructors

| Name | Description |
| --- | --- |
| [StepTriangulatedSurfaceSet](#constructor)() | Initializes a new instance of the StepTriangulatedSurfaceSet class. |
| [StepTriangulatedSurfaceSet](#constructor_1)(String, StepCoordinatesList, int, List&lt;Double[]&gt;, List&lt;Integer&gt;, List&lt;Integer[]&gt;) | Initializes a new instance of the StepTriangulatedSurfaceSet class. |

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
| [getTriangles](#gettriangles)() |  |
| [getUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getuid)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCoordinates](#setcoordinates)(StepCoordinatesList) |  |
| [setName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setname)(String) |  |
| [setNormals](#setnormals)(List&lt;Double[]&gt;) |  |
| [setPNIndex](#setpnindex)(List&lt;Integer&gt;) |  |
| [setPNMax](#setpnmax)(int) |  |
| [setTriangles](#settriangles)(List&lt;Integer[]&gt;) |  |
| [setUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setuid)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StepTriangulatedSurfaceSet() {#constructor}

Initializes a new instance of the StepTriangulatedSurfaceSet class.

### StepTriangulatedSurfaceSet(String, StepCoordinatesList, int, List&lt;Double[]&gt;, List&lt;Integer&gt;, List&lt;Integer[]&gt;) {#constructor_1}

Initializes a new instance of the StepTriangulatedSurfaceSet class.

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |
| coordinates | StepCoordinatesList |  |
| pNMax | int |  |
| normals | List<Double[]> |  |
| pNIndex | List<Integer> |  |
| triangles | List<Integer[]> |  |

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
public final List<Double[]> getNormals()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Double](https://docs.oracle.com/javase/8/docs/api/java/lang/Double.html)[]>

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

### getTriangles() {#gettriangles}

```java
public final List<Integer[]> getTriangles()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Integer](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html)[]>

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

### setNormals(List&lt;Double[]&gt;) {#setnormals}

```java
public final void setNormals(List<Double[]> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Double[]> |  |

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

### setTriangles(List&lt;Integer[]&gt;) {#settriangles}

```java
public final void setTriangles(List<Integer[]> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Integer[]> |  |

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

