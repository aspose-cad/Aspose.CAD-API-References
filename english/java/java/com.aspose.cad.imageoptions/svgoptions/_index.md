---
title: "SvgOptions Class"
linktitle: "SvgOptions"
articleTitle: "SvgOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.SvgOptions class. The SVG file format creation options. Use this class with the `Image` `save(...)` methods to control text conve..."
type: docs
weight: 520
url: "/java/com.aspose.cad.imageoptions/svgoptions/"
keywords: "SvgOptions, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## SvgOptions class

The SVG file format creation options.

Use this class with the `Image` `save(...)` methods
to control text conversion, grouping, layer metadata, resource handling and
thin-line scaling in the generated SVG.

```java
public class SvgOptions extends ImageOptionsBase implements ITextAsShapesOptions
```

## Examples

```java
try (Image image = Image.load("drawing.dwg")) {
    SvgOptions options = new SvgOptions();
    options.setTextAsShapes(false);
    options.setExportLayers(true);
    image.save("drawing.svg", options);
}
```

## Constructors

| Name | Description |
| --- | --- |
| [SvgOptions](#constructor)() | Initializes a new instance of the SvgOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getCallback](#getcallback)() | Returns the resource callback used during SVG export. The callback can choose whether fonts and raster images are embedded in the SVG or written to caller-managed streams and external files. |
| [getClass](#getclass)() |  |
| [getExportEntityIDs](#getexportentityids)() | Whether to include source file entity IDs into output - specific per-source-format support is needed |
| [getExportLayers](#getexportlayers)() | Whether to add layer information to exported entities - specific per-source-format support is needed |
| [getGroupingMode](#getgroupingmode)() | Whether to group objects. |
| [getInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#getinterruptiontoken)() | Token that can be used to interrupt export operation |
| [getLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#getlayers)() | Returns a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [getMinimumAbsoluteNonscaledLinewidth](#getminimumabsolutenonscaledlinewidth)() | Lines with width in pixels less than this will be rescaled if absolute rescaling threshold |
| [getMinimumLinewidth](#getminimumlinewidth)() | minimum width of the line relative to minimum non-rescaled linewidth. A line with width of 0 would be drawn with this width if rescaling is used ( as it is by default), lines thicker than that will be drawn thicker until they reach rescaling threshold, lines thicker than that won't be rescaled. |
| [getMinimumRelativeLinewidthRatio](#getminimumrelativelinewidthratio)() | Lines with width less than image's size\minimumRelativeLinewidthRatio will be rescaled if relative rescaling threshold is used. A smaller dimension is picked as image size. |
| [getOmitDeclaration](#getomitdeclaration)() | Whether to omit DOCTYPE declaration - embedded SVG doesn't need it. |
| [getOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#getoutputmode)() | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [getPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpalette)() | Returns the color palette. |
| [getPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpc3file)() | Returns the PC3 file full name. |
| [getRenderToGraphicsBound](../../com.aspose.cad.imageoptions/imageoptionsbase/#getrendertographicsbound)() | Returns a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [getRescaleSubpixelLinewidths](#getrescalesubpixellinewidths)() | Whether sub-pixel linewidths should be rescaled. If set to true, lines thinner than a width specified by other options will be drawn thicker, asymptotically approaching the minimum width |
| [getResolutionSettings](../../com.aspose.cad.imageoptions/imageoptionsbase/#getresolutionsettings)() | Returns the resolution settings. |
| [getRotation](../../com.aspose.cad.imageoptions/imageoptionsbase/#getrotation)() | Returns the parameter for rotate, flip, or rotate and flip the image.. |
| [getSource](../../com.aspose.cad.imageoptions/imageoptionsbase/#getsource)() | Returns the source to create image in. |
| [getTargetFormat](#gettargetformat)() |  |
| [getTextAsShapes](#gettextasshapes)() | Returns a value indicating whether text must be converted as shapes. By default text will be converted to shapes, so it won't be selectable. |
| [getTimeout](../../com.aspose.cad.imageoptions/imageoptionsbase/#gettimeout)() | Timeout value for export operation (in milliseconds). |
| [getUseAbsoluteRescaling](#getuseabsoluterescaling)() | Returns how the minimum non-rescaled line width is interpreted. When `true`, the threshold is measured in pixels and comes from [`SvgOptions.getMinimumAbsoluteNonscaledLinewidth()`](./getminimumabsolutenonscaledlinewidth/). When `false`, the threshold is relative to the image size and comes from [`SvgOptions.getMinimumRelativeLinewidthRatio()`](./getminimumrelativelinewidthratio/). |
| [getUserWatermarkColor](../../com.aspose.cad.imageoptions/imageoptionsbase/#getuserwatermarkcolor)() | Color for user-generated watermark. |
| [getUserWatermarkText](../../com.aspose.cad.imageoptions/imageoptionsbase/#getuserwatermarktext)() | Text for user-generated watermark. |
| [getVectorRasterizationOptions](../../com.aspose.cad.imageoptions/imageoptionsbase/#getvectorrasterizationoptions)() | Returns the vector rasterization options. |
| [getXmpData](../../com.aspose.cad.imageoptions/imageoptionsbase/#getxmpdata)() | Returns the XMP metadata container. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCallback](#setcallback)(ISvgResourceKeeperCallback) | Sets the resource callback used during SVG export. Install a callback to intercept font, raster-image and final SVG data; pass `null` to restore the default resource handling. |
| [setExportEntityIDs](#setexportentityids)(boolean) | Whether to include source file entity IDs into output - specific per-source-format support is needed |
| [setExportLayers](#setexportlayers)(boolean) | Whether to add layer information to exported entities - specific per-source-format support is needed |
| [setGroupingMode](#setgroupingmode)(GroupingMode) | Whether to group objects |
| [setInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#setinterruptiontoken)(InterruptionToken) | Token that can be used to interrupt export operation |
| [setLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#setlayers)(String[]) | Sets a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [setMinimumAbsoluteNonscaledLinewidth](#setminimumabsolutenonscaledlinewidth)(float) | Lines with width in pixels less than this will be rescaled if absolute rescaling threshold |
| [setMinimumLinewidth](#setminimumlinewidth)(float) | minimum width of the line relative to minimum non-rescaled linewidth. A line with width of 0 would be drawn with this width if rescaling is used ( as it is by default), lines thicker than that will be drawn thicker until they reach rescaling threshold, lines thicker than that won't be rescaled. |
| [setMinimumRelativeLinewidthRatio](#setminimumrelativelinewidthratio)(float) | Lines with width less than image's size\minimumRelativeLinewidthRatio will be rescaled if relative rescaling threshold is used. A smaller dimension is picked as image size. |
| [setOmitDeclaration](#setomitdeclaration)(boolean) | Whether to omit DOCTYPE declaration - embedded SVG doesn't need it. |
| [setOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#setoutputmode)(CadOutputMode) | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [setPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpalette)(IColorPalette) | Sets the color palette. |
| [setPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpc3file)(String) | Sets the PC3 file full name. |
| [setRenderToGraphicsBound](../../com.aspose.cad.imageoptions/imageoptionsbase/#setrendertographicsbound)(boolean) | Sets a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [setRescaleSubpixelLinewidths](#setrescalesubpixellinewidths)(boolean) | Whether sub-pixel linewidths should be rescaled. If set to true, lines thinner than a width specified by other options will be drawn thicker, asymptotically approaching the minimum width |
| [setResolutionSettings](../../com.aspose.cad.imageoptions/imageoptionsbase/#setresolutionsettings)(ResolutionSetting) | Sets the resolution settings. |
| [setRotation](../../com.aspose.cad.imageoptions/imageoptionsbase/#setrotation)(int) | Sets the parameter for rotate, flip, or rotate and flip the image.. |
| [setSource](../../com.aspose.cad.imageoptions/imageoptionsbase/#setsource)(Source) | Sets the source to create image in. |
| [setTextAsShapes](#settextasshapes)(boolean) | Sets a value indicating whether text must be converted as shapes. By default text will be converted to shapes, so it won't be selectable. |
| [setTimeout](../../com.aspose.cad.imageoptions/imageoptionsbase/#settimeout)(int) | Timeout value for export operation (in milliseconds) |
| [setUseAbsoluteRescaling](#setuseabsoluterescaling)(boolean) | Selects whether thin-line thresholds are absolute or relative. |
| [setUserWatermarkColor](../../com.aspose.cad.imageoptions/imageoptionsbase/#setuserwatermarkcolor)(Color) | Color for user-generated watermark. |
| [setUserWatermarkText](../../com.aspose.cad.imageoptions/imageoptionsbase/#setuserwatermarktext)(String) | Text for user-generated watermark. |
| [setVectorRasterizationOptions](../../com.aspose.cad.imageoptions/imageoptionsbase/#setvectorrasterizationoptions)(VectorRasterizationOptions) | Sets the vector rasterization options. |
| [setXmpData](../../com.aspose.cad.imageoptions/imageoptionsbase/#setxmpdata)(XmpPacketWrapper) | Sets the XMP metadata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### SvgOptions() {#constructor}

Initializes a new instance of the SvgOptions class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getCallback() {#getcallback}

Returns the resource callback used during SVG export.
The callback can choose whether fonts and raster images are embedded in
the SVG or written to caller-managed streams and external files.

```java
public final ISvgResourceKeeperCallback getCallback()
```

**Returns:** the configured callback, or `null` when default resource
handling is used

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getExportEntityIDs() {#getexportentityids}

Whether to include source file entity IDs into output - specific per-source-format support is needed

```java
public final boolean getExportEntityIDs()
```

**Returns:** whether to include source file entity IDs into output - specific per-source-format support is needed.

### getExportLayers() {#getexportlayers}

Whether to add layer information to exported entities - specific per-source-format support is needed

```java
public final boolean getExportLayers()
```

**Returns:** whether to add layer information to exported entities - specific per-source-format support is needed.

### getGroupingMode() {#getgroupingmode}

Whether to group objects.

```java
public final GroupingMode getGroupingMode()
```

**Returns:** whether to group objects.

### getMinimumAbsoluteNonscaledLinewidth() {#getminimumabsolutenonscaledlinewidth}

Lines with width in pixels less than this will be rescaled if absolute rescaling threshold

```java
public final float getMinimumAbsoluteNonscaledLinewidth()
```

**Returns:** lines with width in pixels less than this will be rescaled if absolute rescaling threshold.

### getMinimumLinewidth() {#getminimumlinewidth}

minimum width of the line relative to minimum non-rescaled linewidth. A line with width of 0 would be drawn with this width if rescaling is used ( as it is by default), lines thicker than that will be drawn thicker until they reach rescaling threshold, lines thicker than that won't be rescaled.

```java
public final float getMinimumLinewidth()
```

**Returns:** minimum width of the line relative to minimum non-rescaled linewidth. A line with width of 0 would be drawn with this width if rescaling is used ( as it is by default), lines thicker than that will be drawn thicker until they reach rescaling threshold, lines thicker than that won't be rescaled.

### getMinimumRelativeLinewidthRatio() {#getminimumrelativelinewidthratio}

Lines with width less than image's size\minimumRelativeLinewidthRatio will be rescaled if relative rescaling threshold is used. A smaller dimension is picked as image size.

```java
public final float getMinimumRelativeLinewidthRatio()
```

**Returns:** lines with width less than image's size\minimumRelativeLinewidthRatio will be rescaled if relative rescaling threshold is used. A smaller dimension is picked as image size.

### getOmitDeclaration() {#getomitdeclaration}

Whether to omit DOCTYPE declaration - embedded SVG doesn't need it.

```java
public final boolean getOmitDeclaration()
```

**Returns:** whether to omit DOCTYPE declaration - embedded SVG doesn't need it.

### getRescaleSubpixelLinewidths() {#getrescalesubpixellinewidths}

Whether sub-pixel linewidths should be rescaled. If set to true, lines thinner than a width specified by other options will be drawn thicker, asymptotically approaching the minimum width

```java
public final boolean getRescaleSubpixelLinewidths()
```

**Returns:** whether sub-pixel linewidths should be rescaled. If set to true, lines thinner than a width specified by other options will be drawn thicker, asymptotically approaching the minimum width.

### getTargetFormat() {#gettargetformat}

```java
public FileFormat getTargetFormat()
```

**Returns:** [FileFormat](../../../com.aspose.cad/fileformat/)

### getTextAsShapes() {#gettextasshapes}

Returns a value indicating whether text must be converted as shapes. By default text will be converted to shapes, so it won't be selectable.

```java
public final boolean getTextAsShapes()
```

**Returns:** `true` if all text should be turned into SVG shapes in the conversion; otherwise, `false`.

### getUseAbsoluteRescaling() {#getuseabsoluterescaling}

Returns how the minimum non-rescaled line width is interpreted.
When `true`, the threshold is measured in pixels and comes from
[`SvgOptions.getMinimumAbsoluteNonscaledLinewidth()`](./getminimumabsolutenonscaledlinewidth/). When `false`, the
threshold is relative to the image size and comes from
[`SvgOptions.getMinimumRelativeLinewidthRatio()`](./getminimumrelativelinewidthratio/).

```java
public final boolean getUseAbsoluteRescaling()
```

**Returns:** `true` to use an absolute pixel threshold; `false`
to use a threshold relative to the image size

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

### setCallback(ISvgResourceKeeperCallback) {#setcallback}

Sets the resource callback used during SVG export.
Install a callback to intercept font, raster-image and final SVG data;
pass `null` to restore the default resource handling.

```java
public final void setCallback(ISvgResourceKeeperCallback value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ISvgResourceKeeperCallback | the callback to invoke, or `null` to use the default behavior |

### setExportEntityIDs(boolean) {#setexportentityids}

Whether to include source file entity IDs into output - specific per-source-format support is needed

```java
public final void setExportEntityIDs(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setExportLayers(boolean) {#setexportlayers}

Whether to add layer information to exported entities - specific per-source-format support is needed

```java
public final void setExportLayers(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setGroupingMode(GroupingMode) {#setgroupingmode}

Whether to group objects

```java
public final void setGroupingMode(GroupingMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | GroupingMode | The value to set. |

### setMinimumAbsoluteNonscaledLinewidth(float) {#setminimumabsolutenonscaledlinewidth}

Lines with width in pixels less than this will be rescaled if absolute rescaling threshold

```java
public final void setMinimumAbsoluteNonscaledLinewidth(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The value to set. |

### setMinimumLinewidth(float) {#setminimumlinewidth}

minimum width of the line relative to minimum non-rescaled linewidth. A line with width of 0 would be drawn with this width if rescaling is used ( as it is by default), lines thicker than that will be drawn thicker until they reach rescaling threshold, lines thicker than that won't be rescaled.

```java
public final void setMinimumLinewidth(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The value to set. |

### setMinimumRelativeLinewidthRatio(float) {#setminimumrelativelinewidthratio}

Lines with width less than image's size\minimumRelativeLinewidthRatio will be rescaled if relative rescaling threshold is used. A smaller dimension is picked as image size.

```java
public final void setMinimumRelativeLinewidthRatio(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The value to set. |

### setOmitDeclaration(boolean) {#setomitdeclaration}

Whether to omit DOCTYPE declaration - embedded SVG doesn't need it.

```java
public final void setOmitDeclaration(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setRescaleSubpixelLinewidths(boolean) {#setrescalesubpixellinewidths}

Whether sub-pixel linewidths should be rescaled. If set to true, lines thinner than a width specified by other options will be drawn thicker, asymptotically approaching the minimum width

```java
public final void setRescaleSubpixelLinewidths(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setTextAsShapes(boolean) {#settextasshapes}

Sets a value indicating whether text must be converted as shapes. By default text will be converted to shapes, so it won't be selectable.

```java
public final void setTextAsShapes(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | `true` if all text should be turned into SVG shapes in the conversion; otherwise, `false`. |

### setUseAbsoluteRescaling(boolean) {#setuseabsoluterescaling}

Selects whether thin-line thresholds are absolute or relative.

```java
public final void setUseAbsoluteRescaling(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | `true` to interpret [`SvgOptions.getMinimumAbsoluteNonscaledLinewidth()`](./getminimumabsolutenonscaledlinewidth/) in pixels; `false` to use [`SvgOptions.getMinimumRelativeLinewidthRatio()`](./getminimumrelativelinewidthratio/) |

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

* class [ImageOptionsBase](../imageoptionsbase/)
* interface [ITextAsShapesOptions](../itextasshapesoptions/)
* namespace [com.aspose.cad.imageoptions](../../com.aspose.cad.imageoptions/)
* assembly [Aspose.CAD](../../)

