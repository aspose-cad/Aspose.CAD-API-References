---
title: "VectorRasterizationOptions Class"
linktitle: "VectorRasterizationOptions"
articleTitle: "VectorRasterizationOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.VectorRasterizationOptions class. The vector rasterization options."
type: docs
weight: 570
url: "/java/com.aspose.cad.imageoptions/vectorrasterizationoptions/"
keywords: "VectorRasterizationOptions, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## VectorRasterizationOptions class

The vector rasterization options.

```java
public abstract class VectorRasterizationOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [VectorRasterizationOptions](#constructor)() | Initializes a new instance of the VectorRasterizationOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBackgroundColor](#getbackgroundcolor)() | Returns a background color. |
| [getBorderX](#getborderx)() | Deprecated. |
| [getBorderY](#getbordery)() | Deprecated. |
| [getClass](#getclass)() |  |
| [getContentAsBitmap](#getcontentasbitmap)() | Returns a value indicating whether content of a drawing is represented as image inside Pdf. Applicable only for CAD to Pdf export. Default is false. |
| [getDrawColor](#getdrawcolor)() | Returns a foreground color. |
| [getEmbedBackground](#getembedbackground)() | whether background of color not equal to default background color of output format (white for PDF and SVG, transparent for raster) should be embedded into output image (if not embedded, background will be default of the output render system, but color of the content that depend on background color will be rendered using stated background color) |
| [getGraphicsOptions](#getgraphicsoptions)() | Returns options to render bitmap inside pdf (if ContentAsBitmap is set to true). |
| [getLayoutPageSizes](#getlayoutpagesizes)() | Returns the layout page sizes. |
| [getLineScale](#getlinescale)() | Returns a value of the line thickness scaling factor relative to the original thickness. If you want the line thickness to be increased by 2 times during export, then you need to set the value to 2. If you want the line thickness to be reduced by 4 times during export, then you need to set the value to 0.25. |
| [getMargins](#getmargins)() | Returns Margins. |
| [getPageDepth](#getpagedepth)() | Returns the page depth. |
| [getPageHeight](#getpageheight)() | Returns the page height. |
| [getPageSize](#getpagesize)() | Returns the page size. |
| [getPageWidth](#getpagewidth)() | Returns the page width. |
| [getRelativePosition](#getrelativeposition)() | Position of top left corner of exported region relative to whole document's image, in relative units - 0,0 is top left, 1,1 is bottom of document's image. |
| [getRelativeScale](#getrelativescale)() | Scale of exported region relative to whole document's image. Calculated as ratio of corresponding dimension of exported region to larger dimension of exported document. |
| [getUnitType](#getunittype)() | Returns unit type of export result. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setBackgroundColor](#setbackgroundcolor)(Color) | Sets a background color. |
| [setBorderX](#setborderx)(float) | Deprecated. |
| [setBorderY](#setbordery)(float) | Deprecated. |
| [setContentAsBitmap](#setcontentasbitmap)(boolean) | Sets a value indicating whether content of a drawing is represented as image inside Pdf. Applicable only for CAD to Pdf export. Default is false. |
| [setDrawColor](#setdrawcolor)(Color) | Sets a foreground color. |
| [setEmbedBackground](#setembedbackground)(boolean) | whether background of color not equal to default background color of output format (white for PDF and SVG, transparent for raster) should be embedded into output image (if not embedded, background will be default of the output render system, but color of the content that depend on background color will be rendered using stated background color) |
| [setGraphicsOptions](#setgraphicsoptions)(GraphicsOptions) | Sets options to render bitmap inside pdf (if ContentAsBitmap is set to true). |
| [setLayoutPageSizes](#setlayoutpagesizes)(Map&lt;String,SizeF&gt;) | Sets the layout page sizes. |
| [setLineScale](#setlinescale)(float) | Sets a value of the line thickness scaling factor relative to the original thickness. If you want the line thickness to be increased by 2 times during export, then you need to set the value to 2. If you want the line thickness to be reduced by 4 times during export, then you need to set the value to 0.25. |
| [setMargins](#setmargins)(Margins) | Sets Margins. |
| [setPageDepth](#setpagedepth)(float) | Sets the page depth. |
| [setPageHeight](#setpageheight)(float) | Sets the page height. |
| [setPageSize](#setpagesize)(SizeF) | Sets the page size. |
| [setPageWidth](#setpagewidth)(float) | Sets the page width. |
| [setRelativePosition](#setrelativeposition)(PointF) | Position of top left corner of exported region relative to whole document's image, in relative units - 0,0 is top left, 1,1 is bottom of document's image. |
| [setRelativeScale](#setrelativescale)(float) | Scale of exported region relative to whole document's image. Calculated as ratio of corresponding dimension of exported region to larger dimension of exported document. |
| [setUnitType](#setunittype)(UnitType) | Sets unit type of export result. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### VectorRasterizationOptions() {#constructor}

Initializes a new instance of the VectorRasterizationOptions class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBackgroundColor() {#getbackgroundcolor}

Returns a background color.

```java
public Color getBackgroundColor()
```

**Returns:** a background color.

### getBorderX() {#getborderx}

Deprecated.

```java
public float getBorderX()
```

**Returns:** The border X.

Returns the border X.

### getBorderY() {#getbordery}

Deprecated.

```java
public float getBorderY()
```

**Returns:** The border Y.

Returns the border Y.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getContentAsBitmap() {#getcontentasbitmap}

Returns a value indicating whether content of a drawing is represented as image inside Pdf. Applicable only for CAD to Pdf export. Default is false.

```java
public boolean getContentAsBitmap()
```

**Returns:** a value indicating whether content of a drawing is represented as image inside Pdf. Applicable only for CAD to Pdf export. Default is false.

### getDrawColor() {#getdrawcolor}

Returns a foreground color.

```java
public Color getDrawColor()
```

**Returns:** a foreground color.

### getEmbedBackground() {#getembedbackground}

whether background of color not equal to default background color of output format (white for PDF and SVG, transparent for raster) should be embedded into output image (if not embedded, background will be default of the output render system, but color of the content that depend on background color will be rendered using stated background color)

```java
public final boolean getEmbedBackground()
```

**Returns:** whether background of color not equal to default background color of output format (white for PDF and SVG, transparent for raster) should be embedded into output image (if not embedded, background will be default of the output render system, but color of the content that depend on background color will be rendered using stated background color).

### getGraphicsOptions() {#getgraphicsoptions}

Returns options to render bitmap inside pdf (if ContentAsBitmap is set to true).

```java
public GraphicsOptions getGraphicsOptions()
```

**Returns:** options to render bitmap inside pdf (if ContentAsBitmap is set to true).

### getLayoutPageSizes() {#getlayoutpagesizes}

Returns the layout page sizes.

```java
public final Map<String,SizeF> getLayoutPageSizes()
```

**Returns:** The layout page sizes.

### getLineScale() {#getlinescale}

Returns a value of the line thickness scaling factor relative to the original thickness. If you want the line thickness to be increased by 2 times during export, then you need to set the value to 2. If you want the line thickness to be reduced by 4 times during export, then you need to set the value to 0.25.

```java
public final float getLineScale()
```

**Returns:** a value of the line thickness scaling factor relative to the original thickness. If you want the line thickness to be increased by 2 times during export, then you need to set the value to 2. If you want the line thickness to be reduced by 4 times during export, then you need to set the value to 0.25.

### getMargins() {#getmargins}

Returns Margins.

```java
public final Margins getMargins()
```

**Returns:** margins.

### getPageDepth() {#getpagedepth}

Returns the page depth.

```java
public final float getPageDepth()
```

**Returns:** The page depth.

### getPageHeight() {#getpageheight}

Returns the page height.

```java
public float getPageHeight()
```

**Returns:** the page height.

### getPageSize() {#getpagesize}

Returns the page size.

```java
public SizeF getPageSize()
```

**Returns:** the page size.

### getPageWidth() {#getpagewidth}

Returns the page width.

```java
public float getPageWidth()
```

**Returns:** the page width.

### getRelativePosition() {#getrelativeposition}

Position of top left corner of exported region relative to whole document's image, in relative units - 0,0 is top left, 1,1 is bottom of document's image.

```java
public final PointF getRelativePosition()
```

**Returns:** position of top left corner of exported region relative to whole document's image, in relative units - 0,0 is top left, 1,1 is bottom of document's image.

### getRelativeScale() {#getrelativescale}

Scale of exported region relative to whole document's image. Calculated as ratio of corresponding dimension of exported region to larger dimension of exported document.

```java
public final float getRelativeScale()
```

**Returns:** scale of exported region relative to whole document's image. Calculated as ratio of corresponding dimension of exported region to larger dimension of exported document.

### getUnitType() {#getunittype}

Returns unit type of export result.

```java
public UnitType getUnitType()
```

**Returns:** unit type of export result.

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

### setBackgroundColor(Color) {#setbackgroundcolor}

Sets a background color.

```java
public void setBackgroundColor(Color value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color | The value to set. |

### setBorderX(float) {#setborderx}

Deprecated.

```java
public void setBorderX(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The border X. |

Sets the border X.

### setBorderY(float) {#setbordery}

Deprecated.

```java
public void setBorderY(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The border Y. |

Sets the border Y.

### setContentAsBitmap(boolean) {#setcontentasbitmap}

Sets a value indicating whether content of a drawing is represented as image inside Pdf. Applicable only for CAD to Pdf export. Default is false.

```java
public void setContentAsBitmap(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setDrawColor(Color) {#setdrawcolor}

Sets a foreground color.

```java
public void setDrawColor(Color value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color | The value to set. |

### setEmbedBackground(boolean) {#setembedbackground}

whether background of color not equal to default background color of output format (white for PDF and SVG, transparent for raster) should be embedded into output image (if not embedded, background will be default of the output render system, but color of the content that depend on background color will be rendered using stated background color)

```java
public final void setEmbedBackground(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setGraphicsOptions(GraphicsOptions) {#setgraphicsoptions}

Sets options to render bitmap inside pdf (if ContentAsBitmap is set to true).

```java
public void setGraphicsOptions(GraphicsOptions value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | GraphicsOptions | The value to set. |

### setLayoutPageSizes(Map&lt;String,SizeF&gt;) {#setlayoutpagesizes}

Sets the layout page sizes.

```java
public final void setLayoutPageSizes(Map<String,SizeF> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Map<String,SizeF> | The layout page sizes. |

### setLineScale(float) {#setlinescale}

Sets a value of the line thickness scaling factor relative to the original thickness. If you want the line thickness to be increased by 2 times during export, then you need to set the value to 2. If you want the line thickness to be reduced by 4 times during export, then you need to set the value to 0.25.

```java
public final void setLineScale(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The value to set. |

### setMargins(Margins) {#setmargins}

Sets Margins.

```java
public final void setMargins(Margins value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Margins | The value to set. |

### setPageDepth(float) {#setpagedepth}

Sets the page depth.

```java
public final void setPageDepth(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The page depth. |

### setPageHeight(float) {#setpageheight}

Sets the page height.

```java
public void setPageHeight(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The value to set. |

### setPageSize(SizeF) {#setpagesize}

Sets the page size.

```java
public void setPageSize(SizeF value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | SizeF | The value to set. |

### setPageWidth(float) {#setpagewidth}

Sets the page width.

```java
public void setPageWidth(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The value to set. |

### setRelativePosition(PointF) {#setrelativeposition}

Position of top left corner of exported region relative to whole document's image, in relative units - 0,0 is top left, 1,1 is bottom of document's image.

```java
public final void setRelativePosition(PointF value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | PointF | The value to set. |

### setRelativeScale(float) {#setrelativescale}

Scale of exported region relative to whole document's image. Calculated as ratio of corresponding dimension of exported region to larger dimension of exported document.

```java
public final void setRelativeScale(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The value to set. |

### setUnitType(UnitType) {#setunittype}

Sets unit type of export result.

```java
public void setUnitType(UnitType value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | UnitType | The value to set. |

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

* namespace [com.aspose.cad.imageoptions](../../com.aspose.cad.imageoptions/)
* assembly [Aspose.CAD](../../)

