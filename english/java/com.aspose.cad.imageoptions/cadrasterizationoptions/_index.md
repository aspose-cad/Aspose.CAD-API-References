---
title: "CadRasterizationOptions Class"
linktitle: "CadRasterizationOptions"
articleTitle: "CadRasterizationOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.CadRasterizationOptions class. Controls how CAD entities, layouts, layers, fonts, colors and 3D views are rasterized. Attach an i..."
type: docs
weight: 50
url: "/java/com.aspose.cad.imageoptions/cadrasterizationoptions/"
keywords: "CadRasterizationOptions, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadRasterizationOptions class

Controls how CAD entities, layouts, layers, fonts, colors and 3D views are rasterized.
Attach an instance to an output option through
[`ImageOptionsBase.setVectorRasterizationOptions([VectorRasterizationOptions](../vectorrasterizationoptions/))`](../imageoptionsbase/#setvectorrasterizationoptions).

For example, the following settings render a selected layout to a 1200×800 page:

Unless explicitly selected, layouts and layers are resolved from the loaded drawing.
Page dimensions are expressed in pixels for raster output formats.

```java
public class CadRasterizationOptions extends VectorRasterizationOptions implements com.aspose.cad_internal.imageoptions.IRasterRenderingOptions
```

## Examples

```java
CadRasterizationOptions rasterization = new CadRasterizationOptions();
rasterization.setPageWidth(1200);
rasterization.setPageHeight(800);
rasterization.setLayouts(new String[] { "Model" });
rasterization.setBackgroundColor(Color.getWhite());

PngOptions output = new PngOptions();
output.setVectorRasterizationOptions(rasterization);
try (Image drawing = Image.load("drawing.dwg")) {
    drawing.save("drawing.png", output);
}
```

## Constructors

| Name | Description |
| --- | --- |
| [CadRasterizationOptions](#constructor)() | Initializes a new instance of the CadRasterizationOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAutomaticLayoutsScaling](#getautomaticlayoutsscaling)() | Returns a value indicating whether layouts should be automatically scaled. |
| [getBackgroundColor](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getbackgroundcolor)() | Returns a background color. |
| [getBorderX](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getborderx)() | Deprecated. |
| [getBorderY](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getbordery)() | Deprecated. |
| [getClass](#getclass)() |  |
| [getContentAsBitmap](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getcontentasbitmap)() | Returns a value indicating whether content of a drawing is represented as image inside Pdf. Applicable only for CAD to Pdf export. Default is false. |
| [getCtbSources](#getctbsources)() | Returns the CTB sources. |
| [getDrawColor](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getdrawcolor)() | Returns a foreground color. |
| [getDrawType](#getdrawtype)() | Returns type of drawing. |
| [getEmbedBackground](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getembedbackground)() | whether background of color not equal to default background color of output format (white for PDF and SVG, transparent for raster) should be embedded into output image (if not embedded, background will be default of the output render system, but color of the content that depend on background color will be rendered using stated background color) |
| [getExportAllLayoutContent](#getexportalllayoutcontent)() | Returns whether to export entities on layouts, which are outside plot area. |
| [getGraphicsOptions](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getgraphicsoptions)() | Returns options to render bitmap inside pdf (if ContentAsBitmap is set to true). |
| [getLayers](#getlayers)() | Returns layers of DXF file to export. |
| [getLayoutPageSizes](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getlayoutpagesizes)() | Returns the layout page sizes. |
| [getLayoutPlotAreas](#getlayoutplotareas)() | Returns the dictionary for overriding of PlotWindowArea1 and PlotWindowArea2 values associated to corresponding layouts. |
| [getLayouts](#getlayouts)() | Returns the layoutName. |
| [getLineScale](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getlinescale)() | Returns a value of the line thickness scaling factor relative to the original thickness. If you want the line thickness to be increased by 2 times during export, then you need to set the value to 2. If you want the line thickness to be reduced by 4 times during export, then you need to set the value to 0.25. |
| [getMargins](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getmargins)() | Returns Margins. |
| [getObserverPoint](#getobserverpoint)() | Returns the camera orientation used to render a 3D drawing. |
| [getPageDepth](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getpagedepth)() | Returns the page depth. |
| [getPageHeight](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getpageheight)() | Returns the page height. |
| [getPageSize](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getpagesize)() | Returns the page size. |
| [getPageSizingOptions](#getpagesizingoptions)() | Per-page output sizing options. |
| [getPageWidth](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getpagewidth)() | Returns the page width. |
| [getPdfProductLicense](#getpdfproductlicense)() | The PDF product license |
| [getPenOptions](#getpenoptions)() | Returns the options used to draw line caps and joins. |
| [getQuality](#getquality)() | Returns the quality. |
| [getRelativePosition](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getrelativeposition)() | Position of top left corner of exported region relative to whole document's image, in relative units - 0,0 is top left, 1,1 is bottom of document's image. |
| [getRelativeScale](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getrelativescale)() | Scale of exported region relative to whole document's image. Calculated as ratio of corresponding dimension of exported region to larger dimension of exported document. |
| [getRenderMode](#getrendermode)() | Returns render mode for DXF/DWG drawings: vector (useful for 2D drawings, default) or raster (useful for exporting 3D models). |
| [getRenderMode3D](#getrendermode3d)() | Returns 3D render mode. |
| [getScaleMethod](#getscalemethod)() | Returns scale method for automatic adjust of image size. |
| [getShxCodePages](#getshxcodepages)() | Returns the SHX sources. |
| [getShxFonts](#getshxfonts)() | Returns paths to SHX fonts to be used at export. |
| [getShxSources](#getshxsources)() | Returns the SHX sources. |
| [getUnitType](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#getunittype)() | Returns unit type of export result. |
| [getVisibilityMode](#getvisibilitymode)() | Returns object visibility check mode. |
| [getZoom](#getzoom)() | Returns the drawing zoom relative to the output canvas. A value of `1.0` is an exact fit; smaller values retain margins and larger values scale the drawing beyond the exact-fit size. |
| [hashCode](#hashcode)() |  |
| [isNoScaling](#isnoscaling)() | Returns whether automatic fitting and scaling are disabled during export. When enabled, [`CadRasterizationOptions.setNoScaling(boolean)`](#setnoscaling) also selects [`ScaleType.None`](../../com.aspose.cad.fileformats.cad/scaletype/); disabling it restores [`ScaleType.ShrinkToFit`](../../com.aspose.cad.fileformats.cad/scaletype/). |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAutomaticLayoutsScaling](#setautomaticlayoutsscaling)(boolean) | Sets a value indicating whether layouts should be automatically scaled. |
| [setBackgroundColor](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setbackgroundcolor)(Color) | Sets a background color. |
| [setBorderX](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setborderx)(float) | Deprecated. |
| [setBorderY](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setbordery)(float) | Deprecated. |
| [setContentAsBitmap](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setcontentasbitmap)(boolean) | Sets a value indicating whether content of a drawing is represented as image inside Pdf. Applicable only for CAD to Pdf export. Default is false. |
| [setCtbSources](#setctbsources)(Map&lt;String,InputStream&gt;) | Sets the CTB sources. |
| [setDrawColor](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setdrawcolor)(Color) | Sets a foreground color. |
| [setDrawType](#setdrawtype)(CadDrawTypeMode) | Sets type of drawing. |
| [setEmbedBackground](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setembedbackground)(boolean) | whether background of color not equal to default background color of output format (white for PDF and SVG, transparent for raster) should be embedded into output image (if not embedded, background will be default of the output render system, but color of the content that depend on background color will be rendered using stated background color) |
| [setExportAllLayoutContent](#setexportalllayoutcontent)(boolean) | Sets whether to export entities on layouts, which are outside plot area. |
| [setGraphicsOptions](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setgraphicsoptions)(GraphicsOptions) | Sets options to render bitmap inside pdf (if ContentAsBitmap is set to true). |
| [setLayers](#setlayers)(List&lt;String&gt;) | Sets layers of DXF file to export. |
| [setLayoutPageSizes](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setlayoutpagesizes)(Map&lt;String,SizeF&gt;) | Sets the layout page sizes. |
| [setLayoutPlotAreas](#setlayoutplotareas)(Map&lt;String,RectangleF&gt;) | Sets the dictionary for overriding of PlotWindowArea1 and PlotWindowArea2 values associated to corresponding layouts. |
| [setLayouts](#setlayouts)(String[]) | Sets the layoutName. |
| [setLineScale](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setlinescale)(float) | Sets a value of the line thickness scaling factor relative to the original thickness. If you want the line thickness to be increased by 2 times during export, then you need to set the value to 2. If you want the line thickness to be reduced by 4 times during export, then you need to set the value to 0.25. |
| [setMargins](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setmargins)(Margins) | Sets Margins. |
| [setNoScaling](#setnoscaling)(boolean) | Enables or disables export without automatic scaling. This is a convenience switch for [`CadRasterizationOptions.setScaleMethod(ScaleType)`](#setscalemethod). |
| [setObserverPoint](#setobserverpoint)(ObserverPoint) | Sets the camera orientation used to render a 3D drawing. |
| [setPageDepth](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setpagedepth)(float) | Sets the page depth. |
| [setPageHeight](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setpageheight)(float) | Sets the page height. |
| [setPageSize](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setpagesize)(SizeF) | Sets the page size. |
| [setPageSizingOptions](#setpagesizingoptions)(List&lt;PageSizingOptions&gt;) | Per-page output sizing options. |
| [setPageWidth](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setpagewidth)(float) | Sets the page width. |
| [setPdfProductLicense](#setpdfproductlicense)(String) | The PDF product license |
| [setPenOptions](#setpenoptions)(PenOptions) | Sets the options used to draw line caps and joins. |
| [setQuality](#setquality)(RasterizationQuality) | Sets the quality. |
| [setRelativePosition](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setrelativeposition)(PointF) | Position of top left corner of exported region relative to whole document's image, in relative units - 0,0 is top left, 1,1 is bottom of document's image. |
| [setRelativeScale](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setrelativescale)(float) | Scale of exported region relative to whole document's image. Calculated as ratio of corresponding dimension of exported region to larger dimension of exported document. |
| [setRenderMode](#setrendermode)(RenderMode) | Sets render mode for DXF/DWG drawings: vector (useful for 2D drawings, default) or raster (useful for exporting 3D models). |
| [setRenderMode3D](#setrendermode3d)(RenderMode3D) | Sets 3D render mode. |
| [setScaleMethod](#setscalemethod)(ScaleType) | Sets scale method for automatic adjust of image size. |
| [setShxCodePages](#setshxcodepages)(List&lt;ShxCodePage&gt;) | Sets the SHX sources. |
| [setShxFonts](#setshxfonts)(String[]) | Sets paths to SHX fonts to be used at export. |
| [setShxSources](#setshxsources)(Map&lt;String,InputStream&gt;) | Sets the SHX sources. |
| [setUnitType](../../com.aspose.cad.imageoptions/vectorrasterizationoptions/#setunittype)(UnitType) | Sets unit type of export result. |
| [setVisibilityMode](#setvisibilitymode)(VisibilityMode) | Sets object visibility check mode. |
| [setZoom](#setzoom)(float) | Sets the drawing zoom relative to the output canvas. Setting this property also enables the explicit no-scaling mode used by the renderer. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static DEFAULT_ZOOM_FACTOR |  |
| RenderResult | Rendering result handler. |

## Other Members

| Name | Description |
| --- | --- |
| class [CadRenderHandler](../../com.aspose.cad.imageoptions/cadrasterizationoptions.cadrenderhandler) | Delegate to create handler to catch CadRenderResult |

### CadRasterizationOptions() {#constructor}

Initializes a new instance of the CadRasterizationOptions class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAutomaticLayoutsScaling() {#getautomaticlayoutsscaling}

Returns a value indicating whether layouts should be automatically scaled.

```java
public boolean getAutomaticLayoutsScaling()
```

**Returns:** a value indicating whether layouts should be automatically scaled.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCtbSources() {#getctbsources}

Returns the CTB sources.

The CTB sources.

```java
public final Map<String,InputStream> getCtbSources()
```

**Returns:** the CTB sources.

### getDrawType() {#getdrawtype}

Returns type of drawing.

```java
public CadDrawTypeMode getDrawType()
```

**Returns:** type of drawing.

### getExportAllLayoutContent() {#getexportalllayoutcontent}

Returns whether to export entities on layouts, which are outside plot area.

```java
public final boolean getExportAllLayoutContent()
```

**Returns:** whether to export entities on layouts, which are outside plot area.

### getLayers() {#getlayers}

Returns layers of DXF file to export.

```java
public List<String> getLayers()
```

**Returns:** layers of DXF file to export.

### getLayoutPlotAreas() {#getlayoutplotareas}

Returns the dictionary for overriding of PlotWindowArea1 and PlotWindowArea2 values associated to corresponding layouts.

```java
public final Map<String,RectangleF> getLayoutPlotAreas()
```

**Returns:** the dictionary for overriding of PlotWindowArea1 and PlotWindowArea2 values associated to corresponding layouts.

### getLayouts() {#getlayouts}

Returns the layoutName.

```java
public String[] getLayouts()
```

**Returns:** The specific layout name or null for use Model. Model is also a layout.

### getObserverPoint() {#getobserverpoint}

Returns the camera orientation used to render a 3D drawing.

```java
public ObserverPoint getObserverPoint()
```

**Returns:** the observer point containing rotations around the X, Y and Z axes

### getPageSizingOptions() {#getpagesizingoptions}

Per-page output sizing options.

```java
public final List<PageSizingOptions> getPageSizingOptions()
```

**Returns:** per-page output sizing options.

### getPdfProductLicense() {#getpdfproductlicense}

The PDF product license

```java
public String getPdfProductLicense()
```

**Returns:** the PDF product license.

### getPenOptions() {#getpenoptions}

Returns the options used to draw line caps and joins.

```java
public PenOptions getPenOptions()
```

**Returns:** the pen options, or `null` when renderer defaults are used

### getQuality() {#getquality}

Returns the quality.

```java
public final RasterizationQuality getQuality()
```

**Returns:** The quality.

### getRenderMode() {#getrendermode}

Returns render mode for DXF/DWG drawings: vector (useful for 2D drawings, default) or raster (useful for exporting 3D models).

```java
public final RenderMode getRenderMode()
```

**Returns:** render mode for DXF/DWG drawings: vector (useful for 2D drawings, default) or raster (useful for exporting 3D models).

### getRenderMode3D() {#getrendermode3d}

Returns 3D render mode.

```java
public final RenderMode3D getRenderMode3D()
```

**Returns:** 3D render mode.

### getScaleMethod() {#getscalemethod}

Returns scale method for automatic adjust of image size.

```java
public ScaleType getScaleMethod()
```

**Returns:** scale method for automatic adjust of image size.

### getShxCodePages() {#getshxcodepages}

Returns the SHX sources.

```java
public final List<ShxCodePage> getShxCodePages()
```

**Returns:** The SHX sources.

### getShxFonts() {#getshxfonts}

Returns paths to SHX fonts to be used at export.

```java
public final String[] getShxFonts()
```

**Returns:** paths to SHX fonts to be used at export.

### getShxSources() {#getshxsources}

Returns the SHX sources.

The SHX sources.

```java
public final Map<String,InputStream> getShxSources()
```

**Returns:** the SHX sources.

### getVisibilityMode() {#getvisibilitymode}

Returns object visibility check mode.

```java
public final VisibilityMode getVisibilityMode()
```

**Returns:** object visibility check mode.

### getZoom() {#getzoom}

Returns the drawing zoom relative to the output canvas.
A value of `1.0` is an exact fit; smaller values retain margins and larger
values scale the drawing beyond the exact-fit size.

```java
public float getZoom()
```

**Returns:** the zoom factor

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isNoScaling() {#isnoscaling}

Returns whether automatic fitting and scaling are disabled during export.
When enabled, [`CadRasterizationOptions.setNoScaling(boolean)`](#setnoscaling) also selects [`ScaleType.None`](../../com.aspose.cad.fileformats.cad/scaletype/);
disabling it restores [`ScaleType.ShrinkToFit`](../../com.aspose.cad.fileformats.cad/scaletype/).

```java
public boolean isNoScaling()
```

**Returns:** `true` when the drawing is exported without automatic scaling;
otherwise `false`.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setAutomaticLayoutsScaling(boolean) {#setautomaticlayoutsscaling}

Sets a value indicating whether layouts should be automatically scaled.

```java
public void setAutomaticLayoutsScaling(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether layouts should be automatically scaled. |

### setCtbSources(Map&lt;String,InputStream&gt;) {#setctbsources}

Sets the CTB sources.

The CTB sources.

```java
public final void setCtbSources(Map<String,InputStream> map)
```

| Parameter | Type | Description |
| --- | --- | --- |
| map | Map<String,InputStream> | the CTB sources. |

### setDrawType(CadDrawTypeMode) {#setdrawtype}

Sets type of drawing.

```java
public void setDrawType(CadDrawTypeMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadDrawTypeMode | type of drawing. |

### setExportAllLayoutContent(boolean) {#setexportalllayoutcontent}

Sets whether to export entities on layouts, which are outside plot area.

```java
public final void setExportAllLayoutContent(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | whether to export entities on layouts, which are outside plot area. |

### setLayers(List&lt;String&gt;) {#setlayers}

Sets layers of DXF file to export.

```java
public void setLayers(List<String> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<String> | layers of DXF file to export. |

### setLayoutPlotAreas(Map&lt;String,RectangleF&gt;) {#setlayoutplotareas}

Sets the dictionary for overriding of PlotWindowArea1 and PlotWindowArea2 values associated to corresponding layouts.

```java
public final void setLayoutPlotAreas(Map<String,RectangleF> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Map<String,RectangleF> | the dictionary for overriding of PlotWindowArea1 and PlotWindowArea2 values associated to corresponding layouts. |

### setLayouts(String[]) {#setlayouts}

Sets the layoutName.

```java
public void setLayouts(String[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String[] | The specific layout name or null for use Model. Model is also a layout. |

### setNoScaling(boolean) {#setnoscaling}

Enables or disables export without automatic scaling.
This is a convenience switch for [`CadRasterizationOptions.setScaleMethod(ScaleType)`](#setscalemethod).

```java
public void setNoScaling(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | `true` to use [`ScaleType.None`](../../com.aspose.cad.fileformats.cad/scaletype/); `false` to use [`ScaleType.ShrinkToFit`](../../com.aspose.cad.fileformats.cad/scaletype/). |

### setObserverPoint(ObserverPoint) {#setobserverpoint}

Sets the camera orientation used to render a 3D drawing.

```java
public void setObserverPoint(ObserverPoint value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ObserverPoint | observer point containing rotations around the X, Y and Z axes |

### setPageSizingOptions(List&lt;PageSizingOptions&gt;) {#setpagesizingoptions}

Per-page output sizing options.

```java
public final void setPageSizingOptions(List<PageSizingOptions> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<PageSizingOptions> | per-page output sizing options. |

### setPdfProductLicense(String) {#setpdfproductlicense}

The PDF product license

```java
public void setPdfProductLicense(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the PDF product license. |

### setPenOptions(PenOptions) {#setpenoptions}

Sets the options used to draw line caps and joins.

```java
public void setPenOptions(PenOptions value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | PenOptions | pen options, or `null` to use renderer defaults |

### setQuality(RasterizationQuality) {#setquality}

Sets the quality.

```java
public final void setQuality(RasterizationQuality value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | RasterizationQuality | The quality. |

### setRenderMode(RenderMode) {#setrendermode}

Sets render mode for DXF/DWG drawings: vector (useful for 2D drawings, default) or raster (useful for exporting 3D models).

```java
public final void setRenderMode(RenderMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | RenderMode | render mode for DXF/DWG drawings: vector (useful for 2D drawings, default) or raster (useful for exporting 3D models). |

### setRenderMode3D(RenderMode3D) {#setrendermode3d}

Sets 3D render mode.

```java
public final void setRenderMode3D(RenderMode3D value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | RenderMode3D | 3D render mode. |

### setScaleMethod(ScaleType) {#setscalemethod}

Sets scale method for automatic adjust of image size.

```java
public void setScaleMethod(ScaleType value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ScaleType | scale method for automatic adjust of image size. |

### setShxCodePages(List&lt;ShxCodePage&gt;) {#setshxcodepages}

Sets the SHX sources.

```java
public final void setShxCodePages(List<ShxCodePage> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<ShxCodePage> | The SHX sources. |

### setShxFonts(String[]) {#setshxfonts}

Sets paths to SHX fonts to be used at export.

```java
public final void setShxFonts(String[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String[] | paths to SHX fonts to be used at export. |

### setShxSources(Map&lt;String,InputStream&gt;) {#setshxsources}

Sets the SHX sources.

The SHX sources.

```java
public final void setShxSources(Map<String,InputStream> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Map<String,InputStream> | the SHX sources. |

### setVisibilityMode(VisibilityMode) {#setvisibilitymode}

Sets object visibility check mode.

```java
public final void setVisibilityMode(VisibilityMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | VisibilityMode | object visibility check mode. |

### setZoom(float) {#setzoom}

Sets the drawing zoom relative to the output canvas.
Setting this property also enables the explicit no-scaling mode used by the renderer.

```java
public void setZoom(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | zoom factor; `1.0` is an exact fit |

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

* class [VectorRasterizationOptions](../vectorrasterizationoptions/)
* namespace [com.aspose.cad.imageoptions](../../com.aspose.cad.imageoptions/)
* assembly [Aspose.CAD](../../)

