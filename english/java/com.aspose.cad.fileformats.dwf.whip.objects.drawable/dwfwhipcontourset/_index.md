---
title: "DwfWhipContourSet Class"
linktitle: "DwfWhipContourSet"
articleTitle: "DwfWhipContourSet"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.whip.objects.drawable.DwfWhipContourSet class. Represents Whip contour set object"
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipcontourset/"
keywords: "DwfWhipContourSet, com.aspose.cad.fileformats.dwf.whip.objects.drawable, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DwfWhipContourSet class

Represents Whip contour set object

```java
public class DwfWhipContourSet extends DwfWhipPointSet
```

## Constructors

| Name | Description |
| --- | --- |
| [DwfWhipContourSet](#constructor)() | Initializes a new instance of the DwfWhipContourSet class. |
| [DwfWhipContourSet](#constructor_1)(int[]) | Initializes a new instance of the `DwfWhipContourSet` class |
| [DwfWhipContourSet](#constructor_2)(DwfWhipLogicalPoint[]) | Initializes a new instance of the `DwfWhipContourSet` class |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColor](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getcolor)() | Returns Color |
| [getContourNumber](#getcontournumber)() | Returns the number of contours in the set (size of counts_list.) |
| [getIncarnation](#getincarnation)() | Returns rendition incarnation |
| [getLayerIndex](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlayerindex)() | Returns layer index |
| [getLineStyle](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlinestyle)() | Returns line style |
| [getLineWeight](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlineweight)() | Returns line weight |
| [getMaxPoint](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhippointset/#getmaxpoint)() | Returns the max point of object. |
| [getMinPoint](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhippointset/#getminpoint)() | Returns the min point of object. |
| [getPoints](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhippointset/#getpoints)() | Returns points |
| [getStageItemCounter](#getstageitemcounter)() | Returns stage item counter |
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
| [setTransformMatrix](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#settransformmatrix)(DwfWhipTransform) | Sets transform matrix |
| [setVisible](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setvisible)(boolean) | Sets a value indicating whether object is visible. |
| [toString](#tostring)() |  |
| [transform](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhippointset/#transform)(DwfWhipTransform) | Transforms object |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DwfWhipContourSet() {#constructor}

Initializes a new instance of the DwfWhipContourSet class.

### DwfWhipContourSet(int[]) {#constructor_1}

Initializes a new instance of the [`DwfWhipContourSet`](../dwfwhipcontourset/) class

| Parameter | Type | Description |
| --- | --- | --- |
| contourPointCounts | int[] | The contour Point Counts. |

### DwfWhipContourSet(DwfWhipLogicalPoint[]) {#constructor_2}

Initializes a new instance of the [`DwfWhipContourSet`](../dwfwhipcontourset/) class

| Parameter | Type | Description |
| --- | --- | --- |
| points | DwfWhipLogicalPoint[] | points of the set |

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

### getContourNumber() {#getcontournumber}

Returns the number of contours in the set (size of counts_list.)

```java
public final int getContourNumber()
```

**Returns:** the number of contours in the set (size of counts_list.).

### getIncarnation() {#getincarnation}

Returns rendition incarnation

```java
public final long getIncarnation()
```

**Returns:** rendition incarnation.

### getStageItemCounter() {#getstageitemcounter}

Returns stage item counter

```java
public final int getStageItemCounter()
```

**Returns:** stage item counter.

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

* class [DwfWhipPointSet](../dwfwhippointset/)
* namespace [com.aspose.cad.fileformats.dwf.whip.objects.drawable](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/)
* assembly [Aspose.CAD](../../)

