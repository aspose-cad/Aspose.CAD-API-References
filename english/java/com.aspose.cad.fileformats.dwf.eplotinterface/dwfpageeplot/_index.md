---
title: "DwfPageEPlot Class"
linktitle: "DwfPageEPlot"
articleTitle: "DwfPageEPlot"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.eplotinterface.DwfPageEPlot class. Represents DWF page that implements EPlot interface"
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.dwf.eplotinterface/dwfpageeplot/"
keywords: "DwfPageEPlot, com.aspose.cad.fileformats.dwf.eplotinterface, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DwfPageEPlot class

Represents DWF page that implements EPlot interface

```java
public class DwfPageEPlot extends DwfPage
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getDrawObjectsInRealWorldCoordinates](#getdrawobjectsinrealworldcoordinates)() | Returns the collection of entities scaled to real-world units from resource with role '2d streaming graphics'. |
| [getEntities](../../com.aspose.cad.fileformats.dwf/dwfpage/#getentities)() | Returns read only collection of draw objects |
| [getMaxPoint](../../com.aspose.cad.fileformats.dwf/dwfpage/#getmaxpoint)() | Returns the max point. |
| [getMinPoint](../../com.aspose.cad.fileformats.dwf/dwfpage/#getminpoint)() | Returns the min point. |
| [getName](../../com.aspose.cad.fileformats.dwf/dwfpage/#getname)() | Returns page name |
| [getObjectId](../../com.aspose.cad.fileformats.dwf/dwfpage/#getobjectid)() | Returns object ID |
| [getPageRotation](../../com.aspose.cad.fileformats.dwf/dwfpage/#getpagerotation)() | Returns the page rotation. |
| [getPaperHeight](../../com.aspose.cad.fileformats.dwf/dwfpage/#getpaperheight)() | Returns the paper height. |
| [getPaperWidth](../../com.aspose.cad.fileformats.dwf/dwfpage/#getpaperwidth)() | Returns the paper width. |
| [getRealWorldCoordinatesRotation](#getrealworldcoordinatesrotation)() | Returns the rotation from matrix to transform graphics from native to real-world coordinates. |
| [getRealWorldMaxPoint](#getrealworldmaxpoint)() | Returns the maximum value of entities coordinates scaled to real-world units. |
| [getRealWorldMinPoint](#getrealworldminpoint)() | Returns the minimum value of entities coordinates scaled to real-world units. |
| [getRealWorldUnits](#getrealworldunits)() | Returns the real-world scale units. String label that indicates the unit of measure that scale represents when measuring a single logical coordinate. |
| [getUnitType](../../com.aspose.cad.fileformats.dwf/dwfpage/#getunittype)() | Returns unit type |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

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

### getDrawObjectsInRealWorldCoordinates() {#getdrawobjectsinrealworldcoordinates}

Returns the collection of entities scaled to real-world units from resource with role '2d streaming graphics'.

```java
public final DwfWhipDrawable[] getDrawObjectsInRealWorldCoordinates()
```

**Returns:** The collection of entities scaled to real-world units or 'null' value, if resource does not contain the 'Units' operand.

### getRealWorldCoordinatesRotation() {#getrealworldcoordinatesrotation}

Returns the rotation from matrix to transform graphics from native to real-world coordinates.

```java
public final double getRealWorldCoordinatesRotation()
```

**Returns:** the rotation from matrix to transform graphics from native to real-world coordinates.

### getRealWorldMaxPoint() {#getrealworldmaxpoint}

Returns the maximum value of entities coordinates scaled to real-world units.

```java
public final Cad3DPoint getRealWorldMaxPoint()
```

**Returns:** The maximum value of entities coordinates scaled to real-world units or 'null' value, if resource does not contain the 'Units' operand.

### getRealWorldMinPoint() {#getrealworldminpoint}

Returns the minimum value of entities coordinates scaled to real-world units.

```java
public final Cad3DPoint getRealWorldMinPoint()
```

**Returns:** The minimum value of entities coordinates scaled to real-world units or 'null' value, if resource does not contain the 'Units' operand.

### getRealWorldUnits() {#getrealworldunits}

Returns the real-world scale units.
String label that indicates the unit of measure that scale represents when measuring a single logical coordinate.

```java
public final String getRealWorldUnits()
```

**Returns:** The the real-world scale units or empty string, if the unit name is not specified or resource does not contain the 'Units' operand.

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

* class [DwfPage](../../com.aspose.cad.fileformats.dwf/dwfpage/)
* namespace [com.aspose.cad.fileformats.dwf.eplotinterface](../../com.aspose.cad.fileformats.dwf.eplotinterface/)
* assembly [Aspose.CAD](../../)

