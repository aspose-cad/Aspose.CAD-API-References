---
title: "VisualBrush Class"
linktitle: "VisualBrush"
articleTitle: "VisualBrush"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto.VisualBrush class. The visual brush. The VisualBrush element is used to fill a region with a drawing. The..."
type: docs
weight: 370
url: "/java/com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/visualbrush/"
keywords: "VisualBrush, com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## VisualBrush class

The visual brush.
The VisualBrush element is used to fill a region with a drawing.
The drawing can be specified as either a VisualBrush.[Visual](../visual/) property element or as a resource reference.
Drawing content can include exactly one [Canvas](../canvas/), [Path](../path/), or [Glyphs](../glyphs/) element and that element’s child and descendant elements.

```java
public class VisualBrush
```

## Constructors

| Name | Description |
| --- | --- |
| [VisualBrush](#constructor)() | Initializes a new instance of the `VisualBrush` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getOpacity](#getopacity)() | Returns the opacity. Defines the uniform transparency of the brush fill. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid. |
| [getTileMode](#gettilemode)() | Returns the tile mode. Specifies how contents will be tiled in the filled region. Valid values are None, Tile, FlipX, FlipY, and FlipXY. |
| [getTransform](#gettransform)() | Returns the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using that local effective render transform. |
| [getViewbox](#getviewbox)() | Returns the view box. Specifies the position and dimensions of the brush's source content. Specifies four comma separated real numbers (x, y, Width, Height), where width and height are non-negative. The view box defines the default coordinate system for the element specified in the VisualBrush.Visual property element. The corners of the view box are mapped to the corners of the viewport, thereby providing the default clipping and transform for the brush’s source content. |
| [getViewboxUnits](#getviewboxunits)() | Returns the view box units. Specifies the relationship of the view box coordinates to the containing coordinate space. |
| [getViewport](#getviewport)() | Returns the viewport. Specifies the region in the containing coordinate space of the prime brush tile that is (possibly repeatedly) applied to fill the region to which the brush is applied. Specifies four comma-separated real numbers(x, y, Width, Height), where width and height are non-negative. The alignment of the brush pattern is controlled by adjusting the x and y values. |
| [getViewportUnits](#getviewportunits)() | Returns the viewport units. Specifies the relationship of the viewport coordinates to the containing coordinate space. |
| [getVisual](#getvisual)() | Returns the visual. Specifies resource reference to a Path, Glyphs, or Canvas element defined in a resource dictionary and used to draw the brush’s source content. |
| [getVisualBrushTransform](#getvisualbrushtransform)() | Returns the visual brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using the local effective render transform. |
| [getVisualBrushVisual](#getvisualbrushvisual)() | Returns the visual brush visual. Specifies a Path element, Glyphs element, or Canvas element used to draw the brush’s source contents. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setOpacity](#setopacity)(double) | Sets the opacity. Defines the uniform transparency of the brush fill. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid. |
| [setTileMode](#settilemode)(String) | Sets the tile mode. Specifies how contents will be tiled in the filled region. Valid values are None, Tile, FlipX, FlipY, and FlipXY. |
| [setTransform](#settransform)(String) | Sets the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using that local effective render transform. |
| [setViewbox](#setviewbox)(String) | Sets the view box. Specifies the position and dimensions of the brush's source content. Specifies four comma separated real numbers (x, y, Width, Height), where width and height are non-negative. The view box defines the default coordinate system for the element specified in the VisualBrush.Visual property element. The corners of the view box are mapped to the corners of the viewport, thereby providing the default clipping and transform for the brush’s source content. |
| [setViewboxUnits](#setviewboxunits)(String) | Sets the view box units. Specifies the relationship of the view box coordinates to the containing coordinate space. |
| [setViewport](#setviewport)(String) | Sets the viewport. Specifies the region in the containing coordinate space of the prime brush tile that is (possibly repeatedly) applied to fill the region to which the brush is applied. Specifies four comma-separated real numbers(x, y, Width, Height), where width and height are non-negative. The alignment of the brush pattern is controlled by adjusting the x and y values. |
| [setViewportUnits](#setviewportunits)(String) | Sets the viewport units. Specifies the relationship of the viewport coordinates to the containing coordinate space. |
| [setVisual](#setvisual)(String) | Sets the visual. Specifies resource reference to a Path, Glyphs, or Canvas element defined in a resource dictionary and used to draw the brush’s source content. |
| [setVisualBrushTransform](#setvisualbrushtransform)(Transform) | Sets the visual brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using the local effective render transform. |
| [setVisualBrushVisual](#setvisualbrushvisual)(Visual) | Sets the visual brush visual. Specifies a Path element, Glyphs element, or Canvas element used to draw the brush’s source contents. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### VisualBrush() {#constructor}

Initializes a new instance of the [`VisualBrush`](../visualbrush/) class.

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
The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush.
The viewport for the brush is transformed using that local effective render transform.

```java
public final String getTransform()
```

**Returns:** the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using that local effective render transform.

### getViewbox() {#getviewbox}

Returns the view box.
Specifies the position and dimensions of the brush's source content.
Specifies four comma separated real numbers (x, y, Width, Height), where width and height are non-negative.
The view box defines the default coordinate system for the element specified in the VisualBrush.Visual property element.
The corners of the view box are mapped to the corners of the viewport, thereby providing the default clipping and transform for the brush’s source content.

```java
public final String getViewbox()
```

**Returns:** the view box. Specifies the position and dimensions of the brush's source content. Specifies four comma separated real numbers (x, y, Width, Height), where width and height are non-negative. The view box defines the default coordinate system for the element specified in the VisualBrush.Visual property element. The corners of the view box are mapped to the corners of the viewport, thereby providing the default clipping and transform for the brush’s source content.

### getViewboxUnits() {#getviewboxunits}

Returns the view box units.
Specifies the relationship of the view box coordinates to the containing coordinate space.

```java
public final String getViewboxUnits()
```

**Returns:** the view box units. Specifies the relationship of the view box coordinates to the containing coordinate space.

### getViewport() {#getviewport}

Returns the viewport.
Specifies the region in the containing coordinate space of the prime brush tile that is
(possibly repeatedly) applied to fill the region to which the brush is applied.
Specifies four comma-separated real numbers(x, y, Width, Height), where width and height are non-negative.
The alignment of the brush pattern is controlled by adjusting the x and y values.

```java
public final String getViewport()
```

**Returns:** the viewport. Specifies the region in the containing coordinate space of the prime brush tile that is (possibly repeatedly) applied to fill the region to which the brush is applied. Specifies four comma-separated real numbers(x, y, Width, Height), where width and height are non-negative. The alignment of the brush pattern is controlled by adjusting the x and y values.

### getViewportUnits() {#getviewportunits}

Returns the viewport units.
Specifies the relationship of the viewport coordinates to the containing coordinate space.

```java
public final String getViewportUnits()
```

**Returns:** the viewport units. Specifies the relationship of the viewport coordinates to the containing coordinate space.

### getVisual() {#getvisual}

Returns the visual.
Specifies resource reference to a Path, Glyphs, or Canvas element defined in a resource dictionary and used to draw the brush’s source content.

```java
public final String getVisual()
```

**Returns:** the visual. Specifies resource reference to a Path, Glyphs, or Canvas element defined in a resource dictionary and used to draw the brush’s source content.

### getVisualBrushTransform() {#getvisualbrushtransform}

Returns the visual brush transform.
Describes the matrix transformation applied to the coordinate space of the brush.
The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush.
The viewport for the brush is transformed using the local effective render transform.

```java
public final Transform getVisualBrushTransform()
```

**Returns:** the visual brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using the local effective render transform.

### getVisualBrushVisual() {#getvisualbrushvisual}

Returns the visual brush visual.
Specifies a Path element, Glyphs element, or Canvas element used to draw the brush’s source contents.

```java
public final Visual getVisualBrushVisual()
```

**Returns:** the visual brush visual. Specifies a Path element, Glyphs element, or Canvas element used to draw the brush’s source contents.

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
The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush.
The viewport for the brush is transformed using that local effective render transform.

```java
public final void setTransform(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using that local effective render transform. |

### setViewbox(String) {#setviewbox}

Sets the view box.
Specifies the position and dimensions of the brush's source content.
Specifies four comma separated real numbers (x, y, Width, Height), where width and height are non-negative.
The view box defines the default coordinate system for the element specified in the VisualBrush.Visual property element.
The corners of the view box are mapped to the corners of the viewport, thereby providing the default clipping and transform for the brush’s source content.

```java
public final void setViewbox(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the view box. Specifies the position and dimensions of the brush's source content. Specifies four comma separated real numbers (x, y, Width, Height), where width and height are non-negative. The view box defines the default coordinate system for the element specified in the VisualBrush.Visual property element. The corners of the view box are mapped to the corners of the viewport, thereby providing the default clipping and transform for the brush’s source content. |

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
Specifies the region in the containing coordinate space of the prime brush tile that is
(possibly repeatedly) applied to fill the region to which the brush is applied.
Specifies four comma-separated real numbers(x, y, Width, Height), where width and height are non-negative.
The alignment of the brush pattern is controlled by adjusting the x and y values.

```java
public final void setViewport(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the viewport. Specifies the region in the containing coordinate space of the prime brush tile that is (possibly repeatedly) applied to fill the region to which the brush is applied. Specifies four comma-separated real numbers(x, y, Width, Height), where width and height are non-negative. The alignment of the brush pattern is controlled by adjusting the x and y values. |

### setViewportUnits(String) {#setviewportunits}

Sets the viewport units.
Specifies the relationship of the viewport coordinates to the containing coordinate space.

```java
public final void setViewportUnits(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the viewport units. Specifies the relationship of the viewport coordinates to the containing coordinate space. |

### setVisual(String) {#setvisual}

Sets the visual.
Specifies resource reference to a Path, Glyphs, or Canvas element defined in a resource dictionary and used to draw the brush’s source content.

```java
public final void setVisual(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the visual. Specifies resource reference to a Path, Glyphs, or Canvas element defined in a resource dictionary and used to draw the brush’s source content. |

### setVisualBrushTransform(Transform) {#setvisualbrushtransform}

Sets the visual brush transform.
Describes the matrix transformation applied to the coordinate space of the brush.
The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush.
The viewport for the brush is transformed using the local effective render transform.

```java
public final void setVisualBrushTransform(Transform value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Transform | the visual brush transform. Describes the matrix transformation applied to the coordinate space of the brush. The Transform property is concatenated with the current effective render transform to yield an effective render transform local to the brush. The viewport for the brush is transformed using the local effective render transform. |

### setVisualBrushVisual(Visual) {#setvisualbrushvisual}

Sets the visual brush visual.
Specifies a Path element, Glyphs element, or Canvas element used to draw the brush’s source contents.

```java
public final void setVisualBrushVisual(Visual value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Visual | the visual brush visual. Specifies a Path element, Glyphs element, or Canvas element used to draw the brush’s source contents. |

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

