---
title: "DwfWhipText Class"
linktitle: "DwfWhipText"
articleTitle: "DwfWhipText"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.whip.objects.drawable.text.DwfWhipText class. Represents Text object"
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.dwf.whip.objects.drawable.text/dwfwhiptext/"
keywords: "DwfWhipText, com.aspose.cad.fileformats.dwf.whip.objects.drawable.text, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DwfWhipText class

Represents Text object

```java
public class DwfWhipText extends DwfWhipDrawable implements com.aspose.cad_internal.interfaces.export.IDirectExportable
```

## Constructors

| Name | Description |
| --- | --- |
| [DwfWhipText](#constructor)() | Initializes a new instance of the `DwfWhipText` class |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBounds](#getbounds)() | Returns bounds |
| [getClass](#getclass)() |  |
| [getColor](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getcolor)() | Returns Color |
| [getFont](#getfont)() | Returns font |
| [getLayerIndex](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlayerindex)() | Returns layer index |
| [getLineStyle](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlinestyle)() | Returns line style |
| [getLineWeight](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#getlineweight)() | Returns line weight |
| [getMaxPoint](#getmaxpoint)() | Returns the max point of object. |
| [getMinPoint](#getminpoint)() | Returns the min point of object. |
| [getOverscore](#getoverscore)() | Returns overscore |
| [getPosition](#getposition)() | Returns Position |
| [getReserved](#getreserved)() | Returns reversed |
| [getShiftPoint](#getshiftpoint)() | Returns the shift point defined in some rasterizers `ApsRasterizerBase`. |
| [getText](#gettext)() | Returns Text string |
| [getTransformMatrix](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#gettransformmatrix)() | Returns transform matrix |
| [getUnderscore](#getunderscore)() | Returns underscore |
| [hashCode](#hashcode)() |  |
| [isMaterialized](../../com.aspose.cad.fileformats.dwf.whip.objects/dwfwhipobject/#ismaterialized)() | Returns value, that object is materialized |
| [isVisible](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#isvisible)() | Returns a value indicating whether object is visible. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setBounds](#setbounds)(DwfWhipTextOptionBounds) | Sets bounds |
| [setColor](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setcolor)(Color) | Sets Color |
| [setFont](#setfont)(DwfWhipFont) | Sets font |
| [setLayerIndex](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setlayerindex)(int) | Sets layer index |
| [setLineStyle](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setlinestyle)(DwfWhipLineStyle) | Sets line style |
| [setLineWeight](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setlineweight)(DwfWhipLineWeight) | Sets line weight |
| [setOverscore](#setoverscore)(DwfWhipTextOptionScoring) | Sets overscore |
| [setPosition](#setposition)(DwfWhipLogicalPoint) | Sets Position |
| [setReserved](#setreserved)(DwfWhipTextOptionScoring) | Sets reversed |
| [setShiftPoint](#setshiftpoint)(ApsPoint) | Sets the shift point defined in some rasterizers `ApsRasterizerBase`. |
| [setText](#settext)(DwfString) | Sets Text string |
| [setTransformMatrix](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#settransformmatrix)(DwfWhipTransform) | Sets transform matrix |
| [setUnderscore](#setunderscore)(DwfWhipTextOptionScoring) | Sets underscore |
| [setVisible](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable/dwfwhipdrawable/#setvisible)(boolean) | Sets a value indicating whether object is visible. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DwfWhipText() {#constructor}

Initializes a new instance of the `DwfWhipText` class

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBounds() {#getbounds}

Returns bounds

```java
public DwfWhipTextOptionBounds getBounds()
```

**Returns:** bounds.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getFont() {#getfont}

Returns font

```java
public DwfWhipFont getFont()
```

**Returns:** font.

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

### getOverscore() {#getoverscore}

Returns overscore

```java
public DwfWhipTextOptionScoring getOverscore()
```

**Returns:** overscore.

### getPosition() {#getposition}

Returns Position

```java
public DwfWhipLogicalPoint getPosition()
```

**Returns:** position.

### getReserved() {#getreserved}

Returns reversed

```java
public DwfWhipTextOptionScoring getReserved()
```

**Returns:** reversed.

### getShiftPoint() {#getshiftpoint}

Returns the shift point defined in some rasterizers `ApsRasterizerBase`.

```java
public final ApsPoint getShiftPoint()
```

**Returns:** the shift point defined in some rasterizers `ApsRasterizerBase`.

### getText() {#gettext}

Returns Text string

```java
public DwfString getText()
```

**Returns:** text string.

### getUnderscore() {#getunderscore}

Returns underscore

```java
public DwfWhipTextOptionScoring getUnderscore()
```

**Returns:** underscore.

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

### setBounds(DwfWhipTextOptionBounds) {#setbounds}

Sets bounds

```java
public void setBounds(DwfWhipTextOptionBounds value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DwfWhipTextOptionBounds | bounds. |

### setFont(DwfWhipFont) {#setfont}

Sets font

```java
public void setFont(DwfWhipFont value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DwfWhipFont | font. |

### setOverscore(DwfWhipTextOptionScoring) {#setoverscore}

Sets overscore

```java
public void setOverscore(DwfWhipTextOptionScoring value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DwfWhipTextOptionScoring | overscore. |

### setPosition(DwfWhipLogicalPoint) {#setposition}

Sets Position

```java
public void setPosition(DwfWhipLogicalPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DwfWhipLogicalPoint | position. |

### setReserved(DwfWhipTextOptionScoring) {#setreserved}

Sets reversed

```java
public void setReserved(DwfWhipTextOptionScoring value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DwfWhipTextOptionScoring | reversed. |

### setShiftPoint(ApsPoint) {#setshiftpoint}

Sets the shift point defined in some rasterizers `ApsRasterizerBase`.

```java
public final void setShiftPoint(ApsPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ApsPoint | the shift point defined in some rasterizers `ApsRasterizerBase`. |

### setText(DwfString) {#settext}

Sets Text string

```java
public void setText(DwfString value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DwfString | text string. |

### setUnderscore(DwfWhipTextOptionScoring) {#setunderscore}

Sets underscore

```java
public void setUnderscore(DwfWhipTextOptionScoring value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DwfWhipTextOptionScoring | underscore. |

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
* namespace [com.aspose.cad.fileformats.dwf.whip.objects.drawable.text](../../com.aspose.cad.fileformats.dwf.whip.objects.drawable.text/)
* assembly [Aspose.CAD](../../)

