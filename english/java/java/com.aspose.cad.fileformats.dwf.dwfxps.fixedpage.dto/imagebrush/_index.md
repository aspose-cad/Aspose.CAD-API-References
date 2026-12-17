---
title: "ImageBrush Class"
linktitle: "ImageBrush"
articleTitle: "ImageBrush"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto.ImageBrush class. The image brush. The ImageBrush element is used to fill a region with an image. The ima..."
type: docs
weight: 140
url: "/java/com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/imagebrush/"
keywords: "ImageBrush, com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ImageBrush class

The image brush.
The ImageBrush element is used to fill a region with an image.
The image is defined in a coordinate space specified by the resolution of the image.
The image MUST refer to a JPEG, PNG, TIFF, or JPEG XR image part within the document package.

```java
public class ImageBrush
```

## Constructors

| Name | Description |
| --- | --- |
| [ImageBrush](#constructor)() | Initializes a new instance of the `ImageBrush` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getImageBrushTransform](#getimagebrushtransform)() | Returns the image brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using the local effective render transform. |
| [getImageSource](#getimagesource)() | Returns the image source. Specifies the URI of an image resource or a combination of the URI of an image resource a color profile resource. The URI MUST refer to parts in the package. |
| [getOpacity](#getopacity)() | Returns the opacity. Defines the uniform transparency of the brush fill. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid. |
| [getTileMode](#gettilemode)() | Returns the tile mode. Specifies how contents will be tiled in the filled region. Valid values are None, Tile, FlipX, FlipY, and FlipXY. |
| [getTransform](#gettransform)() | Returns the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using the local effective render transform. |
| [getViewbox](#getviewbox)() | Returns the view box. Specifies the position and dimensions of the brush's source content. Specifies four comma separated real numbers(x, y, width, height), where width and height are non-negative. The dimensions specified are relative to the image’s physical dimensions expressed in units of 1/96". The corners of the view box are mapped to the corners of the viewport, thereby providing the default clipping and transform for the brush’s source content. |
| [getViewboxUnits](#getviewboxunits)() | Returns the view box units. Specifies the relationship of the view box coordinates to the containing coordinate space. |
| [getViewport](#getviewport)() | Returns the viewport. Specifies the region in the containing coordinate space of the prime brush tile that is (possibly repeatedly) applied to fill the region to which the brush is applied. Specifies four comma-separated real numbers(x, y, width, height), where width and height are non-negative.The alignment of the brush pattern is controlled by adjusting the x and y values. |
| [getViewportUnits](#getviewportunits)() | Returns the viewport units. Specifies the relationship of the viewport coordinates to the containing coordinate space. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setImageBrushTransform](#setimagebrushtransform)(Transform) | Sets the image brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using the local effective render transform. |
| [setImageSource](#setimagesource)(String) | Sets the image source. Specifies the URI of an image resource or a combination of the URI of an image resource a color profile resource. The URI MUST refer to parts in the package. |
| [setOpacity](#setopacity)(double) | Sets the opacity. Defines the uniform transparency of the brush fill. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid. |
| [setTileMode](#settilemode)(String) | Sets the tile mode. Specifies how contents will be tiled in the filled region. Valid values are None, Tile, FlipX, FlipY, and FlipXY. |
| [setTransform](#settransform)(String) | Sets the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using the local effective render transform. |
| [setViewbox](#setviewbox)(String) | Sets the view box. Specifies the position and dimensions of the brush's source content. Specifies four comma separated real numbers(x, y, width, height), where width and height are non-negative. The dimensions specified are relative to the image’s physical dimensions expressed in units of 1/96". The corners of the view box are mapped to the corners of the viewport, thereby providing the default clipping and transform for the brush’s source content. |
| [setViewboxUnits](#setviewboxunits)(String) | Sets the view box units. Specifies the relationship of the view box coordinates to the containing coordinate space. |
| [setViewport](#setviewport)(String) | Sets the viewport. Specifies the region in the containing coordinate space of the prime brush tile that is (possibly repeatedly) applied to fill the region to which the brush is applied. Specifies four comma-separated real numbers(x, y, width, height), where width and height are non-negative.The alignment of the brush pattern is controlled by adjusting the x and y values. |
| [setViewportUnits](#setviewportunits)(String) | Sets the viewport units. Specifies the relationship of the viewport coordinates to the containing coordinate space. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### ImageBrush() {#constructor}

Initializes a new instance of the [`ImageBrush`](../imagebrush/) class.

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

### getImageBrushTransform() {#getimagebrushtransform}

Returns the image brush transform.
Describes the matrix transformation applied to the coordinate space of the brush.
The Transform property is concatenated with the current effective render
transform to yield an effective render transform local to the brush.
The viewport for the brush is transformed using the local effective render transform.

```java
public final Transform getImageBrushTransform()
```

**Returns:** the image brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using the local effective render transform.

### getImageSource() {#getimagesource}

Returns the image source.
Specifies the URI of an image resource or a combination of the URI
of an image resource a color profile resource.
The URI MUST refer to parts in the package.

```java
public final String getImageSource()
```

**Returns:** the image source. Specifies the URI of an image resource or a combination of the URI of an image resource a color profile resource. The URI MUST refer to parts in the package.

### getOpacity() {#getopacity}

Returns the opacity.
Defines the uniform transparency of the brush fill.
Values range from 0 (fully transparent) to 1 (fully opaque),
inclusive.Values outside of this range are invalid.

```java
public final double getOpacity()
```

**Returns:** the opacity. Defines the uniform transparency of the brush fill. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid.

### getTileMode() {#gettilemode}

Returns the tile mode.
Specifies how contents will be tiled in the filled region.
Valid values are None, Tile, FlipX, FlipY, and FlipXY.

```java
public final String getTileMode()
```

**Returns:** the tile mode. Specifies how contents will be tiled in the filled region. Valid values are None, Tile, FlipX, FlipY, and FlipXY.

### getTransform() {#gettransform}

Returns the transform.
Describes the matrix transformation applied to the coordinate space of the brush.
The Transform property is concatenated with the current effective render
transform to yield an effective render transform local to the brush.
The viewport for the brush is transformed using the local effective render transform.

```java
public final String getTransform()
```

**Returns:** the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using the local effective render transform.

### getViewbox() {#getviewbox}

Returns the view box.
Specifies the position and dimensions of the brush's source content.
Specifies four comma separated real numbers(x, y, width, height),
where width and height are non-negative.
The dimensions specified are relative to the image’s physical dimensions expressed in units of 1/96".
The corners of the view box are mapped to the corners of the viewport,
thereby providing the default clipping and transform for the brush’s source content.

```java
public final String getViewbox()
```

**Returns:** the view box. Specifies the position and dimensions of the brush's source content. Specifies four comma separated real numbers(x, y, width, height), where width and height are non-negative. The dimensions specified are relative to the image’s physical dimensions expressed in units of 1/96". The corners of the view box are mapped to the corners of the viewport, thereby providing the default clipping and transform for the brush’s source content.

### getViewboxUnits() {#getviewboxunits}

Returns the view box units.
Specifies the relationship of the view box coordinates to the containing coordinate space.

```java
public final String getViewboxUnits()
```

**Returns:** the view box units. Specifies the relationship of the view box coordinates to the containing coordinate space.

### getViewport() {#getviewport}

Returns the viewport.
Specifies the region in the containing coordinate space of
the prime brush tile that is (possibly repeatedly) applied
to fill the region to which the brush is applied.
Specifies four comma-separated real numbers(x, y, width, height),
where width and height are non-negative.The alignment of
the brush pattern is controlled by adjusting the x and y values.

```java
public final String getViewport()
```

**Returns:** the viewport. Specifies the region in the containing coordinate space of the prime brush tile that is (possibly repeatedly) applied to fill the region to which the brush is applied. Specifies four comma-separated real numbers(x, y, width, height), where width and height are non-negative.The alignment of the brush pattern is controlled by adjusting the x and y values.

### getViewportUnits() {#getviewportunits}

Returns the viewport units.
Specifies the relationship of the viewport coordinates to the containing coordinate space.

```java
public final String getViewportUnits()
```

**Returns:** the viewport units. Specifies the relationship of the viewport coordinates to the containing coordinate space.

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

### setImageBrushTransform(Transform) {#setimagebrushtransform}

Sets the image brush transform.
Describes the matrix transformation applied to the coordinate space of the brush.
The Transform property is concatenated with the current effective render
transform to yield an effective render transform local to the brush.
The viewport for the brush is transformed using the local effective render transform.

```java
public final void setImageBrushTransform(Transform value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Transform | the image brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using the local effective render transform. |

### setImageSource(String) {#setimagesource}

Sets the image source.
Specifies the URI of an image resource or a combination of the URI
of an image resource a color profile resource.
The URI MUST refer to parts in the package.

```java
public final void setImageSource(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the image source. Specifies the URI of an image resource or a combination of the URI of an image resource a color profile resource. The URI MUST refer to parts in the package. |

### setOpacity(double) {#setopacity}

Sets the opacity.
Defines the uniform transparency of the brush fill.
Values range from 0 (fully transparent) to 1 (fully opaque),
inclusive.Values outside of this range are invalid.

```java
public final void setOpacity(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the opacity. Defines the uniform transparency of the brush fill. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid. |

### setTileMode(String) {#settilemode}

Sets the tile mode.
Specifies how contents will be tiled in the filled region.
Valid values are None, Tile, FlipX, FlipY, and FlipXY.

```java
public final void setTileMode(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the tile mode. Specifies how contents will be tiled in the filled region. Valid values are None, Tile, FlipX, FlipY, and FlipXY. |

### setTransform(String) {#settransform}

Sets the transform.
Describes the matrix transformation applied to the coordinate space of the brush.
The Transform property is concatenated with the current effective render
transform to yield an effective render transform local to the brush.
The viewport for the brush is transformed using the local effective render transform.

```java
public final void setTransform(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using the local effective render transform. |

### setViewbox(String) {#setviewbox}

Sets the view box.
Specifies the position and dimensions of the brush's source content.
Specifies four comma separated real numbers(x, y, width, height),
where width and height are non-negative.
The dimensions specified are relative to the image’s physical dimensions expressed in units of 1/96".
The corners of the view box are mapped to the corners of the viewport,
thereby providing the default clipping and transform for the brush’s source content.

```java
public final void setViewbox(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the view box. Specifies the position and dimensions of the brush's source content. Specifies four comma separated real numbers(x, y, width, height), where width and height are non-negative. The dimensions specified are relative to the image’s physical dimensions expressed in units of 1/96". The corners of the view box are mapped to the corners of the viewport, thereby providing the default clipping and transform for the brush’s source content. |

### setViewboxUnits(String) {#setviewboxunits}

Sets the view box units.
Specifies the relationship of the view box coordinates to the containing coordinate space.

```java
public final void setViewboxUnits(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the view box units. Specifies the relationship of the view box coordinates to the containing coordinate space. |

### setViewport(String) {#setviewport}

Sets the viewport.
Specifies the region in the containing coordinate space of
the prime brush tile that is (possibly repeatedly) applied
to fill the region to which the brush is applied.
Specifies four comma-separated real numbers(x, y, width, height),
where width and height are non-negative.The alignment of
the brush pattern is controlled by adjusting the x and y values.

```java
public final void setViewport(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the viewport. Specifies the region in the containing coordinate space of the prime brush tile that is (possibly repeatedly) applied to fill the region to which the brush is applied. Specifies four comma-separated real numbers(x, y, width, height), where width and height are non-negative.The alignment of the brush pattern is controlled by adjusting the x and y values. |

### setViewportUnits(String) {#setviewportunits}

Sets the viewport units.
Specifies the relationship of the viewport coordinates to the containing coordinate space.

```java
public final void setViewportUnits(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the viewport units. Specifies the relationship of the viewport coordinates to the containing coordinate space. |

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

