---
title: "DgnBSplineCurveElement Class"
linktitle: "DgnBSplineCurveElement"
articleTitle: "DgnBSplineCurveElement"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.dgnelements.DgnBSplineCurveElement class. B-spline curve element"
type: docs
weight: 50
url: "/java/com.aspose.cad.fileformats.dgn.dgnelements/dgnbsplinecurveelement/"
keywords: "DgnBSplineCurveElement, com.aspose.cad.fileformats.dgn.dgnelements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DgnBSplineCurveElement class

B-spline curve element

```java
public class DgnBSplineCurveElement extends DgnDrawableEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [DgnBSplineCurveElement](#constructor)(byte[]) | Initializes a new instance of the `DgnBSplineCurveElement` class from raw data |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChilds](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getCurveType](#getcurvetype)() | Returns curve type |
| [getId](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getKnotElement](#getknotelement)() | Returns KNOT element |
| [getMaxPoint](#getmaxpoint)() | Returns the max point of object. |
| [getMetadata](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getmetadata)() | Returns element metadata |
| [getMinPoint](#getminpoint)() | Returns the min point of object. |
| [getOrder](#getorder)() | Returns B-spline order: 2-15 |
| [getPoleElement](#getpoleelement)() | Returns pole element |
| [hashCode](#hashcode)() |  |
| [isClosed](#isclosed)() | Returns a value indicating whether B-spline is closed |
| [isRational](#isrational)() | Returns a value indicating whether B-spline is rational |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setKnotElement](#setknotelement)(DgnSplineKnotElement) | Sets KNOT element |
| [setPoleElement](#setpoleelement)(DgnSplinePoleElement) | Sets pole element |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DgnBSplineCurveElement(byte[]) {#constructor}

Initializes a new instance of the `DgnBSplineCurveElement` class from raw data

Initializes a new instance of the `DgnBSplineCurveElement` class

| Parameter | Type | Description |
| --- | --- | --- |
| rawData | byte[] | Raw data |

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

### getCurveType() {#getcurvetype}

Returns curve type

```java
public byte getCurveType()
```

**Returns:** curve type.

### getKnotElement() {#getknotelement}

Returns KNOT element

```java
public DgnSplineKnotElement getKnotElement()
```

**Returns:** kNOT element.

### getMaxPoint() {#getmaxpoint}

Returns the max point of object.

```java
public Cad3DPoint getMaxPoint()
```

**Returns:** Max point of object.

### getMinPoint() {#getminpoint}

Returns the min point of object.

```java
public Cad3DPoint getMinPoint()
```

**Returns:** Min point of object.

### getOrder() {#getorder}

Returns B-spline order: 2-15

```java
public byte getOrder()
```

**Returns:** b-spline order: 2-15.

### getPoleElement() {#getpoleelement}

Returns pole element

```java
public DgnSplinePoleElement getPoleElement()
```

**Returns:** pole element.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isClosed() {#isclosed}

Returns a value indicating whether B-spline is closed

```java
public boolean isClosed()
```

**Returns:** a value indicating whether B-spline is closed.

### isRational() {#isrational}

Returns a value indicating whether B-spline is rational

```java
public boolean isRational()
```

**Returns:** a value indicating whether B-spline is rational.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setKnotElement(DgnSplineKnotElement) {#setknotelement}

Sets KNOT element

```java
public void setKnotElement(DgnSplineKnotElement value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DgnSplineKnotElement | kNOT element. |

### setPoleElement(DgnSplinePoleElement) {#setpoleelement}

Sets pole element

```java
public void setPoleElement(DgnSplinePoleElement value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DgnSplinePoleElement | pole element. |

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

* class [DgnDrawableEntityBase](../dgndrawableentitybase/)
* namespace [com.aspose.cad.fileformats.dgn.dgnelements](../../com.aspose.cad.fileformats.dgn.dgnelements/)
* assembly [Aspose.CAD](../../)

