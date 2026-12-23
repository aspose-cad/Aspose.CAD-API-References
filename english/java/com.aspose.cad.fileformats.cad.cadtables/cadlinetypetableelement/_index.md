---
title: "CadLineTypeTableElement Class"
linktitle: "CadLineTypeTableElement"
articleTitle: "CadLineTypeTableElement"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadtables.CadLineTypeTableElement class. Represents a single element of a linetype pattern defined in CadLineTypeTableObject."
type: docs
weight: 60
url: "/java/com.aspose.cad.fileformats.cad.cadtables/cadlinetypetableelement/"
keywords: "CadLineTypeTableElement, com.aspose.cad.fileformats.cad.cadtables, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadLineTypeTableElement class

Represents a single element of a linetype pattern defined in [`CadLineTypeTableObject`](../cadlinetypetableobject/).

```java
public class CadLineTypeTableElement
```

## Constructors

| Name | Description |
| --- | --- |
| [CadLineTypeTableElement](#constructor)() | Initializes a new instance of the `CadLineTypeTableElement` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getDashDotLength](#getdashdotlength)() | Length of the element: positive = dash, negative = space, zero = dot. |
| [getOffset](#getoffset)() | X,Y offset of the embedded text or shape from the line. |
| [getRotationAngle](#getrotationangle)() | Rotation angle of the embedded text or shape. |
| [getScale](#getscale)() | Scale factor of the embedded text or shape. |
| [getShapeFlag](#getshapeflag)() | Flags indicating the element type and rotation mode. |
| [getShapeNumber](#getshapenumber)() | Shape number from the SHX file, or text offset in the string area for text elements. |
| [getStyleHandle](#getstylehandle)() | Handle of the referenced text style or SHX font. Used when `ShapeFlag` contains `IsText` or `IsShape`. |
| [getText](#gettext)() | Embedded text string. Used when `ShapeFlag` contains `IsText`. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setDashDotLength](#setdashdotlength)(double) | Length of the element: positive = dash, negative = space, zero = dot. |
| [setOffset](#setoffset)(Cad2DPoint) | X,Y offset of the embedded text or shape from the line. |
| [setRotationAngle](#setrotationangle)(double) | Rotation angle of the embedded text or shape. |
| [setScale](#setscale)(double) | Scale factor of the embedded text or shape. |
| [setShapeFlag](#setshapeflag)(short) | Flags indicating the element type and rotation mode. |
| [setShapeNumber](#setshapenumber)(short) | Shape number from the SHX file, or text offset in the string area for text elements. |
| [setStyleHandle](#setstylehandle)(String) | Handle of the referenced text style or SHX font. Used when `ShapeFlag` contains `IsText` or `IsShape`. |
| [setText](#settext)(String) | Embedded text string. Used when `ShapeFlag` contains `IsText`. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadLineTypeTableElement() {#constructor}

Initializes a new instance of the [`CadLineTypeTableElement`](../cadlinetypetableelement/) class.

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

### getDashDotLength() {#getdashdotlength}

Length of the element: positive = dash, negative = space, zero = dot.

```java
public final double getDashDotLength()
```

**Returns:** length of the element: positive = dash, negative = space, zero = dot.

### getOffset() {#getoffset}

X,Y offset of the embedded text or shape from the line.

```java
public final Cad2DPoint getOffset()
```

**Returns:** x,Y offset of the embedded text or shape from the line.

### getRotationAngle() {#getrotationangle}

Rotation angle of the embedded text or shape.

```java
public final double getRotationAngle()
```

**Returns:** rotation angle of the embedded text or shape.

### getScale() {#getscale}

Scale factor of the embedded text or shape.

```java
public final double getScale()
```

**Returns:** scale factor of the embedded text or shape.

### getShapeFlag() {#getshapeflag}

Flags indicating the element type and rotation mode.

```java
public final short getShapeFlag()
```

**Returns:** flags indicating the element type and rotation mode.

### getShapeNumber() {#getshapenumber}

Shape number from the SHX file, or text offset in the string area for text elements.

```java
public final short getShapeNumber()
```

**Returns:** shape number from the SHX file, or text offset in the string area for text elements.

### getStyleHandle() {#getstylehandle}

Handle of the referenced text style or SHX font. Used when `ShapeFlag` contains `IsText` or `IsShape`.

```java
public final String getStyleHandle()
```

**Returns:** handle of the referenced text style or SHX font; used when `ShapeFlag` contains `IsText` or `IsShape`

### getText() {#gettext}

Embedded text string. Used when `ShapeFlag` contains `IsText`.

```java
public final String getText()
```

**Returns:** embedded text string; used when `ShapeFlag` contains `IsText`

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

### setDashDotLength(double) {#setdashdotlength}

Length of the element: positive = dash, negative = space, zero = dot.

```java
public final void setDashDotLength(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setOffset(Cad2DPoint) {#setoffset}

X,Y offset of the embedded text or shape from the line.

```java
public final void setOffset(Cad2DPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Cad2DPoint | The value to set. |

### setRotationAngle(double) {#setrotationangle}

Rotation angle of the embedded text or shape.

```java
public final void setRotationAngle(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setScale(double) {#setscale}

Scale factor of the embedded text or shape.

```java
public final void setScale(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The value to set. |

### setShapeFlag(short) {#setshapeflag}

Flags indicating the element type and rotation mode.

```java
public final void setShapeFlag(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The value to set. |

### setShapeNumber(short) {#setshapenumber}

Shape number from the SHX file, or text offset in the string area for text elements.

```java
public final void setShapeNumber(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The value to set. |

### setStyleHandle(String) {#setstylehandle}

Handle of the referenced text style or SHX font. Used when `ShapeFlag` contains `IsText` or `IsShape`.

```java
public final void setStyleHandle(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setText(String) {#settext}

Embedded text string. Used when `ShapeFlag` contains `IsText`.

```java
public final void setText(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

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

* namespace [com.aspose.cad.fileformats.cad.cadtables](../../com.aspose.cad.fileformats.cad.cadtables/)
* assembly [Aspose.CAD](../../)

