---
title: "LinearGradientBrush Class"
linktitle: "LinearGradientBrush"
articleTitle: "LinearGradientBrush"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto.LinearGradientBrush class. The linear gradient brush. The LinearGradientBrush element is used to specify ..."
type: docs
weight: 170
url: "/java/com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/lineargradientbrush/"
keywords: "LinearGradientBrush, com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## LinearGradientBrush class

The linear gradient brush.
The LinearGradientBrush element is used to specify a linear gradient brush along a vector.
Fills a region with a linear gradient.

```java
public class LinearGradientBrush
```

## Constructors

| Name | Description |
| --- | --- |
| [LinearGradientBrush](#constructor)() | Initializes a new instance of the `LinearGradientBrush` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getColorInterpolationMode](#getcolorinterpolationmode)() | Returns the color interpolation mode. Specifies the gamma function for color interpolation. The gamma adjustment should not be applied to the alpha component, if specified. |
| [getEndPoint](#getendpoint)() | Returns the end point. Specifies the end point of the linear gradient. The linear gradient brush interpolates the colors from the start point to the end point, where the start point represents an offset of 0, and the EndPoint represents an offset of 1. The Offset attribute value specified in a GradientStop element relates to the 0 and 1 offsets defined by the start point and end point. |
| [getLinearGradientBrushGradientStops](#getlineargradientbrushgradientstops)() | Specifies the linear gradient brush gradient stops. Holds a sequence of GradientStop elements. |
| [getLinearGradientBrushTransform](#getlineargradientbrushtransform)() | Returns the linear gradient brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The start point and end point are transformed using the local effective render transform. |
| [getMappingMode](#getmappingmode)() | Returns the mapping mode. Specifies that the start point and end point are defined in the effective coordinate space (includes the Transform attribute of the brush). |
| [getOpacity](#getopacity)() | Returns the opacity. Defines the uniform transparency of the linear gradient. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid. |
| [getSpreadMethod](#getspreadmethod)() | Returns the spread method. Describes how the brush should fill the content area outside of the primary, initial gradient area. Valid values are Pad, Reflect and Repeat. |
| [getStartPoint](#getstartpoint)() | Returns the start point. Specifies the starting point of the linear gradient. |
| [getTransform](#gettransform)() | Returns the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property on a brush is concatenated with the current effective render transform to yield an effective render transform local to the brush. The start point and end point are transformed using the local effective render transform. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setColorInterpolationMode](#setcolorinterpolationmode)(String) | Sets the color interpolation mode. Specifies the gamma function for color interpolation. The gamma adjustment should not be applied to the alpha component, if specified. |
| [setEndPoint](#setendpoint)(String) | Sets the end point. Specifies the end point of the linear gradient. The linear gradient brush interpolates the colors from the start point to the end point, where the start point represents an offset of 0, and the EndPoint represents an offset of 1. The Offset attribute value specified in a GradientStop element relates to the 0 and 1 offsets defined by the start point and end point. |
| [setLinearGradientBrushGradientStops](#setlineargradientbrushgradientstops)(GradientStop[]) | Specifies the linear gradient brush gradient stops. Holds a sequence of GradientStop elements. |
| [setLinearGradientBrushTransform](#setlineargradientbrushtransform)(Transform) | Sets the linear gradient brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The start point and end point are transformed using the local effective render transform. |
| [setMappingMode](#setmappingmode)(String) | Sets the mapping mode. Specifies that the start point and end point are defined in the effective coordinate space (includes the Transform attribute of the brush). |
| [setOpacity](#setopacity)(double) | Sets the opacity. Defines the uniform transparency of the linear gradient. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid. |
| [setSpreadMethod](#setspreadmethod)(String) | Sets the spread method. Describes how the brush should fill the content area outside of the primary, initial gradient area. Valid values are Pad, Reflect and Repeat. |
| [setStartPoint](#setstartpoint)(String) | Sets the start point. Specifies the starting point of the linear gradient. |
| [setTransform](#settransform)(String) | Sets the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property on a brush is concatenated with the current effective render transform to yield an effective render transform local to the brush. The start point and end point are transformed using the local effective render transform. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### LinearGradientBrush() {#constructor}

Initializes a new instance of the [`LinearGradientBrush`](../lineargradientbrush/) class.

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

### getColorInterpolationMode() {#getcolorinterpolationmode}

Returns the color interpolation mode.
Specifies the gamma function for color interpolation.
The gamma adjustment should not be applied to the alpha component,
if specified.

```java
public final String getColorInterpolationMode()
```

**Returns:** the color interpolation mode. Specifies the gamma function for color interpolation. The gamma adjustment should not be applied to the alpha component, if specified.

### getEndPoint() {#getendpoint}

Returns the end point.
Specifies the end point of the linear gradient.
The linear gradient brush interpolates the colors from
the start point to the end point, where the start point
represents an offset of 0, and the EndPoint represents an offset of 1.
The Offset attribute value specified in a GradientStop element
relates to the 0 and 1 offsets defined by the start point and end point.

```java
public final String getEndPoint()
```

**Returns:** the end point. Specifies the end point of the linear gradient. The linear gradient brush interpolates the colors from the start point to the end point, where the start point represents an offset of 0, and the EndPoint represents an offset of 1. The Offset attribute value specified in a GradientStop element relates to the 0 and 1 offsets defined by the start point and end point.

### getLinearGradientBrushGradientStops() {#getlineargradientbrushgradientstops}

Specifies the linear gradient brush gradient stops.
Holds a sequence of GradientStop elements.

```java
public final GradientStop[] getLinearGradientBrushGradientStops()
```

**Returns:** the linear gradient brush gradient stops. Holds a sequence of GradientStop elements.

### getLinearGradientBrushTransform() {#getlineargradientbrushtransform}

Returns the linear gradient brush transform.
Describes the matrix transformation applied to the coordinate space of the brush.
The Transform property is concatenated with the current effective render
transform to yield an effective render transform local to the brush.
The start point and end point are transformed using the local effective render transform.

```java
public final Transform getLinearGradientBrushTransform()
```

**Returns:** the linear gradient brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The start point and end point are transformed using the local effective render transform.

### getMappingMode() {#getmappingmode}

Returns the mapping mode.
Specifies that the start point and end point
are defined in the effective coordinate space
(includes the Transform attribute of the brush).

```java
public final String getMappingMode()
```

**Returns:** the mapping mode. Specifies that the start point and end point are defined in the effective coordinate space (includes the Transform attribute of the brush).

### getOpacity() {#getopacity}

Returns the opacity.
Defines the uniform transparency of the linear gradient.
Values range from 0 (fully transparent) to 1 (fully opaque),
inclusive.Values outside of this range are invalid.

```java
public final double getOpacity()
```

**Returns:** the opacity. Defines the uniform transparency of the linear gradient. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid.

### getSpreadMethod() {#getspreadmethod}

Returns the spread method.
Describes how the brush should fill the content
area outside of the primary, initial gradient area.
Valid values are Pad, Reflect and Repeat.

```java
public final String getSpreadMethod()
```

**Returns:** the spread method. Describes how the brush should fill the content area outside of the primary, initial gradient area. Valid values are Pad, Reflect and Repeat.

### getStartPoint() {#getstartpoint}

Returns the start point.
Specifies the starting point of the linear gradient.

```java
public final String getStartPoint()
```

**Returns:** the start point. Specifies the starting point of the linear gradient.

### getTransform() {#gettransform}

Returns the transform.
Describes the matrix transformation applied to the coordinate space of the brush.
The Transform property on a brush is concatenated with the current effective
render transform to yield an effective render transform local to the brush.
The start point and end point are transformed using the local effective render transform.

```java
public final String getTransform()
```

**Returns:** the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property on a brush is concatenated with the current effective render transform to yield an effective render transform local to the brush. The start point and end point are transformed using the local effective render transform.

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

### setColorInterpolationMode(String) {#setcolorinterpolationmode}

Sets the color interpolation mode.
Specifies the gamma function for color interpolation.
The gamma adjustment should not be applied to the alpha component,
if specified.

```java
public final void setColorInterpolationMode(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the color interpolation mode. Specifies the gamma function for color interpolation. The gamma adjustment should not be applied to the alpha component, if specified. |

### setEndPoint(String) {#setendpoint}

Sets the end point.
Specifies the end point of the linear gradient.
The linear gradient brush interpolates the colors from
the start point to the end point, where the start point
represents an offset of 0, and the EndPoint represents an offset of 1.
The Offset attribute value specified in a GradientStop element
relates to the 0 and 1 offsets defined by the start point and end point.

```java
public final void setEndPoint(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the end point. Specifies the end point of the linear gradient. The linear gradient brush interpolates the colors from the start point to the end point, where the start point represents an offset of 0, and the EndPoint represents an offset of 1. The Offset attribute value specified in a GradientStop element relates to the 0 and 1 offsets defined by the start point and end point. |

### setLinearGradientBrushGradientStops(GradientStop[]) {#setlineargradientbrushgradientstops}

Specifies the linear gradient brush gradient stops.
Holds a sequence of GradientStop elements.

```java
public final void setLinearGradientBrushGradientStops(GradientStop[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | GradientStop[] | the linear gradient brush gradient stops. Holds a sequence of GradientStop elements. |

### setLinearGradientBrushTransform(Transform) {#setlineargradientbrushtransform}

Sets the linear gradient brush transform.
Describes the matrix transformation applied to the coordinate space of the brush.
The Transform property is concatenated with the current effective render
transform to yield an effective render transform local to the brush.
The start point and end point are transformed using the local effective render transform.

```java
public final void setLinearGradientBrushTransform(Transform value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Transform | the linear gradient brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The start point and end point are transformed using the local effective render transform. |

### setMappingMode(String) {#setmappingmode}

Sets the mapping mode.
Specifies that the start point and end point
are defined in the effective coordinate space
(includes the Transform attribute of the brush).

```java
public final void setMappingMode(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the mapping mode. Specifies that the start point and end point are defined in the effective coordinate space (includes the Transform attribute of the brush). |

### setOpacity(double) {#setopacity}

Sets the opacity.
Defines the uniform transparency of the linear gradient.
Values range from 0 (fully transparent) to 1 (fully opaque),
inclusive.Values outside of this range are invalid.

```java
public final void setOpacity(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the opacity. Defines the uniform transparency of the linear gradient. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid. |

### setSpreadMethod(String) {#setspreadmethod}

Sets the spread method.
Describes how the brush should fill the content
area outside of the primary, initial gradient area.
Valid values are Pad, Reflect and Repeat.

```java
public final void setSpreadMethod(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the spread method. Describes how the brush should fill the content area outside of the primary, initial gradient area. Valid values are Pad, Reflect and Repeat. |

### setStartPoint(String) {#setstartpoint}

Sets the start point.
Specifies the starting point of the linear gradient.

```java
public final void setStartPoint(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the start point. Specifies the starting point of the linear gradient. |

### setTransform(String) {#settransform}

Sets the transform.
Describes the matrix transformation applied to the coordinate space of the brush.
The Transform property on a brush is concatenated with the current effective
render transform to yield an effective render transform local to the brush.
The start point and end point are transformed using the local effective render transform.

```java
public final void setTransform(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property on a brush is concatenated with the current effective render transform to yield an effective render transform local to the brush. The start point and end point are transformed using the local effective render transform. |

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

