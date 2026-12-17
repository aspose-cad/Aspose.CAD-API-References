---
title: "DwfWhipImageBase Class"
linktitle: "DwfWhipImageBase"
articleTitle: "DwfWhipImageBase"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.whip.objects.drawable.DwfWhipImageBase class. Represents whip PNG group for image object"
type: docs
weight: 100
url: "/java/com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipimagebase/"
keywords: "DwfWhipImageBase, com.aspose.cad.fileformats.dwf.whip.objects.drawable, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DwfWhipImageBase class

Represents whip PNG group for image object

```java
public abstract class DwfWhipImageBase extends DwfWhipDrawable
```

## Constructors

| Name | Description |
| --- | --- |
| [DwfWhipImageBase](#constructor)() | Initializes a new instance of the DwfWhipImageBase class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBinaryData](#getbinarydata)() | Returns the binary data of image encoded according to format |
| [getClass](#getclass)() |  |
| [getColor](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getcolor)() | Returns Color |
| [getColumns](#getcolumns)() | Returns image colums count |
| [getFormat](#getformat)() | Returns the image format code. |
| [getLayerIndex](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlayerindex)() | Returns layer index |
| [getLineStyle](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlinestyle)() | Returns line style |
| [getLineWeight](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlineweight)() | Returns line weight |
| [getMaxCorner](#getmaxcorner)() | Returns maximal corner of image (bottom, right) |
| [getMaxPoint](#getmaxpoint)() | Returns the max point of object. |
| [getMinCorner](#getmincorner)() | Returns minimal corner of image (top, left) |
| [getMinPoint](#getminpoint)() | Returns the min point of object. |
| [getRows](#getrows)() | Returns image rows count |
| [getTransformMatrix](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#gettransformmatrix)() | Returns transform matrix |
| [hashCode](#hashcode)() |  |
| [isMaterialized](../../com.aspose.cad.fileformats.dwf.whip.objects/dwfwhipobject/#ismaterialized)() | Returns value, that object is materialized |
| [isVisible](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#isvisible)() | Returns a value indicating whether object is visible. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setColor](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setcolor)(Color) | Sets Color |
| [setFormat](#setformat)(int) | Sets the image format code. |
| [setLayerIndex](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setlayerindex)(int) | Sets layer index |
| [setLineStyle](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setlinestyle)(DwfWhipLineStyle) | Sets line style |
| [setLineWeight](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setlineweight)(DwfWhipLineWeight) | Sets line weight |
| [setTransformMatrix](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#settransformmatrix)(DwfWhipTransform) | Sets transform matrix |
| [setVisible](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setvisible)(boolean) | Sets a value indicating whether object is visible. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DwfWhipImageBase() {#constructor}

Initializes a new instance of the DwfWhipImageBase class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBinaryData() {#getbinarydata}

Returns the binary data of image encoded according to format

```java
public final byte[] getBinaryData()
```

**Returns:** the binary data of image encoded according to format.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getColumns() {#getcolumns}

Returns image colums count

```java
public final int getColumns()
```

**Returns:** image colums count.

### getFormat() {#getformat}

Returns the image format code.

```java
public final int getFormat()
```

**Returns:** the image format code.

### getMaxCorner() {#getmaxcorner}

Returns maximal corner of image (bottom, right)

```java
public final DwfWhipLogicalPoint getMaxCorner()
```

**Returns:** maximal corner of image (bottom, right).

### getMaxPoint() {#getmaxpoint}

Returns the max point of object.

Max point of object.

```java
public Cad3DPoint getMaxPoint()
```

**Returns:** the max point of object. Max point of object.

### getMinCorner() {#getmincorner}

Returns minimal corner of image (top, left)

```java
public final DwfWhipLogicalPoint getMinCorner()
```

**Returns:** minimal corner of image (top, left).

### getMinPoint() {#getminpoint}

Returns the min point of object.

Min point of object.

```java
public Cad3DPoint getMinPoint()
```

**Returns:** the min point of object. Min point of object.

### getRows() {#getrows}

Returns image rows count

```java
public final int getRows()
```

**Returns:** image rows count.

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

### setFormat(int) {#setformat}

Sets the image format code.

```java
public final void setFormat(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the image format code. |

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

