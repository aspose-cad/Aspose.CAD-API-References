---
title: "DxfOptions Class"
linktitle: "DxfOptions"
articleTitle: "DxfOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.DxfOptions class. Class for DXF format output creation options"
type: docs
weight: 140
url: "/java/com.aspose.cad.imageoptions/dxfoptions/"
keywords: "DxfOptions, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DxfOptions class

Class for DXF format output creation options

```java
public class DxfOptions extends ImageOptionsBase implements ITextAsLinesOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [DxfOptions](#constructor)() | Initializes a new instance of the DxfOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBezierPointCount](#getbezierpointcount)() | How many points to generate when converting Bezier curves to polylines if OutputMode is Render |
| [getClass](#getclass)() |  |
| [getConvertMeshToLines](#getconvertmeshtolines)() | Returns a value indicating whether mesh geometry (e.g. 3D shells from DWF) should be exported as lines (wireframe) instead of MESH entities, so the resulting DXF contains only lines. Enabled by default: DWF to DXF conversion never produces meshes unless this is set to `false`. |
| [getConvertTextBeziers](#getconverttextbeziers)() | whether to convert Bezier curves in text outlines to multipoint polylines (converted to 4 points if false) f OutputMode is Render |
| [getDxfFileFormat](#getdxffileformat)() | Returns the DXF file format. |
| [getInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#getinterruptiontoken)() | Token that can be used to interrupt export operation |
| [getLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#getlayers)() | Returns a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [getMergeLinesInsideContour](#getmergelinesinsidecontour)() | Returns whether the sequence of polylines forming the contour should be merged into a single polyline. |
| [getOriginPosition](#getoriginposition)() | Returns the origin position. |
| [getOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#getoutputmode)() | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [getPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpalette)() | Returns the color palette. |
| [getPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpc3file)() | Returns the PC3 file full name. |
| [getPrettyFormatting](#getprettyformatting)() | Returns the pretty formatting. |
| [getRenderToGraphicsBound](../../com.aspose.cad.imageoptions/imageoptionsbase/#getrendertographicsbound)() | Returns a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [getResolutionSettings](../../com.aspose.cad.imageoptions/imageoptionsbase/#getresolutionsettings)() | Returns the resolution settings. |
| [getRotation](../../com.aspose.cad.imageoptions/imageoptionsbase/#getrotation)() | Returns the parameter for rotate, flip, or rotate and flip the image.. |
| [getSource](../../com.aspose.cad.imageoptions/imageoptionsbase/#getsource)() | Returns the source to create image in. |
| [getTargetFormat](#gettargetformat)() |  |
| [getTextAsLines](#gettextaslines)() | Returns a value indicating whether [text as lines] if OutputMode is Render. |
| [getTimeout](../../com.aspose.cad.imageoptions/imageoptionsbase/#gettimeout)() | Timeout value for export operation (in milliseconds). |
| [getTryConvertToMesh](#gettryconverttomesh)() | Returns a value indicating whether to attempt converting the file format to MESH. |
| [getUserWatermarkColor](../../com.aspose.cad.imageoptions/imageoptionsbase/#getuserwatermarkcolor)() | Color for user-generated watermark. |
| [getUserWatermarkText](../../com.aspose.cad.imageoptions/imageoptionsbase/#getuserwatermarktext)() | Text for user-generated watermark. |
| [getVectorRasterizationOptions](../../com.aspose.cad.imageoptions/imageoptionsbase/#getvectorrasterizationoptions)() | Returns the vector rasterization options. |
| [getVersion](#getversion)() | Version of output DXF format |
| [getXmpData](../../com.aspose.cad.imageoptions/imageoptionsbase/#getxmpdata)() | Returns the XMP metadata container. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setBezierPointCount](#setbezierpointcount)(byte) | How many points to generate when converting Bezier curves to polylines if OutputMode is Render |
| [setConvertMeshToLines](#setconvertmeshtolines)(boolean) | Sets a value indicating whether mesh geometry (e.g. 3D shells from DWF) should be exported as lines (wireframe) instead of MESH entities, so the resulting DXF contains only lines. Enabled by default: DWF to DXF conversion never produces meshes unless this is set to `false`. |
| [setConvertTextBeziers](#setconverttextbeziers)(boolean) | whether to convert Bezier curves in text outlines to multipoint polylines (converted to 4 points if false) f OutputMode is Render |
| [setDxfFileFormat](#setdxffileformat)(CadFileFormat) | Sets the DXF file format. |
| [setInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#setinterruptiontoken)(InterruptionToken) | Token that can be used to interrupt export operation |
| [setLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#setlayers)(String[]) | Sets a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [setMergeLinesInsideContour](#setmergelinesinsidecontour)(boolean) | Sets whether the sequence of polylines forming the contour should be merged into a single polyline. |
| [setOriginPosition](#setoriginposition)(Point3D) | Sets the origin position. |
| [setOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#setoutputmode)(CadOutputMode) | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [setPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpalette)(IColorPalette) | Sets the color palette. |
| [setPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpc3file)(String) | Sets the PC3 file full name. |
| [setPrettyFormatting](#setprettyformatting)(boolean) | Sets the pretty formatting. |
| [setRenderToGraphicsBound](../../com.aspose.cad.imageoptions/imageoptionsbase/#setrendertographicsbound)(boolean) | Sets a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [setResolutionSettings](../../com.aspose.cad.imageoptions/imageoptionsbase/#setresolutionsettings)(ResolutionSetting) | Sets the resolution settings. |
| [setRotation](../../com.aspose.cad.imageoptions/imageoptionsbase/#setrotation)(int) | Sets the parameter for rotate, flip, or rotate and flip the image.. |
| [setSource](../../com.aspose.cad.imageoptions/imageoptionsbase/#setsource)(Source) | Sets the source to create image in. |
| [setTextAsLines](#settextaslines)(boolean) | Sets a value indicating whether [text as lines] if OutputMode is Render. |
| [setTimeout](../../com.aspose.cad.imageoptions/imageoptionsbase/#settimeout)(int) | Timeout value for export operation (in milliseconds) |
| [setTryConvertToMesh](#settryconverttomesh)(boolean) | Sets a value indicating whether to attempt converting the file format to MESH. |
| [setUserWatermarkColor](../../com.aspose.cad.imageoptions/imageoptionsbase/#setuserwatermarkcolor)(Color) | Color for user-generated watermark. |
| [setUserWatermarkText](../../com.aspose.cad.imageoptions/imageoptionsbase/#setuserwatermarktext)(String) | Text for user-generated watermark. |
| [setVectorRasterizationOptions](../../com.aspose.cad.imageoptions/imageoptionsbase/#setvectorrasterizationoptions)(VectorRasterizationOptions) | Sets the vector rasterization options. |
| [setVersion](#setversion)(DxfOutputVersion) | Version of output DXF format |
| [setXmpData](../../com.aspose.cad.imageoptions/imageoptionsbase/#setxmpdata)(XmpPacketWrapper) | Sets the XMP metadata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DxfOptions() {#constructor}

Initializes a new instance of the DxfOptions class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBezierPointCount() {#getbezierpointcount}

How many points to generate when converting Bezier curves to polylines if OutputMode is Render

```java
public final byte getBezierPointCount()
```

**Returns:** how many points to generate when converting Bezier curves to polylines if OutputMode is Render.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getConvertMeshToLines() {#getconvertmeshtolines}

Returns a value indicating whether mesh geometry (e.g. 3D shells from DWF) should be
exported as lines (wireframe) instead of MESH entities, so the resulting DXF contains only lines.
Enabled by default: DWF to DXF conversion never produces meshes unless this is set to `false`.

```java
public final boolean getConvertMeshToLines()
```

**Returns:** a value indicating whether mesh geometry (e.g. 3D shells from DWF) should be exported as lines (wireframe) instead of MESH entities, so the resulting DXF contains only lines. Enabled by default: DWF to DXF conversion never produces meshes unless this is set to `false`.

### getConvertTextBeziers() {#getconverttextbeziers}

whether to convert Bezier curves in text outlines to multipoint polylines (converted to 4 points if false) f OutputMode is Render

```java
public final boolean getConvertTextBeziers()
```

**Returns:** whether to convert Bezier curves in text outlines to multipoint polylines (converted to 4 points if false) f OutputMode is Render.

### getDxfFileFormat() {#getdxffileformat}

Returns the DXF file format.

The DXF file format.

```java
public final CadFileFormat getDxfFileFormat()
```

**Returns:** the DXF file format.

### getMergeLinesInsideContour() {#getmergelinesinsidecontour}

Returns whether the sequence of polylines forming the contour should be merged into a single polyline.

```java
public final boolean getMergeLinesInsideContour()
```

**Returns:** whether the sequence of polylines forming the contour should be merged into a single polyline.

### getOriginPosition() {#getoriginposition}

Returns the origin position.

The origin (start) position of the items in the file
By default it set to (0,0,0)
For example
DxfOptions options = new DxfOptions();
options.OriginPosition = new Point3D(1000, 2000, 3000); //here is shift coordinates
image.Save(filename + ".dxf", options);
Result image will have items started with coordinates specified in OriginPosition

```java
public final Point3D getOriginPosition()
```

**Returns:** the origin position. The origin (start) position of the items in the file By default it set to (0,0,0) For example DxfOptions options = new DxfOptions(); options.OriginPosition = new Point3D(1000, 2000, 3000); //here is shift coordinates image.Save(filename + ".dxf", options); Result image will have items started with coordinates specified in OriginPosition.

### getPrettyFormatting() {#getprettyformatting}

Returns the pretty formatting.

```java
public final boolean getPrettyFormatting()
```

**Returns:** the pretty formatting.

### getTargetFormat() {#gettargetformat}

```java
public FileFormat getTargetFormat()
```

**Returns:** [FileFormat](../../../com.aspose.cad/fileformat/)

### getTextAsLines() {#gettextaslines}

Returns a value indicating whether [text as lines] if OutputMode is Render.

`true` if [text as lines]; otherwise, `false`.

```java
public final boolean getTextAsLines()
```

**Returns:** a value indicating whether [text as lines] if OutputMode is Render. `true` if [text as lines]; otherwise, `false`.

### getTryConvertToMesh() {#gettryconverttomesh}

Returns a value indicating whether to attempt converting the file format to MESH.

```java
public final boolean getTryConvertToMesh()
```

**Returns:** a value indicating whether to attempt converting the file format to MESH.

### getVersion() {#getversion}

Version of output DXF format

```java
public final DxfOutputVersion getVersion()
```

**Returns:** version of output DXF format.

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

### setBezierPointCount(byte) {#setbezierpointcount}

How many points to generate when converting Bezier curves to polylines if OutputMode is Render

```java
public final void setBezierPointCount(byte value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte | how many points to generate when converting Bezier curves to polylines if OutputMode is Render. |

### setConvertMeshToLines(boolean) {#setconvertmeshtolines}

Sets a value indicating whether mesh geometry (e.g. 3D shells from DWF) should be
exported as lines (wireframe) instead of MESH entities, so the resulting DXF contains only lines.
Enabled by default: DWF to DXF conversion never produces meshes unless this is set to `false`.

```java
public final void setConvertMeshToLines(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether mesh geometry (e.g. 3D shells from DWF) should be exported as lines (wireframe) instead of MESH entities, so the resulting DXF contains only lines. Enabled by default: DWF to DXF conversion never produces meshes unless this is set to `false`. |

### setConvertTextBeziers(boolean) {#setconverttextbeziers}

whether to convert Bezier curves in text outlines to multipoint polylines (converted to 4 points if false) f OutputMode is Render

```java
public final void setConvertTextBeziers(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | whether to convert Bezier curves in text outlines to multipoint polylines (converted to 4 points if false) f OutputMode is Render. |

### setDxfFileFormat(CadFileFormat) {#setdxffileformat}

Sets the DXF file format.

The DXF file format.

```java
public final void setDxfFileFormat(CadFileFormat value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadFileFormat | the DXF file format. |

### setMergeLinesInsideContour(boolean) {#setmergelinesinsidecontour}

Sets whether the sequence of polylines forming the contour should be merged into a single polyline.

```java
public final void setMergeLinesInsideContour(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | whether the sequence of polylines forming the contour should be merged into a single polyline. |

### setOriginPosition(Point3D) {#setoriginposition}

Sets the origin position.

The origin (start) position of the items in the file
By default it set to (0,0,0)
For example
DxfOptions options = new DxfOptions();
options.OriginPosition = new Point3D(1000, 2000, 3000); //here is shift coordinates
image.Save(filename + ".dxf", options);
Result image will have items started with coordinates specified in OriginPosition

```java
public final void setOriginPosition(Point3D value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Point3D | the origin position. The origin (start) position of the items in the file By default it set to (0,0,0) For example DxfOptions options = new DxfOptions(); options.OriginPosition = new Point3D(1000, 2000, 3000); //here is shift coordinates image.Save(filename + ".dxf", options); Result image will have items started with coordinates specified in OriginPosition. |

### setPrettyFormatting(boolean) {#setprettyformatting}

Sets the pretty formatting.

```java
public final void setPrettyFormatting(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | the pretty formatting. |

### setTextAsLines(boolean) {#settextaslines}

Sets a value indicating whether [text as lines] if OutputMode is Render.

`true` if [text as lines]; otherwise, `false`.

```java
public final void setTextAsLines(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether [text as lines] if OutputMode is Render. `true` if [text as lines]; otherwise, `false`. |

### setTryConvertToMesh(boolean) {#settryconverttomesh}

Sets a value indicating whether to attempt converting the file format to MESH.

```java
public final void setTryConvertToMesh(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether to attempt converting the file format to MESH. |

### setVersion(DxfOutputVersion) {#setversion}

Version of output DXF format

```java
public final void setVersion(DxfOutputVersion value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | DxfOutputVersion | version of output DXF format. |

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
* interface [ITextAsLinesOptions](../itextaslinesoptions/)
* namespace [com.aspose.cad.imageoptions](../../com.aspose.cad.imageoptions/)
* assembly [Aspose.CAD](../../)

