---
title: "Canvas Class"
linktitle: "Canvas"
articleTitle: "Canvas"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto.Canvas class. The canvas. The Canvas element groups elements together. Glyphs and Path elements can be gr..."
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/canvas/"
keywords: "Canvas, com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Canvas class

The canvas.
The Canvas element groups elements together.
[Glyphs](../glyphs/) and [Path](../path/) elements can be grouped in a canvas in order to be identified as a unit(as a hyperlink destination)
or to apply a composed property value to each child and ancestor element.

```java
public class Canvas
```

## Constructors

| Name | Description |
| --- | --- |
| [Canvas](#constructor)() | Initializes a new instance of the `Canvas` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAutomationPropertiesHelpText](#getautomationpropertieshelptext)() | Returns the automation properties help text. A detailed description of the Canvas contents for accessibility purposes, particularly if filled with a set of graphics and text elements intended to comprise a single vector graphic. |
| [getAutomationPropertiesName](#getautomationpropertiesname)() | Returns the automation properties name. A brief description of the Canvas contents for accessibility purposes, particularly if filled with a set of vector graphics and text elements intended to comprise a single vector graphic. |
| [getCanvasClip](#getcanvasclip)() | Returns the canvas clip. Limits the rendered region of the element. |
| [getCanvasOpacityMask](#getcanvasopacitymask)() | Returns the canvas opacity mask. Specifies a mask of alpha values that is applied to the canvas in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |
| [getCanvasRenderTransform](#getcanvasrendertransform)() | Returns the canvas render transform. Establishes a new coordinate frame for the child and descendant elements of the canvas, such as another canvas.Also affects clip and opacity mask. |
| [getCanvasResources](#getcanvasresources)() | Returns the canvas resources. Contains the resource dictionary for the Canvas element. |
| [getClass](#getclass)() |  |
| [getClip](#getclip)() | Returns the clip. Limits the rendered region of the element. |
| [getFixedPageNavigateUri](#getfixedpagenavigateuri)() | Returns the fixed page navigate uri. Associates a hyperlink URI with the element. May be a relative reference or a URI that addresses a resource that is internal to or external to the package. |
| [getItems](#getitems)() | Returns the items. Grouped together FixedPage descendant elements. |
| [getLanguage](#getlanguage)() | Returns the language. Specifies the default language used for the current element and for any child or descendant elements. The language is specified according to RFC 3066. |
| [getName](#getname)() | Returns the name. Contains a string value that identifies the current element as a named, addressable point in the document for the purpose of hyperlinking. |
| [getOpacity](#getopacity)() | Returns the opacity. Defines the uniform transparency of the canvas. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive. Values outside of this range are invalid. |
| [getOpacityMask](#getopacitymask)() | Returns the opacity mask. Specifies a mask of alpha values that is applied to the canvas in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |
| [getRenderOptionsEdgeMode](#getrenderoptionsedgemode)() | Returns the render options edge mode. Controls how edges of paths within the canvas are rendered. The only valid value is Aliased. Omitting this attribute causes the edges to be rendered in the consumer's default manner. |
| [getRenderOptionsEdgeModeSpecified](#getrenderoptionsedgemodespecified)() | Returns a value indicating whether render options edge mode specified. |
| [getRenderTransform](#getrendertransform)() | Returns the render transform. Establishes a new coordinate frame for the child and descendant elements of the canvas, such as another canvas. Also affects clip and opacity mask. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAutomationPropertiesHelpText](#setautomationpropertieshelptext)(String) | Sets the automation properties help text. A detailed description of the Canvas contents for accessibility purposes, particularly if filled with a set of graphics and text elements intended to comprise a single vector graphic. |
| [setAutomationPropertiesName](#setautomationpropertiesname)(String) | Sets the automation properties name. A brief description of the Canvas contents for accessibility purposes, particularly if filled with a set of vector graphics and text elements intended to comprise a single vector graphic. |
| [setCanvasClip](#setcanvasclip)(Geometry) | Sets the canvas clip. Limits the rendered region of the element. |
| [setCanvasOpacityMask](#setcanvasopacitymask)(Brush) | Sets the canvas opacity mask. Specifies a mask of alpha values that is applied to the canvas in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |
| [setCanvasRenderTransform](#setcanvasrendertransform)(Transform) | Sets the canvas render transform. Establishes a new coordinate frame for the child and descendant elements of the canvas, such as another canvas.Also affects clip and opacity mask. |
| [setCanvasResources](#setcanvasresources)(Resources) | Sets the canvas resources. Contains the resource dictionary for the Canvas element. |
| [setClip](#setclip)(String) | Sets the clip. Limits the rendered region of the element. |
| [setFixedPageNavigateUri](#setfixedpagenavigateuri)(String) | Sets the fixed page navigate uri. Associates a hyperlink URI with the element. May be a relative reference or a URI that addresses a resource that is internal to or external to the package. |
| [setItems](#setitems)(Object[]) | Sets the items. Grouped together FixedPage descendant elements. |
| [setLanguage](#setlanguage)(String) | Sets the language. Specifies the default language used for the current element and for any child or descendant elements. The language is specified according to RFC 3066. |
| [setName](#setname)(String) | Sets the name. Contains a string value that identifies the current element as a named, addressable point in the document for the purpose of hyperlinking. |
| [setOpacity](#setopacity)(double) | Sets the opacity. Defines the uniform transparency of the canvas. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive. Values outside of this range are invalid. |
| [setOpacityMask](#setopacitymask)(String) | Sets the opacity mask. Specifies a mask of alpha values that is applied to the canvas in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |
| [setRenderOptionsEdgeMode](#setrenderoptionsedgemode)(String) | Sets the render options edge mode. Controls how edges of paths within the canvas are rendered. The only valid value is Aliased. Omitting this attribute causes the edges to be rendered in the consumer's default manner. |
| [setRenderOptionsEdgeModeSpecified](#setrenderoptionsedgemodespecified)(boolean) | Sets a value indicating whether render options edge mode specified. |
| [setRenderTransform](#setrendertransform)(String) | Sets the render transform. Establishes a new coordinate frame for the child and descendant elements of the canvas, such as another canvas. Also affects clip and opacity mask. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Canvas() {#constructor}

Initializes a new instance of the [`Canvas`](../canvas/) class.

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
A detailed description of the Canvas contents for accessibility purposes,
particularly if filled with a set of graphics and text elements
intended to comprise a single vector graphic.

```java
public final String getAutomationPropertiesHelpText()
```

**Returns:** the automation properties help text. A detailed description of the Canvas contents for accessibility purposes, particularly if filled with a set of graphics and text elements intended to comprise a single vector graphic.

### getAutomationPropertiesName() {#getautomationpropertiesname}

Returns the automation properties name.
A brief description of the Canvas contents for accessibility purposes,
particularly if filled with a set of vector graphics
and text elements intended to comprise a single vector graphic.

```java
public final String getAutomationPropertiesName()
```

**Returns:** the automation properties name. A brief description of the Canvas contents for accessibility purposes, particularly if filled with a set of vector graphics and text elements intended to comprise a single vector graphic.

### getCanvasClip() {#getcanvasclip}

Returns the canvas clip.
Limits the rendered region of the element.

```java
public final Geometry getCanvasClip()
```

**Returns:** the canvas clip. Limits the rendered region of the element.

### getCanvasOpacityMask() {#getcanvasopacitymask}

Returns the canvas opacity mask.
Specifies a mask of alpha values that is applied to the canvas in the same fashion as the Opacity attribute,
but allowing different alpha values for different areas of the element.

```java
public final Brush getCanvasOpacityMask()
```

**Returns:** the canvas opacity mask. Specifies a mask of alpha values that is applied to the canvas in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element.

### getCanvasRenderTransform() {#getcanvasrendertransform}

Returns the canvas render transform.
Establishes a new coordinate frame for the child and descendant elements of the canvas,
such as another canvas.Also affects clip and opacity mask.

```java
public final Transform getCanvasRenderTransform()
```

**Returns:** the canvas render transform. Establishes a new coordinate frame for the child and descendant elements of the canvas, such as another canvas.Also affects clip and opacity mask.

### getCanvasResources() {#getcanvasresources}

Returns the canvas resources.
Contains the resource dictionary for the Canvas element.

```java
public final Resources getCanvasResources()
```

**Returns:** the canvas resources. Contains the resource dictionary for the Canvas element.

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

### getFixedPageNavigateUri() {#getfixedpagenavigateuri}

Returns the fixed page navigate uri.
Associates a hyperlink URI with the element.
May be a relative reference or a URI that addresses a resource
that is internal to or external to the package.

```java
public final String getFixedPageNavigateUri()
```

**Returns:** the fixed page navigate uri. Associates a hyperlink URI with the element. May be a relative reference or a URI that addresses a resource that is internal to or external to the package.

### getItems() {#getitems}

Returns the items.
Grouped together FixedPage descendant elements.

```java
public final Object[] getItems()
```

**Returns:** the items. Grouped together FixedPage descendant elements.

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
Defines the uniform transparency of the canvas.
Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.
Values outside of this range are invalid.

```java
public final double getOpacity()
```

**Returns:** the opacity. Defines the uniform transparency of the canvas. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive. Values outside of this range are invalid.

### getOpacityMask() {#getopacitymask}

Returns the opacity mask.
Specifies a mask of alpha values that is applied to the canvas
in the same fashion as the Opacity attribute,
but allowing different alpha values for different areas of the element.

```java
public final String getOpacityMask()
```

**Returns:** the opacity mask. Specifies a mask of alpha values that is applied to the canvas in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element.

### getRenderOptionsEdgeMode() {#getrenderoptionsedgemode}

Returns the render options edge mode.
Controls how edges of paths within the canvas are rendered.
The only valid value is Aliased.
Omitting this attribute causes the edges to be rendered in the consumer's default manner.

```java
public final String getRenderOptionsEdgeMode()
```

**Returns:** the render options edge mode. Controls how edges of paths within the canvas are rendered. The only valid value is Aliased. Omitting this attribute causes the edges to be rendered in the consumer's default manner.

### getRenderOptionsEdgeModeSpecified() {#getrenderoptionsedgemodespecified}

Returns a value indicating whether render options edge mode specified.

```java
public final boolean getRenderOptionsEdgeModeSpecified()
```

**Returns:** a value indicating whether render options edge mode specified.

### getRenderTransform() {#getrendertransform}

Returns the render transform.
Establishes a new coordinate frame for the child and descendant elements of the canvas, such as another canvas.
Also affects clip and opacity mask.

```java
public final String getRenderTransform()
```

**Returns:** the render transform. Establishes a new coordinate frame for the child and descendant elements of the canvas, such as another canvas. Also affects clip and opacity mask.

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
A detailed description of the Canvas contents for accessibility purposes,
particularly if filled with a set of graphics and text elements
intended to comprise a single vector graphic.

```java
public final void setAutomationPropertiesHelpText(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the automation properties help text. A detailed description of the Canvas contents for accessibility purposes, particularly if filled with a set of graphics and text elements intended to comprise a single vector graphic. |

### setAutomationPropertiesName(String) {#setautomationpropertiesname}

Sets the automation properties name.
A brief description of the Canvas contents for accessibility purposes,
particularly if filled with a set of vector graphics
and text elements intended to comprise a single vector graphic.

```java
public final void setAutomationPropertiesName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the automation properties name. A brief description of the Canvas contents for accessibility purposes, particularly if filled with a set of vector graphics and text elements intended to comprise a single vector graphic. |

### setCanvasClip(Geometry) {#setcanvasclip}

Sets the canvas clip.
Limits the rendered region of the element.

```java
public final void setCanvasClip(Geometry value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Geometry | the canvas clip. Limits the rendered region of the element. |

### setCanvasOpacityMask(Brush) {#setcanvasopacitymask}

Sets the canvas opacity mask.
Specifies a mask of alpha values that is applied to the canvas in the same fashion as the Opacity attribute,
but allowing different alpha values for different areas of the element.

```java
public final void setCanvasOpacityMask(Brush value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Brush | the canvas opacity mask. Specifies a mask of alpha values that is applied to the canvas in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |

### setCanvasRenderTransform(Transform) {#setcanvasrendertransform}

Sets the canvas render transform.
Establishes a new coordinate frame for the child and descendant elements of the canvas,
such as another canvas.Also affects clip and opacity mask.

```java
public final void setCanvasRenderTransform(Transform value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Transform | the canvas render transform. Establishes a new coordinate frame for the child and descendant elements of the canvas, such as another canvas.Also affects clip and opacity mask. |

### setCanvasResources(Resources) {#setcanvasresources}

Sets the canvas resources.
Contains the resource dictionary for the Canvas element.

```java
public final void setCanvasResources(Resources value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Resources | the canvas resources. Contains the resource dictionary for the Canvas element. |

### setClip(String) {#setclip}

Sets the clip.
Limits the rendered region of the element.

```java
public final void setClip(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the clip. Limits the rendered region of the element. |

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

### setItems(Object[]) {#setitems}

Sets the items.
Grouped together FixedPage descendant elements.

```java
public final void setItems(Object[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object[] | the items. Grouped together FixedPage descendant elements. |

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
Defines the uniform transparency of the canvas.
Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.
Values outside of this range are invalid.

```java
public final void setOpacity(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the opacity. Defines the uniform transparency of the canvas. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive. Values outside of this range are invalid. |

### setOpacityMask(String) {#setopacitymask}

Sets the opacity mask.
Specifies a mask of alpha values that is applied to the canvas
in the same fashion as the Opacity attribute,
but allowing different alpha values for different areas of the element.

```java
public final void setOpacityMask(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the opacity mask. Specifies a mask of alpha values that is applied to the canvas in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |

### setRenderOptionsEdgeMode(String) {#setrenderoptionsedgemode}

Sets the render options edge mode.
Controls how edges of paths within the canvas are rendered.
The only valid value is Aliased.
Omitting this attribute causes the edges to be rendered in the consumer's default manner.

```java
public final void setRenderOptionsEdgeMode(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the render options edge mode. Controls how edges of paths within the canvas are rendered. The only valid value is Aliased. Omitting this attribute causes the edges to be rendered in the consumer's default manner. |

### setRenderOptionsEdgeModeSpecified(boolean) {#setrenderoptionsedgemodespecified}

Sets a value indicating whether render options edge mode specified.

```java
public final void setRenderOptionsEdgeModeSpecified(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether render options edge mode specified. |

### setRenderTransform(String) {#setrendertransform}

Sets the render transform.
Establishes a new coordinate frame for the child and descendant elements of the canvas, such as another canvas.
Also affects clip and opacity mask.

```java
public final void setRenderTransform(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the render transform. Establishes a new coordinate frame for the child and descendant elements of the canvas, such as another canvas. Also affects clip and opacity mask. |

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

