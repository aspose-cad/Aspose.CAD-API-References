---
title: "StepSurfaceCurve Class"
linktitle: "StepSurfaceCurve"
articleTitle: "StepSurfaceCurve"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.stp.items.StepSurfaceCurve class. SurfaceCurve class for STP file."
type: docs
weight: 890
url: "/java/com.aspose.cad.fileformats.stp.items/stepsurfacecurve/"
keywords: "StepSurfaceCurve, com.aspose.cad.fileformats.stp.items, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StepSurfaceCurve class

SurfaceCurve class for STP file.

```java
public class StepSurfaceCurve extends StepCurve
```

## Constructors

| Name | Description |
| --- | --- |
| [StepSurfaceCurve](#constructor)(String, StepCurve, List&lt;StepGeometricRepresentationItem&gt;, StepPreferredSurfaceCurveRepresentation) | Initializes a new instance of the StepSurfaceCurve class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [equals](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#equals)(StepRepresentationItem) |  |
| [getArea](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getarea)() | Returns the area of the entity. |
| [getAssociatedGeometry](#getassociatedgeometry)() |  |
| [getChilds](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getCurve](#getcurve)() |  |
| [getId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getItemType](#getitemtype)() |  |
| [getLength](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getlength)() | Returns the length of the entity. |
| [getMasterRepresentation](#getmasterrepresentation)() |  |
| [getName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getname)() |  |
| [getUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#getuid)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAssociatedGeometry](#setassociatedgeometry)(List&lt;StepGeometricRepresentationItem&gt;) |  |
| [setMasterRepresentation](#setmasterrepresentation)(StepPreferredSurfaceCurveRepresentation) |  |
| [setName](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setname)(String) |  |
| [setUId](../../com.aspose.cad.fileformats.stp.items/steprepresentationitem/#setuid)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StepSurfaceCurve(String, StepCurve, List&lt;StepGeometricRepresentationItem&gt;, StepPreferredSurfaceCurveRepresentation) {#constructor}

Initializes a new instance of the StepSurfaceCurve class.

| Parameter | Type | Description |
| --- | --- | --- |
| name | String |  |
| curve | StepCurve |  |
| associatedGeometry | List<StepGeometricRepresentationItem> |  |
| masterRepresentation | StepPreferredSurfaceCurveRepresentation |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAssociatedGeometry() {#getassociatedgeometry}

```java
public final List<StepGeometricRepresentationItem> getAssociatedGeometry()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[StepGeometricRepresentationItem](../../../com.aspose.cad.fileformats.stp.items/stepgeometricrepresentationitem/)>

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCurve() {#getcurve}

```java
public final StepCurve getCurve()
```

**Returns:** [StepCurve](../../../com.aspose.cad.fileformats.stp.items/stepcurve/)

### getItemType() {#getitemtype}

```java
public StepItemType getItemType()
```

**Returns:** [StepItemType](../../../com.aspose.cad.fileformats.stp.items/stepitemtype/)

### getMasterRepresentation() {#getmasterrepresentation}

```java
public final StepPreferredSurfaceCurveRepresentation getMasterRepresentation()
```

**Returns:** [StepPreferredSurfaceCurveRepresentation](../../../com.aspose.cad.fileformats.stp.items/steppreferredsurfacecurverepresentation/)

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

### setAssociatedGeometry(List&lt;StepGeometricRepresentationItem&gt;) {#setassociatedgeometry}

```java
public final void setAssociatedGeometry(List<StepGeometricRepresentationItem> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<StepGeometricRepresentationItem> |  |

### setMasterRepresentation(StepPreferredSurfaceCurveRepresentation) {#setmasterrepresentation}

```java
public final void setMasterRepresentation(StepPreferredSurfaceCurveRepresentation value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StepPreferredSurfaceCurveRepresentation |  |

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

* class [StepCurve](../stepcurve/)
* namespace [com.aspose.cad.fileformats.stp.items](../../com.aspose.cad.fileformats.stp.items/)
* assembly [Aspose.CAD](../../)

