---
title: "DwfWhipPointSet Class"
linktitle: "DwfWhipPointSet"
articleTitle: "DwfWhipPointSet"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.whip.objects.drawable.DwfWhipPointSet class. Represents point set object"
type: docs
weight: 130
url: "/java/com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhippointset/"
keywords: "DwfWhipPointSet, com.aspose.cad.fileformats.dwf.whip.objects.drawable, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DwfWhipPointSet class

Represents point set object

```java
public class DwfWhipPointSet extends DwfWhipDrawable
```

## Constructors

| Name | Description |
| --- | --- |
| [DwfWhipPointSet](#constructor)() | Initializes a new instance of the DwfWhipPointSet class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColor](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getcolor)() | Returns Color |
| [getLayerIndex](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlayerindex)() | Returns layer index |
| [getLineStyle](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlinestyle)() | Returns line style |
| [getLineWeight](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlineweight)() | Returns line weight |
| [getMaxPoint](#getmaxpoint)() | Returns the max point of object. |
| [getMinPoint](#getminpoint)() | Returns the min point of object. |
| [getPoints](#getpoints)() | Returns points |
| [getTransformMatrix](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#gettransformmatrix)() | Returns transform matrix |
| [hashCode](#hashcode)() |  |
| [isMaterialized](../../com.aspose.cad.fileformats.dwf.whip.objects/dwfwhipobject/#ismaterialized)() | Returns value, that object is materialized |
| [isTransformed](#istransformed)() | Returns is transformed, true if the points have been transformed |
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
| [transform](#transform)(DwfWhipTransform) | Transforms object |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DwfWhipPointSet() {#constructor}

Initializes a new instance of the DwfWhipPointSet class.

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

### getPoints() {#getpoints}

Returns points

```java
public final DwfWhipLogicalPoint[] getPoints()
```

**Returns:** points.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isTransformed() {#istransformed}

Returns is transformed, true if the points have been transformed

```java
public boolean isTransformed()
```

**Returns:** is transformed, true if the points have been transformed.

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

### transform(DwfWhipTransform) {#transform}

Transforms object

```java
public void transform(DwfWhipTransform transform)
```

| Parameter | Type | Description |
| --- | --- | --- |
| transform | DwfWhipTransform | Transform matrix |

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

* class [DwfWhipDrawable](../dwfwhipdrawable/)
* namespace [com.aspose.cad.fileformats.dwf.whip.objects.drawable](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/)
* assembly [Aspose.CAD](../../)

