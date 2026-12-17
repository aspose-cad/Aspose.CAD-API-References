---
title: "DwfWhipEllipse Class"
linktitle: "DwfWhipEllipse"
articleTitle: "DwfWhipEllipse"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.whip.objects.drawable.DwfWhipEllipse class. Represents Ellipse"
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipellipse/"
keywords: "DwfWhipEllipse, com.aspose.cad.fileformats.dwf.whip.objects.drawable, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DwfWhipEllipse class

Represents Ellipse

```java
public class DwfWhipEllipse extends DwfWhipDrawable implements com.aspose.cad_internal.interfaces.export.IDirectExportable
```

## Constructors

| Name | Description |
| --- | --- |
| [DwfWhipEllipse](#constructor)() | Initializes a new instance of the DwfWhipEllipse class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColor](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getcolor)() | Returns Color |
| [getEnd](#getend)() | Returns End angle (in 360/65,536ths of a degree.) |
| [getLayerIndex](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlayerindex)() | Returns layer index |
| [getLineStyle](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlinestyle)() | Returns line style |
| [getLineWeight](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlineweight)() | Returns line weight |
| [getMajor](#getmajor)() | Returns Major axis radius. |
| [getMaxPoint](#getmaxpoint)() | Returns the max point of object. |
| [getMinPoint](#getminpoint)() | Returns the min point of object. |
| [getMinor](#getminor)() | Returns Minor axis radius. |
| [getPosition](#getposition)() | Returns Center point of ellipse. |
| [getRotation](#getrotation)() | Returns Rotation angle (in 360/65,536ths of a degree.) |
| [getShiftPoint](#getshiftpoint)() | Returns the shift point defined in some rasterizers `ApsRasterizerBase`. |
| [getStart](#getstart)() | Returns Start angle (in 360/65,536ths of a degree.) |
| [getTransformMatrix](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#gettransformmatrix)() | Returns transform matrix |
| [hashCode](#hashcode)() |  |
| [isMaterialized](../../com.aspose.cad.fileformats.dwf.whip.objects/dwfwhipobject/#ismaterialized)() | Returns value, that object is materialized |
| [isTransformed](#istransformed)() | Returns of sets is transformed |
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
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DwfWhipEllipse() {#constructor}

Initializes a new instance of the DwfWhipEllipse class.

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

### getEnd() {#getend}

Returns End angle (in 360/65,536ths of a degree.)

```java
public double getEnd()
```

**Returns:** end angle (in 360/65,536ths of a degree.).

### getMajor() {#getmajor}

Returns Major axis radius.

```java
public double getMajor()
```

**Returns:** major axis radius.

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

### getMinor() {#getminor}

Returns Minor axis radius.

```java
public double getMinor()
```

**Returns:** minor axis radius.

### getPosition() {#getposition}

Returns Center point of ellipse.

```java
public DwfWhipLogicalPoint getPosition()
```

**Returns:** center point of ellipse.

### getRotation() {#getrotation}

Returns Rotation angle (in 360/65,536ths of a degree.)

```java
public double getRotation()
```

**Returns:** rotation angle (in 360/65,536ths of a degree.).

### getShiftPoint() {#getshiftpoint}

Returns the shift point defined in some rasterizers `ApsRasterizerBase`.

```java
public final ApsPoint getShiftPoint()
```

**Returns:** the shift point defined in some rasterizers `ApsRasterizerBase`.

### getStart() {#getstart}

Returns Start angle (in 360/65,536ths of a degree.)

```java
public double getStart()
```

**Returns:** start angle (in 360/65,536ths of a degree.).

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isTransformed() {#istransformed}

Returns of sets is transformed

```java
public boolean isTransformed()
```

**Returns:** of sets is transformed.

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

* class [DwfWhipDrawable](../dwfwhipdrawable/)
* namespace [com.aspose.cad.fileformats.dwf.whip.objects.drawable](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/)
* assembly [Aspose.CAD](../../)

