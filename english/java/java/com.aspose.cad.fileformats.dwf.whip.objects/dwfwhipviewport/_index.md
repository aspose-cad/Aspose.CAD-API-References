---
title: "DwfWhipViewPort Class"
linktitle: "DwfWhipViewPort"
articleTitle: "DwfWhipViewPort"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.whip.objects.DwfWhipViewPort class. Represents view port"
type: docs
weight: 90
url: "/java/com.aspose.cad.fileformats.dwf.whip.objects/dwfwhipviewport/"
keywords: "DwfWhipViewPort, com.aspose.cad.fileformats.dwf.whip.objects, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DwfWhipViewPort class

Represents view port

```java
public class DwfWhipViewPort extends DwfWhipDrawable
```

## Constructors

| Name | Description |
| --- | --- |
| [DwfWhipViewPort](#constructor)() | Initializes a new instance of the `DwfWhipViewPort` class |
| [DwfWhipViewPort](#constructor_1)(DwfWhipLogicalPoint[]) | Initializes a new instance of the `DwfWhipViewPort` class |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColor](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getcolor)() | Returns Color |
| [getContourSet](#getcontourset)() | Returns contours set |
| [getIncarnation](#getincarnation)() | Returns Incarnation |
| [getLayerIndex](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlayerindex)() | Returns layer index |
| [getLineStyle](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlinestyle)() | Returns line style |
| [getLineWeight](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlineweight)() | Returns line weight |
| [getMaxPoint](#getmaxpoint)() | Returns the max point of object. |
| [getMinPoint](#getminpoint)() | Returns the min point of object. |
| [getName](#getname)() | Returns name of vieport |
| [getTransformMatrix](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#gettransformmatrix)() | Returns transform matrix |
| [hashCode](#hashcode)() |  |
| [isMaterialized](../../com.aspose.cad.fileformats.dwf.whip.objects/dwfwhipobject/#ismaterialized)() | Returns value, that object is materialized |
| [isVisible](#isvisible)() | Returns a value indicating whether object is visible. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setColor](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setcolor)(Color) | Sets Color |
| [setLayerIndex](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setlayerindex)(int) | Sets layer index |
| [setLineStyle](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setlinestyle)(DwfWhipLineStyle) | Sets line style |
| [setLineWeight](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setlineweight)(DwfWhipLineWeight) | Sets line weight |
| [setTransformMatrix](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#settransformmatrix)(DwfWhipTransform) | Sets transform matrix |
| [setVisible](#setvisible)(boolean) | Sets a value indicating whether object is visible. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DwfWhipViewPort() {#constructor}

Initializes a new instance of the `DwfWhipViewPort` class

### DwfWhipViewPort(DwfWhipLogicalPoint[]) {#constructor_1}

Initializes a new instance of the `DwfWhipViewPort` class

| Parameter | Type | Description |
| --- | --- | --- |
| points | DwfWhipLogicalPoint[] | points of contour |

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

### getContourSet() {#getcontourset}

Returns contours set

```java
public DwfWhipContourSet getContourSet()
```

**Returns:** contours set.

### getIncarnation() {#getincarnation}

Returns Incarnation

```java
public int getIncarnation()
```

**Returns:** incarnation.

### getMaxPoint() {#getmaxpoint}

Returns the max point of object.

Max point of object.

```java
public Cad3DPoint getMaxPoint()
```

**Returns:** the max point of object. Max point of object.

### getMinPoint() {#getminpoint}

Returns the min point of object.

Min point of object.

```java
public Cad3DPoint getMinPoint()
```

**Returns:** the min point of object. Min point of object.

### getName() {#getname}

Returns name of vieport

```java
public DwfString getName()
```

**Returns:** name of vieport.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isVisible() {#isvisible}

Returns a value indicating whether object is visible.

```java
public boolean isVisible()
```

**Returns:** a value indicating whether object is visible.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setVisible(boolean) {#setvisible}

Sets a value indicating whether object is visible.

```java
public void setVisible(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether object is visible. |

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

* class [DwfWhipDrawable](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/)
* namespace [com.aspose.cad.fileformats.dwf.whip.objects](../../com.aspose.cad.fileformats.dwf.whip.objects/)
* assembly [Aspose.CAD](../../)

