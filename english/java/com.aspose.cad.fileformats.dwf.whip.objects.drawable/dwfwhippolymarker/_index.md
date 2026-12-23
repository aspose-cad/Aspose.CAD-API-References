---
title: "DwfWhipPolymarker Class"
linktitle: "DwfWhipPolymarker"
articleTitle: "DwfWhipPolymarker"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.whip.objects.drawable.DwfWhipPolymarker class. A drawing object describing a POLYMARKER (a set of points)."
type: docs
weight: 160
url: "/java/com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhippolymarker/"
keywords: "DwfWhipPolymarker, com.aspose.cad.fileformats.dwf.whip.objects.drawable, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DwfWhipPolymarker class

A drawing object describing a POLYMARKER (a set of points).

```java
public class DwfWhipPolymarker extends DwfWhipPointSet implements com.aspose.cad_internal.interfaces.export.IDirectExportable
```

## Constructors

| Name | Description |
| --- | --- |
| [DwfWhipPolymarker](#constructor)() | Initializes a new instance of the DwfWhipPolymarker class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColor](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getcolor)() | Returns Color |
| [getLayerIndex](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlayerindex)() | Returns layer index |
| [getLineStyle](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlinestyle)() | Returns line style |
| [getLineWeight](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlineweight)() | Returns line weight |
| [getMaxPoint](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhippointset/#getmaxpoint)() | Returns the max point of object. |
| [getMinPoint](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhippointset/#getminpoint)() | Returns the min point of object. |
| [getPoints](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhippointset/#getpoints)() | Returns points |
| [getShiftPoint](#getshiftpoint)() | Returns the shift point defined in some rasterizers `ApsRasterizerBase`. |
| [getTransformMatrix](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#gettransformmatrix)() | Returns transform matrix |
| [hashCode](#hashcode)() |  |
| [isMaterialized](../../com.aspose.cad.fileformats.dwf.whip.objects/dwfwhipobject/#ismaterialized)() | Returns value, that object is materialized |
| [isTransformed](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhippointset/#istransformed)() | Returns is transformed, true if the points have been transformed |
| [isVisible](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#isvisible)() | Returns a value indicating whether object is visible. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setColor](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setcolor)(Color) | Sets Color |
| [setLayerIndex](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setlayerindex)(int) | Sets layer index |
| [setLineStyle](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setlinestyle)(DwfWhipLineStyle) | Sets line style |
| [setLineWeight](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setlineweight)(DwfWhipLineWeight) | Sets line weight |
| [setShiftPoint](#setshiftpoint)(ApsPoint) | Sets the shift point defined in some rasterizers `ApsRasterizerBase`. |
| [setTransformMatrix](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#settransformmatrix)(DwfWhipTransform) | Sets transform matrix |
| [setVisible](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setvisible)(boolean) | Sets a value indicating whether object is visible. |
| [toString](#tostring)() |  |
| [transform](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhippointset/#transform)(DwfWhipTransform) | Transforms object |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DwfWhipPolymarker() {#constructor}

Initializes a new instance of the DwfWhipPolymarker class.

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

### getShiftPoint() {#getshiftpoint}

Returns the shift point defined in some rasterizers `ApsRasterizerBase`.

```java
public final ApsPoint getShiftPoint()
```

**Returns:** the shift point defined in some rasterizers `ApsRasterizerBase`.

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

### setShiftPoint(ApsPoint) {#setshiftpoint}

Sets the shift point defined in some rasterizers `ApsRasterizerBase`.

```java
public final void setShiftPoint(ApsPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ApsPoint | the shift point defined in some rasterizers `ApsRasterizerBase`. |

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

* class [DwfWhipPointSet](../dwfwhippointset/)
* namespace [com.aspose.cad.fileformats.dwf.whip.objects.drawable](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/)
* assembly [Aspose.CAD](../../)

