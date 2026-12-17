---
title: "Path Class"
linktitle: "Path"
articleTitle: "Path"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto.Path class. The path. Defines a single graphical effect to be rendered to the page. It paints a geometry ..."
type: docs
weight: 200
url: "/java/com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/path/"
keywords: "Path, com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Path class

The path.
Defines a single graphical effect to be rendered to the page.
It paints a geometry with a brush and draws a stroke around it.

```java
public class Path
```

## Constructors

| Name | Description |
| --- | --- |
| [Path](#constructor)() | Initializes a new instance of the `Path` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAutomationPropertiesHelpText](#getautomationpropertieshelptext)() | Returns the automation properties help text. A detailed description of the Path for accessibility purposes, particularly if filled with an ImageBrush. |
| [getAutomationPropertiesName](#getautomationpropertiesname)() | Returns the automation properties name. A brief description of the Path for accessibility purposes, particularly if filled with an ImageBrush. |
| [getClass](#getclass)() |  |
| [getClip](#getclip)() | Returns the clip. Limits the rendered region of the element. |
| [getData](#getdata)() | Returns the data. Describes the geometry of the path. |
| [getFill](#getfill)() | Returns the fill. Describes the brush used to paint the geometry specified by the Data property of the path. |
| [getFixedPageNavigateUri](#getfixedpagenavigateuri)() | Returns the fixed page navigate uri. Associates a hyperlink URI with the element. May be a relative reference or a URI that addresses a resource that is internal to or external to the package. |
| [getLanguage](#getlanguage)() | Returns the language. Specifies the default language used for the current element and for any child or descendant elements. The language is specified according to RFC 3066. |
| [getName](#getname)() | Returns the name. Contains a string value that identifies the current element as a named, addressable point in the document for the purpose of hyperlinking. |
| [getOpacity](#getopacity)() | Returns the opacity. Defines the uniform transparency of the path element. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid. |
| [getOpacityMask](#getopacitymask)() | Returns the opacity mask. Specifies a mask of alpha values that is applied to the path in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |
| [getPathClip](#getpathclip)() | Returns the path clip. Limits the rendered region of the element. |
| [getPathData](#getpathdata)() | Returns the path data. Describes the geometry of the path. |
| [getPathFill](#getpathfill)() | Returns the path fill. Describes the brush used to paint the geometry specified by the Data property of the path. |
| [getPathOpacityMask](#getpathopacitymask)() | Returns the path opacity mask. Specifies the mask of alpha values that is applied to the path in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |
| [getPathRenderTransform](#getpathrendertransform)() | Returns the path render transform. Establishes a new coordinate frame for all attributes of the path and for all child elements of the path, such as the geometry defined by the Path.Data property element. |
| [getPathStroke](#getpathstroke)() | Returns the path stroke. Specifies the brush used to draw the stroke. |
| [getRenderTransform](#getrendertransform)() | Returns the render transform. Establishes a new coordinate frame for all attributes of the path and for all child elements of the path, such as the geometry defined by the Path.Data property element. |
| [getSnapsToDevicePixels](#getsnapstodevicepixels)() | Returns a value indicating whether snaps to device pixels. On Anti-aliasing consumers controls if control points snap to the nearest device pixels. Valid values are ‘false’ and ‘true’. Consumers MAY ignore this attribute. |
| [getSnapsToDevicePixelsSpecified](#getsnapstodevicepixelsspecified)() | Returns a value indicating whether snaps to device pixels specified. |
| [getStroke](#getstroke)() | Returns the stroke. Specifies the brush used to draw the stroke. |
| [getStrokeDashArray](#getstrokedasharray)() | Returns the stroke dash array. Specifies the length of dashes and gaps of the outline stroke. These values are specified as multiples of the stroke thickness as a space-separated list with an even number of non-negative values. When a stroke is drawn, the dashes and gaps specified by these values are repeated to cover the length of the stroke. If this attribute is omitted, the stroke is drawn solid, without any gaps. |
| [getStrokeDashCap](#getstrokedashcap)() | Returns the stroke dash cap. Specifies how the ends of each dash are drawn. Valid values are Flat, Round, Square, and Triangle. |
| [getStrokeDashOffset](#getstrokedashoffset)() | Returns the stroke dash offset. Adjusts the start point for repeating the dash array pattern. If this value is omitted, the dash array aligns with the origin of the stroke. Values are specified as multiples of the stroke thickness. |
| [getStrokeEndLineCap](#getstrokeendlinecap)() | Returns the stroke end line cap. Defines the shape of the end of the last dash in a stroke. Valid values are Flat, Square, Round, and Triangle. |
| [getStrokeLineJoin](#getstrokelinejoin)() | Returns the stroke line join. Specifies how a stroke is drawn at a corner of a path. Valid values are Miter, Bevel, and Round. If Miter is selected, the value of StrokeMiterLimit is used in drawing the stroke. |
| [getStrokeMiterLimit](#getstrokemiterlimit)() | Returns the stroke miter limit. The ratio between the maximum miter length and half of the stroke thickness. This value is significant only if the StrokeLineJoin attribute specifies Miter. |
| [getStrokeStartLineCap](#getstrokestartlinecap)() | Returns the stroke start line cap. Defines the shape of the beginning of the first dash in a stroke. Valid values are Flat, Square, Round, and Triangle. |
| [getStrokeThickness](#getstrokethickness)() | Returns the stroke thickness. Specifies the thickness of a stroke, in units of the effective coordinate space(includes the path's render transform). The stroke is drawn on top of the boundary of the geometry specified by the Path element’s Data property. Half of the StrokeThickness extends outside of the geometry specified by the Data property |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAutomationPropertiesHelpText](#setautomationpropertieshelptext)(String) | Sets the automation properties help text. A detailed description of the Path for accessibility purposes, particularly if filled with an ImageBrush. |
| [setAutomationPropertiesName](#setautomationpropertiesname)(String) | Sets the automation properties name. A brief description of the Path for accessibility purposes, particularly if filled with an ImageBrush. |
| [setClip](#setclip)(String) | Sets the clip. Limits the rendered region of the element. |
| [setData](#setdata)(String) | Sets the data. Describes the geometry of the path. |
| [setFill](#setfill)(String) | Sets the fill. Describes the brush used to paint the geometry specified by the Data property of the path. |
| [setFixedPageNavigateUri](#setfixedpagenavigateuri)(String) | Sets the fixed page navigate uri. Associates a hyperlink URI with the element. May be a relative reference or a URI that addresses a resource that is internal to or external to the package. |
| [setLanguage](#setlanguage)(String) | Sets the language. Specifies the default language used for the current element and for any child or descendant elements. The language is specified according to RFC 3066. |
| [setName](#setname)(String) | Sets the name. Contains a string value that identifies the current element as a named, addressable point in the document for the purpose of hyperlinking. |
| [setOpacity](#setopacity)(double) | Sets the opacity. Defines the uniform transparency of the path element. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid. |
| [setOpacityMask](#setopacitymask)(String) | Sets the opacity mask. Specifies a mask of alpha values that is applied to the path in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |
| [setPathClip](#setpathclip)(Geometry) | Sets the path clip. Limits the rendered region of the element. |
| [setPathData](#setpathdata)(Geometry) | Sets the path data. Describes the geometry of the path. |
| [setPathFill](#setpathfill)(Brush) | Sets the path fill. Describes the brush used to paint the geometry specified by the Data property of the path. |
| [setPathOpacityMask](#setpathopacitymask)(Brush) | Sets the path opacity mask. Specifies the mask of alpha values that is applied to the path in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |
| [setPathRenderTransform](#setpathrendertransform)(Transform) | Sets the path render transform. Establishes a new coordinate frame for all attributes of the path and for all child elements of the path, such as the geometry defined by the Path.Data property element. |
| [setPathStroke](#setpathstroke)(Brush) | Sets the path stroke. Specifies the brush used to draw the stroke. |
| [setRenderTransform](#setrendertransform)(String) | Sets the render transform. Establishes a new coordinate frame for all attributes of the path and for all child elements of the path, such as the geometry defined by the Path.Data property element. |
| [setSnapsToDevicePixels](#setsnapstodevicepixels)(boolean) | Sets a value indicating whether snaps to device pixels. On Anti-aliasing consumers controls if control points snap to the nearest device pixels. Valid values are ‘false’ and ‘true’. Consumers MAY ignore this attribute. |
| [setSnapsToDevicePixelsSpecified](#setsnapstodevicepixelsspecified)(boolean) | Sets a value indicating whether snaps to device pixels specified. |
| [setStroke](#setstroke)(String) | Sets the stroke. Specifies the brush used to draw the stroke. |
| [setStrokeDashArray](#setstrokedasharray)(String) | Sets the stroke dash array. Specifies the length of dashes and gaps of the outline stroke. These values are specified as multiples of the stroke thickness as a space-separated list with an even number of non-negative values. When a stroke is drawn, the dashes and gaps specified by these values are repeated to cover the length of the stroke. If this attribute is omitted, the stroke is drawn solid, without any gaps. |
| [setStrokeDashCap](#setstrokedashcap)(String) | Sets the stroke dash cap. Specifies how the ends of each dash are drawn. Valid values are Flat, Round, Square, and Triangle. |
| [setStrokeDashOffset](#setstrokedashoffset)(double) | Sets the stroke dash offset. Adjusts the start point for repeating the dash array pattern. If this value is omitted, the dash array aligns with the origin of the stroke. Values are specified as multiples of the stroke thickness. |
| [setStrokeEndLineCap](#setstrokeendlinecap)(String) | Sets the stroke end line cap. Defines the shape of the end of the last dash in a stroke. Valid values are Flat, Square, Round, and Triangle. |
| [setStrokeLineJoin](#setstrokelinejoin)(String) | Sets the stroke line join. Specifies how a stroke is drawn at a corner of a path. Valid values are Miter, Bevel, and Round. If Miter is selected, the value of StrokeMiterLimit is used in drawing the stroke. |
| [setStrokeMiterLimit](#setstrokemiterlimit)(double) | Sets the stroke miter limit. The ratio between the maximum miter length and half of the stroke thickness. This value is significant only if the StrokeLineJoin attribute specifies Miter. |
| [setStrokeStartLineCap](#setstrokestartlinecap)(String) | Sets the stroke start line cap. Defines the shape of the beginning of the first dash in a stroke. Valid values are Flat, Square, Round, and Triangle. |
| [setStrokeThickness](#setstrokethickness)(double) | Sets the stroke thickness. Specifies the thickness of a stroke, in units of the effective coordinate space(includes the path's render transform). The stroke is drawn on top of the boundary of the geometry specified by the Path element’s Data property. Half of the StrokeThickness extends outside of the geometry specified by the Data property |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Path() {#constructor}

Initializes a new instance of the [`Path`](../path/) class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAutomationPropertiesHelpText() {#getautomationpropertieshelptext}

Returns the automation properties help text.
A detailed description of the Path for accessibility purposes, particularly if filled with an ImageBrush.

```java
public final String getAutomationPropertiesHelpText()
```

**Returns:** the automation properties help text. A detailed description of the Path for accessibility purposes, particularly if filled with an ImageBrush.

### getAutomationPropertiesName() {#getautomationpropertiesname}

Returns the automation properties name.
A brief description of the Path for accessibility purposes, particularly if filled with an ImageBrush.

```java
public final String getAutomationPropertiesName()
```

**Returns:** the automation properties name. A brief description of the Path for accessibility purposes, particularly if filled with an ImageBrush.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getClip() {#getclip}

Returns the clip.
Limits the rendered region of the element.

```java
public final String getClip()
```

**Returns:** the clip. Limits the rendered region of the element.

### getData() {#getdata}

Returns the data.
Describes the geometry of the path.

```java
public final String getData()
```

**Returns:** the data. Describes the geometry of the path.

### getFill() {#getfill}

Returns the fill.
Describes the brush used to paint the geometry
specified by the Data property of the path.

```java
public final String getFill()
```

**Returns:** the fill. Describes the brush used to paint the geometry specified by the Data property of the path.

### getFixedPageNavigateUri() {#getfixedpagenavigateuri}

Returns the fixed page navigate uri.
Associates a hyperlink URI with the element.
May be a relative reference or a URI that addresses a resource
that is internal to or external to the package.

```java
public final String getFixedPageNavigateUri()
```

**Returns:** the fixed page navigate uri. Associates a hyperlink URI with the element. May be a relative reference or a URI that addresses a resource that is internal to or external to the package.

### getLanguage() {#getlanguage}

Returns the language.
Specifies the default language used for the current element and for any child or descendant elements.
The language is specified according to RFC 3066.

```java
public final String getLanguage()
```

**Returns:** the language. Specifies the default language used for the current element and for any child or descendant elements. The language is specified according to RFC 3066.

### getName() {#getname}

Returns the name.
Contains a string value that identifies the current element as a named,
addressable point in the document for the purpose of hyperlinking.

```java
public final String getName()
```

**Returns:** the name. Contains a string value that identifies the current element as a named, addressable point in the document for the purpose of hyperlinking.

### getOpacity() {#getopacity}

Returns the opacity.
Defines the uniform transparency of the path element.
Values range from 0 (fully transparent) to 1 (fully opaque),
inclusive.Values outside of this range are invalid.

```java
public final double getOpacity()
```

**Returns:** the opacity. Defines the uniform transparency of the path element. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid.

### getOpacityMask() {#getopacitymask}

Returns the opacity mask.
Specifies a mask of alpha values that is applied to the path
in the same fashion as the Opacity attribute,
but allowing different alpha values for different areas of the element.

```java
public final String getOpacityMask()
```

**Returns:** the opacity mask. Specifies a mask of alpha values that is applied to the path in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element.

### getPathClip() {#getpathclip}

Returns the path clip.
Limits the rendered region of the element.

```java
public final Geometry getPathClip()
```

**Returns:** the path clip. Limits the rendered region of the element.

### getPathData() {#getpathdata}

Returns the path data.
Describes the geometry of the path.

```java
public final Geometry getPathData()
```

**Returns:** the path data. Describes the geometry of the path.

### getPathFill() {#getpathfill}

Returns the path fill.
Describes the brush used to paint the geometry
specified by the Data property of the path.

```java
public final Brush getPathFill()
```

**Returns:** the path fill. Describes the brush used to paint the geometry specified by the Data property of the path.

### getPathOpacityMask() {#getpathopacitymask}

Returns the path opacity mask.
Specifies the mask of alpha values that is applied to the path in the same fashion as the Opacity attribute,
but allowing different alpha values for different areas of the element.

```java
public final Brush getPathOpacityMask()
```

**Returns:** the path opacity mask. Specifies the mask of alpha values that is applied to the path in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element.

### getPathRenderTransform() {#getpathrendertransform}

Returns the path render transform.
Establishes a new coordinate frame for all attributes of the path and
for all child elements of the path, such as the geometry defined by the Path.Data property element.

```java
public final Transform getPathRenderTransform()
```

**Returns:** the path render transform. Establishes a new coordinate frame for all attributes of the path and for all child elements of the path, such as the geometry defined by the Path.Data property element.

### getPathStroke() {#getpathstroke}

Returns the path stroke.
Specifies the brush used to draw the stroke.

```java
public final Brush getPathStroke()
```

**Returns:** the path stroke. Specifies the brush used to draw the stroke.

### getRenderTransform() {#getrendertransform}

Returns the render transform.
Establishes a new coordinate frame for all attributes of the path
and for all child elements of the path,
such as the geometry defined by the Path.Data property element.

```java
public final String getRenderTransform()
```

**Returns:** the render transform. Establishes a new coordinate frame for all attributes of the path and for all child elements of the path, such as the geometry defined by the Path.Data property element.

### getSnapsToDevicePixels() {#getsnapstodevicepixels}

Returns a value indicating whether snaps to device pixels.
On Anti-aliasing consumers controls if control points
snap to the nearest device pixels. Valid values are ‘false’ and ‘true’.
Consumers MAY ignore this attribute.

```java
public final boolean getSnapsToDevicePixels()
```

**Returns:** a value indicating whether snaps to device pixels. On Anti-aliasing consumers controls if control points snap to the nearest device pixels. Valid values are ‘false’ and ‘true’. Consumers MAY ignore this attribute.

### getSnapsToDevicePixelsSpecified() {#getsnapstodevicepixelsspecified}

Returns a value indicating whether snaps to device pixels specified.

```java
public final boolean getSnapsToDevicePixelsSpecified()
```

**Returns:** a value indicating whether snaps to device pixels specified.

### getStroke() {#getstroke}

Returns the stroke.
Specifies the brush used to draw the stroke.

```java
public final String getStroke()
```

**Returns:** the stroke. Specifies the brush used to draw the stroke.

### getStrokeDashArray() {#getstrokedasharray}

Returns the stroke dash array.
Specifies the length of dashes and gaps of the outline stroke.
These values are specified as multiples of the stroke thickness
as a space-separated list with an even number of non-negative values.
When a stroke is drawn, the dashes and gaps specified by these
values are repeated to cover the length of the stroke.
If this attribute is omitted, the stroke is drawn solid, without any gaps.

```java
public final String getStrokeDashArray()
```

**Returns:** the stroke dash array. Specifies the length of dashes and gaps of the outline stroke. These values are specified as multiples of the stroke thickness as a space-separated list with an even number of non-negative values. When a stroke is drawn, the dashes and gaps specified by these values are repeated to cover the length of the stroke. If this attribute is omitted, the stroke is drawn solid, without any gaps.

### getStrokeDashCap() {#getstrokedashcap}

Returns the stroke dash cap.
Specifies how the ends of each dash are drawn.
Valid values are Flat, Round, Square, and Triangle.

```java
public final String getStrokeDashCap()
```

**Returns:** the stroke dash cap. Specifies how the ends of each dash are drawn. Valid values are Flat, Round, Square, and Triangle.

### getStrokeDashOffset() {#getstrokedashoffset}

Returns the stroke dash offset.
Adjusts the start point for repeating the dash array pattern.
If this value is omitted, the dash array aligns with the origin of the stroke.
Values are specified as multiples of the stroke thickness.

```java
public final double getStrokeDashOffset()
```

**Returns:** the stroke dash offset. Adjusts the start point for repeating the dash array pattern. If this value is omitted, the dash array aligns with the origin of the stroke. Values are specified as multiples of the stroke thickness.

### getStrokeEndLineCap() {#getstrokeendlinecap}

Returns the stroke end line cap.
Defines the shape of the end of the last dash in a stroke.
Valid values are Flat, Square, Round, and Triangle.

```java
public final String getStrokeEndLineCap()
```

**Returns:** the stroke end line cap. Defines the shape of the end of the last dash in a stroke. Valid values are Flat, Square, Round, and Triangle.

### getStrokeLineJoin() {#getstrokelinejoin}

Returns the stroke line join.
Specifies how a stroke is drawn at a corner of a path.
Valid values are Miter, Bevel, and Round.
If Miter is selected, the value of StrokeMiterLimit is used in drawing the stroke.

```java
public final String getStrokeLineJoin()
```

**Returns:** the stroke line join. Specifies how a stroke is drawn at a corner of a path. Valid values are Miter, Bevel, and Round. If Miter is selected, the value of StrokeMiterLimit is used in drawing the stroke.

### getStrokeMiterLimit() {#getstrokemiterlimit}

Returns the stroke miter limit.
The ratio between the maximum miter length and half of the stroke thickness.
This value is significant only if the StrokeLineJoin attribute specifies Miter.

```java
public final double getStrokeMiterLimit()
```

**Returns:** the stroke miter limit. The ratio between the maximum miter length and half of the stroke thickness. This value is significant only if the StrokeLineJoin attribute specifies Miter.

### getStrokeStartLineCap() {#getstrokestartlinecap}

Returns the stroke start line cap.
Defines the shape of the beginning of the first dash in a stroke.
Valid values are Flat, Square, Round, and Triangle.

```java
public final String getStrokeStartLineCap()
```

**Returns:** the stroke start line cap. Defines the shape of the beginning of the first dash in a stroke. Valid values are Flat, Square, Round, and Triangle.

### getStrokeThickness() {#getstrokethickness}

Returns the stroke thickness.
Specifies the thickness of a stroke,
in units of the effective coordinate space(includes the path's render transform).
The stroke is drawn on top of the boundary
of the geometry specified by the Path element’s Data property.
Half of the StrokeThickness extends outside of the geometry specified by the Data property

```java
public final double getStrokeThickness()
```

**Returns:** the stroke thickness. Specifies the thickness of a stroke, in units of the effective coordinate space(includes the path's render transform). The stroke is drawn on top of the boundary of the geometry specified by the Path element’s Data property. Half of the StrokeThickness extends outside of the geometry specified by the Data property.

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

### setAutomationPropertiesHelpText(String) {#setautomationpropertieshelptext}

Sets the automation properties help text.
A detailed description of the Path for accessibility purposes, particularly if filled with an ImageBrush.

```java
public final void setAutomationPropertiesHelpText(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the automation properties help text. A detailed description of the Path for accessibility purposes, particularly if filled with an ImageBrush. |

### setAutomationPropertiesName(String) {#setautomationpropertiesname}

Sets the automation properties name.
A brief description of the Path for accessibility purposes, particularly if filled with an ImageBrush.

```java
public final void setAutomationPropertiesName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the automation properties name. A brief description of the Path for accessibility purposes, particularly if filled with an ImageBrush. |

### setClip(String) {#setclip}

Sets the clip.
Limits the rendered region of the element.

```java
public final void setClip(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the clip. Limits the rendered region of the element. |

### setData(String) {#setdata}

Sets the data.
Describes the geometry of the path.

```java
public final void setData(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the data. Describes the geometry of the path. |

### setFill(String) {#setfill}

Sets the fill.
Describes the brush used to paint the geometry
specified by the Data property of the path.

```java
public final void setFill(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the fill. Describes the brush used to paint the geometry specified by the Data property of the path. |

### setFixedPageNavigateUri(String) {#setfixedpagenavigateuri}

Sets the fixed page navigate uri.
Associates a hyperlink URI with the element.
May be a relative reference or a URI that addresses a resource
that is internal to or external to the package.

```java
public final void setFixedPageNavigateUri(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the fixed page navigate uri. Associates a hyperlink URI with the element. May be a relative reference or a URI that addresses a resource that is internal to or external to the package. |

### setLanguage(String) {#setlanguage}

Sets the language.
Specifies the default language used for the current element and for any child or descendant elements.
The language is specified according to RFC 3066.

```java
public final void setLanguage(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the language. Specifies the default language used for the current element and for any child or descendant elements. The language is specified according to RFC 3066. |

### setName(String) {#setname}

Sets the name.
Contains a string value that identifies the current element as a named,
addressable point in the document for the purpose of hyperlinking.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the name. Contains a string value that identifies the current element as a named, addressable point in the document for the purpose of hyperlinking. |

### setOpacity(double) {#setopacity}

Sets the opacity.
Defines the uniform transparency of the path element.
Values range from 0 (fully transparent) to 1 (fully opaque),
inclusive.Values outside of this range are invalid.

```java
public final void setOpacity(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the opacity. Defines the uniform transparency of the path element. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid. |

### setOpacityMask(String) {#setopacitymask}

Sets the opacity mask.
Specifies a mask of alpha values that is applied to the path
in the same fashion as the Opacity attribute,
but allowing different alpha values for different areas of the element.

```java
public final void setOpacityMask(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the opacity mask. Specifies a mask of alpha values that is applied to the path in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |

### setPathClip(Geometry) {#setpathclip}

Sets the path clip.
Limits the rendered region of the element.

```java
public final void setPathClip(Geometry value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Geometry | the path clip. Limits the rendered region of the element. |

### setPathData(Geometry) {#setpathdata}

Sets the path data.
Describes the geometry of the path.

```java
public final void setPathData(Geometry value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Geometry | the path data. Describes the geometry of the path. |

### setPathFill(Brush) {#setpathfill}

Sets the path fill.
Describes the brush used to paint the geometry
specified by the Data property of the path.

```java
public final void setPathFill(Brush value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Brush | the path fill. Describes the brush used to paint the geometry specified by the Data property of the path. |

### setPathOpacityMask(Brush) {#setpathopacitymask}

Sets the path opacity mask.
Specifies the mask of alpha values that is applied to the path in the same fashion as the Opacity attribute,
but allowing different alpha values for different areas of the element.

```java
public final void setPathOpacityMask(Brush value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Brush | the path opacity mask. Specifies the mask of alpha values that is applied to the path in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |

### setPathRenderTransform(Transform) {#setpathrendertransform}

Sets the path render transform.
Establishes a new coordinate frame for all attributes of the path and
for all child elements of the path, such as the geometry defined by the Path.Data property element.

```java
public final void setPathRenderTransform(Transform value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Transform | the path render transform. Establishes a new coordinate frame for all attributes of the path and for all child elements of the path, such as the geometry defined by the Path.Data property element. |

### setPathStroke(Brush) {#setpathstroke}

Sets the path stroke.
Specifies the brush used to draw the stroke.

```java
public final void setPathStroke(Brush value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Brush | the path stroke. Specifies the brush used to draw the stroke. |

### setRenderTransform(String) {#setrendertransform}

Sets the render transform.
Establishes a new coordinate frame for all attributes of the path
and for all child elements of the path,
such as the geometry defined by the Path.Data property element.

```java
public final void setRenderTransform(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the render transform. Establishes a new coordinate frame for all attributes of the path and for all child elements of the path, such as the geometry defined by the Path.Data property element. |

### setSnapsToDevicePixels(boolean) {#setsnapstodevicepixels}

Sets a value indicating whether snaps to device pixels.
On Anti-aliasing consumers controls if control points
snap to the nearest device pixels. Valid values are ‘false’ and ‘true’.
Consumers MAY ignore this attribute.

```java
public final void setSnapsToDevicePixels(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether snaps to device pixels. On Anti-aliasing consumers controls if control points snap to the nearest device pixels. Valid values are ‘false’ and ‘true’. Consumers MAY ignore this attribute. |

### setSnapsToDevicePixelsSpecified(boolean) {#setsnapstodevicepixelsspecified}

Sets a value indicating whether snaps to device pixels specified.

```java
public final void setSnapsToDevicePixelsSpecified(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether snaps to device pixels specified. |

### setStroke(String) {#setstroke}

Sets the stroke.
Specifies the brush used to draw the stroke.

```java
public final void setStroke(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the stroke. Specifies the brush used to draw the stroke. |

### setStrokeDashArray(String) {#setstrokedasharray}

Sets the stroke dash array.
Specifies the length of dashes and gaps of the outline stroke.
These values are specified as multiples of the stroke thickness
as a space-separated list with an even number of non-negative values.
When a stroke is drawn, the dashes and gaps specified by these
values are repeated to cover the length of the stroke.
If this attribute is omitted, the stroke is drawn solid, without any gaps.

```java
public final void setStrokeDashArray(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the stroke dash array. Specifies the length of dashes and gaps of the outline stroke. These values are specified as multiples of the stroke thickness as a space-separated list with an even number of non-negative values. When a stroke is drawn, the dashes and gaps specified by these values are repeated to cover the length of the stroke. If this attribute is omitted, the stroke is drawn solid, without any gaps. |

### setStrokeDashCap(String) {#setstrokedashcap}

Sets the stroke dash cap.
Specifies how the ends of each dash are drawn.
Valid values are Flat, Round, Square, and Triangle.

```java
public final void setStrokeDashCap(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the stroke dash cap. Specifies how the ends of each dash are drawn. Valid values are Flat, Round, Square, and Triangle. |

### setStrokeDashOffset(double) {#setstrokedashoffset}

Sets the stroke dash offset.
Adjusts the start point for repeating the dash array pattern.
If this value is omitted, the dash array aligns with the origin of the stroke.
Values are specified as multiples of the stroke thickness.

```java
public final void setStrokeDashOffset(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the stroke dash offset. Adjusts the start point for repeating the dash array pattern. If this value is omitted, the dash array aligns with the origin of the stroke. Values are specified as multiples of the stroke thickness. |

### setStrokeEndLineCap(String) {#setstrokeendlinecap}

Sets the stroke end line cap.
Defines the shape of the end of the last dash in a stroke.
Valid values are Flat, Square, Round, and Triangle.

```java
public final void setStrokeEndLineCap(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the stroke end line cap. Defines the shape of the end of the last dash in a stroke. Valid values are Flat, Square, Round, and Triangle. |

### setStrokeLineJoin(String) {#setstrokelinejoin}

Sets the stroke line join.
Specifies how a stroke is drawn at a corner of a path.
Valid values are Miter, Bevel, and Round.
If Miter is selected, the value of StrokeMiterLimit is used in drawing the stroke.

```java
public final void setStrokeLineJoin(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the stroke line join. Specifies how a stroke is drawn at a corner of a path. Valid values are Miter, Bevel, and Round. If Miter is selected, the value of StrokeMiterLimit is used in drawing the stroke. |

### setStrokeMiterLimit(double) {#setstrokemiterlimit}

Sets the stroke miter limit.
The ratio between the maximum miter length and half of the stroke thickness.
This value is significant only if the StrokeLineJoin attribute specifies Miter.

```java
public final void setStrokeMiterLimit(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the stroke miter limit. The ratio between the maximum miter length and half of the stroke thickness. This value is significant only if the StrokeLineJoin attribute specifies Miter. |

### setStrokeStartLineCap(String) {#setstrokestartlinecap}

Sets the stroke start line cap.
Defines the shape of the beginning of the first dash in a stroke.
Valid values are Flat, Square, Round, and Triangle.

```java
public final void setStrokeStartLineCap(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the stroke start line cap. Defines the shape of the beginning of the first dash in a stroke. Valid values are Flat, Square, Round, and Triangle. |

### setStrokeThickness(double) {#setstrokethickness}

Sets the stroke thickness.
Specifies the thickness of a stroke,
in units of the effective coordinate space(includes the path's render transform).
The stroke is drawn on top of the boundary
of the geometry specified by the Path element’s Data property.
Half of the StrokeThickness extends outside of the geometry specified by the Data property

```java
public final void setStrokeThickness(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the stroke thickness. Specifies the thickness of a stroke, in units of the effective coordinate space(includes the path's render transform). The stroke is drawn on top of the boundary of the geometry specified by the Path element’s Data property. Half of the StrokeThickness extends outside of the geometry specified by the Data property. |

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

