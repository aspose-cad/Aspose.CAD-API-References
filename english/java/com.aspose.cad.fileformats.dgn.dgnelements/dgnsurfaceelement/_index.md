---
title: "DgnSurfaceElement Class"
linktitle: "DgnSurfaceElement"
articleTitle: "DgnSurfaceElement"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dgn.dgnelements.DgnSurfaceElement class. Represents surface element"
type: docs
weight: 280
url: "/java/com.aspose.cad.fileformats.dgn.dgnelements/dgnsurfaceelement/"
keywords: "DgnSurfaceElement, com.aspose.cad.fileformats.dgn.dgnelements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DgnSurfaceElement class

Represents surface element

```java
public class DgnSurfaceElement extends DgnDrawableEntityBase
```

## Constructors

| Name | Description |
| --- | --- |
| [DgnSurfaceElement](#constructor)(byte[]) | Initializes a new instance of the `DgnSurfaceElement` class from raw data |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBoundElementsCount](#getboundelementscount)() | Returns bound elements count |
| [getBoundaries](#getboundaries)() | Returns bound elements |
| [getChilds](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getchilds)() | Gets the collection of a nested entities. |
| [getClass](#getclass)() |  |
| [getId](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getid)() | Gets the unique identifier of an object inside a drawing. |
| [getKnot](#getknot)() | Returns knot |
| [getKnotsCountU](#getknotscountu)() | Returns knots count for U |
| [getKnotsCountV](#getknotscountv)() | Returns knots count for V |
| [getMaxPoint](#getmaxpoint)() | Returns the max point of object. |
| [getMetadata](../../com.aspose.cad.fileformats.dgn.dgnelements/dgnelementbase/#getmetadata)() | Returns element metadata |
| [getMinPoint](#getminpoint)() | Returns the min point of object. |
| [getOrderU](#getorderu)() | Returns Order for U |
| [getOrderV](#getorderv)() | Returns Order for V |
| [getPoles](#getpoles)() | Returns poles |
| [getPolesCountU](#getpolescountu)() | Returns poles count for U |
| [getPolesCountV](#getpolescountv)() | Returns poles count for V |
| [getPropertiesU](#getpropertiesu)() | Returns Properties for U |
| [getPropertiesV](#getpropertiesv)() | Returns Properties for V |
| [getRuleLinesU](#getrulelinesu)() | Returns rule lines for U |
| [getRuleLinesV](#getrulelinesv)() | Returns rule lines for V |
| [getSurfaceType](#getsurfacetype)() | Returns surface type |
| [getWeights](#getweights)() | Returns weights |
| [hashCode](#hashcode)() |  |
| [isRational](#isrational)() | Returns a value indicating whether the surface is rational |
| [isUniform](#isuniform)() | Returns a value indicating whether the surface is uniformed |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setUniform](#setuniform)(boolean) | Sets a value indicating whether the surface is uniformed |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DgnSurfaceElement(byte[]) {#constructor}

Initializes a new instance of the `DgnSurfaceElement` class from raw data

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

### getBoundElementsCount() {#getboundelementscount}

Returns bound elements count

```java
public int getBoundElementsCount()
```

**Returns:** bound elements count.

### getBoundaries() {#getboundaries}

Returns bound elements

```java
public DgnDrawableEntityBase[] getBoundaries()
```

**Returns:** bound elements.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getKnot() {#getknot}

Returns knot

```java
public DgnSplineKnotElement getKnot()
```

**Returns:** knot.

### getKnotsCountU() {#getknotscountu}

Returns knots count for U

```java
public int getKnotsCountU()
```

**Returns:** knots count for U.

### getKnotsCountV() {#getknotscountv}

Returns knots count for V

```java
public int getKnotsCountV()
```

**Returns:** knots count for V.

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

### getOrderU() {#getorderu}

Returns Order for U

```java
public byte getOrderU()
```

**Returns:** order for U.

### getOrderV() {#getorderv}

Returns Order for V

```java
public byte getOrderV()
```

**Returns:** order for V.

### getPoles() {#getpoles}

Returns poles

```java
public DgnSplinePoleElement[] getPoles()
```

**Returns:** poles.

### getPolesCountU() {#getpolescountu}

Returns poles count for U

```java
public int getPolesCountU()
```

**Returns:** poles count for U.

### getPolesCountV() {#getpolescountv}

Returns poles count for V

```java
public int getPolesCountV()
```

**Returns:** poles count for V.

### getPropertiesU() {#getpropertiesu}

Returns Properties for U

```java
public byte getPropertiesU()
```

**Returns:** properties for U.

### getPropertiesV() {#getpropertiesv}

Returns Properties for V

```java
public byte getPropertiesV()
```

**Returns:** properties for V.

### getRuleLinesU() {#getrulelinesu}

Returns rule lines for U

```java
public int getRuleLinesU()
```

**Returns:** rule lines for U.

### getRuleLinesV() {#getrulelinesv}

Returns rule lines for V

```java
public int getRuleLinesV()
```

**Returns:** rule lines for V.

### getSurfaceType() {#getsurfacetype}

Returns surface type

```java
public int getSurfaceType()
```

**Returns:** surface type.

### getWeights() {#getweights}

Returns weights

```java
public DgnSplineWeightFactorElement[] getWeights()
```

**Returns:** weights.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isRational() {#isrational}

Returns a value indicating whether the surface is rational

```java
public boolean isRational()
```

**Returns:** a value indicating whether the surface is rational.

### isUniform() {#isuniform}

Returns a value indicating whether the surface is uniformed

```java
public boolean isUniform()
```

**Returns:** a value indicating whether the surface is uniformed.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setUniform(boolean) {#setuniform}

Sets a value indicating whether the surface is uniformed

```java
public void setUniform(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether the surface is uniformed. |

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

