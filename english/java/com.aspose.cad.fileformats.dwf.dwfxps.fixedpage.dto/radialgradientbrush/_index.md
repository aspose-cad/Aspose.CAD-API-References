---
title: "RadialGradientBrush Class"
linktitle: "RadialGradientBrush"
articleTitle: "RadialGradientBrush"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto.RadialGradientBrush class. The radial gradient brush."
type: docs
weight: 260
url: "/java/com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/radialgradientbrush/"
keywords: "RadialGradientBrush, com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## RadialGradientBrush class

The radial gradient brush.

```java
public class RadialGradientBrush
```

## Constructors

| Name | Description |
| --- | --- |
| [RadialGradientBrush](#constructor)() | Initializes a new instance of the `RadialGradientBrush` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getCenter](#getcenter)() | Returns the center. Specifies the center point of the radial gradient(that is, the center of the ellipse). The radial gradient brush interpolates the colors from the gradient origin to the circumference of the ellipse. The circumference is determined by the center and the radii. |
| [getClass](#getclass)() |  |
| [getColorInterpolationMode](#getcolorinterpolationmode)() | Returns the color interpolation mode. Specifies the gamma function for color interpolation. The gamma adjustment should not be applied to the alpha component, if specified. |
| [getGradientOrigin](#getgradientorigin)() | Returns the gradient origin. Specifies the origin point of the radial gradient. |
| [getMappingMode](#getmappingmode)() | Returns the mapping mode. Specifies that center, x radius, and y radius are defined in the effective coordinate space (includes the Transform attribute of the brush). |
| [getOpacity](#getopacity)() | Returns the opacity. Defines the uniform transparency of the radial gradient. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive. Values outside of this range are invalid. |
| [getRadialGradientBrushGradientStops](#getradialgradientbrushgradientstops)() | Specifies the radial gradient brush gradient stops. Holds a sequence of GradientStop elements. |
| [getRadialGradientBrushTransform](#getradialgradientbrushtransform)() | Returns the radial gradient brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The center, gradient origin, x radius, and y radius are transformed using the local effective render transform. |
| [getRadiusX](#getradiusx)() | Returns the radius x. Specifies the radius in the x dimension of the ellipse which defines the radial gradient. |
| [getRadiusY](#getradiusy)() | Returns the radius y. Specifies the radius in the y dimension of the ellipse which defines the radial gradient. |
| [getSpreadMethod](#getspreadmethod)() | Returns the spread method. Describes how the brush should fill the content area outside of the primary, initial gradient area. Valid values are Pad, Reflect and Repeat. |
| [getTransform](#gettransform)() | Returns the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The ellipse defined by the center, gradient origin, x radius, and y radius values is transformed using the local effective render transform. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCenter](#setcenter)(String) | Sets the center. Specifies the center point of the radial gradient(that is, the center of the ellipse). The radial gradient brush interpolates the colors from the gradient origin to the circumference of the ellipse. The circumference is determined by the center and the radii. |
| [setColorInterpolationMode](#setcolorinterpolationmode)(String) | Sets the color interpolation mode. Specifies the gamma function for color interpolation. The gamma adjustment should not be applied to the alpha component, if specified. |
| [setGradientOrigin](#setgradientorigin)(String) | Sets the gradient origin. Specifies the origin point of the radial gradient. |
| [setMappingMode](#setmappingmode)(String) | Sets the mapping mode. Specifies that center, x radius, and y radius are defined in the effective coordinate space (includes the Transform attribute of the brush). |
| [setOpacity](#setopacity)(double) | Sets the opacity. Defines the uniform transparency of the radial gradient. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive. Values outside of this range are invalid. |
| [setRadialGradientBrushGradientStops](#setradialgradientbrushgradientstops)(GradientStop[]) | Specifies the radial gradient brush gradient stops. Holds a sequence of GradientStop elements. |
| [setRadialGradientBrushTransform](#setradialgradientbrushtransform)(Transform) | Sets the radial gradient brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The center, gradient origin, x radius, and y radius are transformed using the local effective render transform. |
| [setRadiusX](#setradiusx)(double) | Sets the radius x. Specifies the radius in the x dimension of the ellipse which defines the radial gradient. |
| [setRadiusY](#setradiusy)(double) | Sets the radius y. Specifies the radius in the y dimension of the ellipse which defines the radial gradient. |
| [setSpreadMethod](#setspreadmethod)(String) | Sets the spread method. Describes how the brush should fill the content area outside of the primary, initial gradient area. Valid values are Pad, Reflect and Repeat. |
| [setTransform](#settransform)(String) | Sets the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The ellipse defined by the center, gradient origin, x radius, and y radius values is transformed using the local effective render transform. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### RadialGradientBrush() {#constructor}

Initializes a new instance of the [`RadialGradientBrush`](../radialgradientbrush/) class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getCenter() {#getcenter}

Returns the center.
Specifies the center point of the radial gradient(that is, the center of the ellipse).
The radial gradient brush interpolates the colors from the gradient origin to the circumference of the ellipse.
The circumference is determined by the center and the radii.

```java
public final String getCenter()
```

**Returns:** the center. Specifies the center point of the radial gradient(that is, the center of the ellipse). The radial gradient brush interpolates the colors from the gradient origin to the circumference of the ellipse. The circumference is determined by the center and the radii.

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

### getGradientOrigin() {#getgradientorigin}

Returns the gradient origin.
Specifies the origin point of the radial gradient.

```java
public final String getGradientOrigin()
```

**Returns:** the gradient origin. Specifies the origin point of the radial gradient.

### getMappingMode() {#getmappingmode}

Returns the mapping mode.
Specifies that center, x radius, and y radius are defined in
the effective coordinate space (includes the Transform attribute of the brush).

```java
public final String getMappingMode()
```

**Returns:** the mapping mode. Specifies that center, x radius, and y radius are defined in the effective coordinate space (includes the Transform attribute of the brush).

### getOpacity() {#getopacity}

Returns the opacity.
Defines the uniform transparency of the radial gradient.
Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.
Values outside of this range are invalid.

```java
public final double getOpacity()
```

**Returns:** the opacity. Defines the uniform transparency of the radial gradient. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive. Values outside of this range are invalid.

### getRadialGradientBrushGradientStops() {#getradialgradientbrushgradientstops}

Specifies the radial gradient brush gradient stops.
Holds a sequence of GradientStop elements.

```java
public final GradientStop[] getRadialGradientBrushGradientStops()
```

**Returns:** the radial gradient brush gradient stops. Holds a sequence of GradientStop elements.

### getRadialGradientBrushTransform() {#getradialgradientbrushtransform}

Returns the radial gradient brush transform.
Describes the matrix transformation applied to the coordinate space of the brush.
The Transform property is concatenated with the current effective render transform
to yield an effective render transform local to the brush. The center, gradient origin,
x radius, and y radius are transformed using the local effective render transform.

```java
public final Transform getRadialGradientBrushTransform()
```

**Returns:** the radial gradient brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The center, gradient origin, x radius, and y radius are transformed using the local effective render transform.

### getRadiusX() {#getradiusx}

Returns the radius x.
Specifies the radius in the x dimension of the ellipse which defines the radial gradient.

```java
public final double getRadiusX()
```

**Returns:** the radius x. Specifies the radius in the x dimension of the ellipse which defines the radial gradient.

### getRadiusY() {#getradiusy}

Returns the radius y.
Specifies the radius in the y dimension of the ellipse which defines the radial gradient.

```java
public final double getRadiusY()
```

**Returns:** the radius y. Specifies the radius in the y dimension of the ellipse which defines the radial gradient.

### getSpreadMethod() {#getspreadmethod}

Returns the spread method.
Describes how the brush should fill the content area outside of the primary,
initial gradient area. Valid values are Pad, Reflect and Repeat.

```java
public final String getSpreadMethod()
```

**Returns:** the spread method. Describes how the brush should fill the content area outside of the primary, initial gradient area. Valid values are Pad, Reflect and Repeat.

### getTransform() {#gettransform}

Returns the transform.
Describes the matrix transformation applied to the coordinate space of the brush.
The Transform property is concatenated with the current effective render transform
to yield an effective render transform local to the brush.
The ellipse defined by the center, gradient origin, x radius,
and y radius values is transformed using the local effective render transform.

```java
public final String getTransform()
```

**Returns:** the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The ellipse defined by the center, gradient origin, x radius, and y radius values is transformed using the local effective render transform.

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

### setCenter(String) {#setcenter}

Sets the center.
Specifies the center point of the radial gradient(that is, the center of the ellipse).
The radial gradient brush interpolates the colors from the gradient origin to the circumference of the ellipse.
The circumference is determined by the center and the radii.

```java
public final void setCenter(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the center. Specifies the center point of the radial gradient(that is, the center of the ellipse). The radial gradient brush interpolates the colors from the gradient origin to the circumference of the ellipse. The circumference is determined by the center and the radii. |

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

### setGradientOrigin(String) {#setgradientorigin}

Sets the gradient origin.
Specifies the origin point of the radial gradient.

```java
public final void setGradientOrigin(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the gradient origin. Specifies the origin point of the radial gradient. |

### setMappingMode(String) {#setmappingmode}

Sets the mapping mode.
Specifies that center, x radius, and y radius are defined in
the effective coordinate space (includes the Transform attribute of the brush).

```java
public final void setMappingMode(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the mapping mode. Specifies that center, x radius, and y radius are defined in the effective coordinate space (includes the Transform attribute of the brush). |

### setOpacity(double) {#setopacity}

Sets the opacity.
Defines the uniform transparency of the radial gradient.
Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.
Values outside of this range are invalid.

```java
public final void setOpacity(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the opacity. Defines the uniform transparency of the radial gradient. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive. Values outside of this range are invalid. |

### setRadialGradientBrushGradientStops(GradientStop[]) {#setradialgradientbrushgradientstops}

Specifies the radial gradient brush gradient stops.
Holds a sequence of GradientStop elements.

```java
public final void setRadialGradientBrushGradientStops(GradientStop[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | GradientStop[] | the radial gradient brush gradient stops. Holds a sequence of GradientStop elements. |

### setRadialGradientBrushTransform(Transform) {#setradialgradientbrushtransform}

Sets the radial gradient brush transform.
Describes the matrix transformation applied to the coordinate space of the brush.
The Transform property is concatenated with the current effective render transform
to yield an effective render transform local to the brush. The center, gradient origin,
x radius, and y radius are transformed using the local effective render transform.

```java
public final void setRadialGradientBrushTransform(Transform value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Transform | the radial gradient brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The center, gradient origin, x radius, and y radius are transformed using the local effective render transform. |

### setRadiusX(double) {#setradiusx}

Sets the radius x.
Specifies the radius in the x dimension of the ellipse which defines the radial gradient.

```java
public final void setRadiusX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the radius x. Specifies the radius in the x dimension of the ellipse which defines the radial gradient. |

### setRadiusY(double) {#setradiusy}

Sets the radius y.
Specifies the radius in the y dimension of the ellipse which defines the radial gradient.

```java
public final void setRadiusY(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the radius y. Specifies the radius in the y dimension of the ellipse which defines the radial gradient. |

### setSpreadMethod(String) {#setspreadmethod}

Sets the spread method.
Describes how the brush should fill the content area outside of the primary,
initial gradient area. Valid values are Pad, Reflect and Repeat.

```java
public final void setSpreadMethod(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the spread method. Describes how the brush should fill the content area outside of the primary, initial gradient area. Valid values are Pad, Reflect and Repeat. |

### setTransform(String) {#settransform}

Sets the transform.
Describes the matrix transformation applied to the coordinate space of the brush.
The Transform property is concatenated with the current effective render transform
to yield an effective render transform local to the brush.
The ellipse defined by the center, gradient origin, x radius,
and y radius values is transformed using the local effective render transform.

```java
public final void setTransform(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The ellipse defined by the center, gradient origin, x radius, and y radius values is transformed using the local effective render transform. |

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

