---
title: "GradientStop Class"
linktitle: "GradientStop"
articleTitle: "GradientStop"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto.GradientStop class. The gradient stop. The GradientStop element is used by both the LinearGradientBrush a..."
type: docs
weight: 130
url: "/java/com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/gradientstop/"
keywords: "GradientStop, com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## GradientStop class

The gradient stop.
The GradientStop element is used by both the [LinearGradientBrush](../lineargradientbrush/) and [RadialGradientBrush](../radialgradientbrush/) elements to define the location
and range of color progression for rendering a gradient.
For linear gradient brushes, the offset value of 0.0 is mapped to the start point of the gradient,
and the offset value of 1.0 is mapped to the end point.
Intermediate offset values are interpolated between these two points to determine their location.
For radial gradient brushes, the offset value of 0.0 is mapped to the gradient origin location.
The offset value of 1.0 is mapped to the circumference of the ellipse as determined by the center,
x radius, and y radius.Offsets between 0.0 and 1.0 are positioned at a location interpolated between these points.

```java
public class GradientStop
```

## Constructors

| Name | Description |
| --- | --- |
| [GradientStop](#constructor)() | Initializes a new instance of the GradientStop class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColor](#getcolor)() | Returns the color. Specifies the gradient stop color. |
| [getOffset](#getoffset)() | Returns the offset. Specifies the gradient offset. The offset indicates a point along the progression of the gradient at which a color is specified. Colors between gradient offsets in the progression are interpolated. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setColor](#setcolor)(String) | Sets the color. Specifies the gradient stop color. |
| [setOffset](#setoffset)(double) | Sets the offset. Specifies the gradient offset. The offset indicates a point along the progression of the gradient at which a color is specified. Colors between gradient offsets in the progression are interpolated. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### GradientStop() {#constructor}

Initializes a new instance of the GradientStop class.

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

### getColor() {#getcolor}

Returns the color.
Specifies the gradient stop color.

```java
public final String getColor()
```

**Returns:** the color. Specifies the gradient stop color.

### getOffset() {#getoffset}

Returns the offset.
Specifies the gradient offset.
The offset indicates a point along the progression of the gradient at which a color is specified.
Colors between gradient offsets in the progression are interpolated.

```java
public final double getOffset()
```

**Returns:** the offset. Specifies the gradient offset. The offset indicates a point along the progression of the gradient at which a color is specified. Colors between gradient offsets in the progression are interpolated.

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

### setColor(String) {#setcolor}

Sets the color.
Specifies the gradient stop color.

```java
public final void setColor(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the color. Specifies the gradient stop color. |

### setOffset(double) {#setoffset}

Sets the offset.
Specifies the gradient offset.
The offset indicates a point along the progression of the gradient at which a color is specified.
Colors between gradient offsets in the progression are interpolated.

```java
public final void setOffset(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the offset. Specifies the gradient offset. The offset indicates a point along the progression of the gradient at which a color is specified. Colors between gradient offsets in the progression are interpolated. |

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

* namespace [com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto](../../com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/)
* assembly [Aspose.CAD](../../)

