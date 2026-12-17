---
title: "PngOptions Class"
linktitle: "PngOptions"
articleTitle: "PngOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.PngOptions class. Configures PNG export, including color model, bit depth, filtering and Deflate compression. The default output ..."
type: docs
weight: 410
url: "/java/com.aspose.cad.imageoptions/pngoptions/"
keywords: "PngOptions, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## PngOptions class

Configures PNG export, including color model, bit depth, filtering and Deflate compression.

The default output uses true color, 8-bit samples, no PNG filter and compression level 6.

```java
public class PngOptions extends ImageOptionsBase
```

## Examples

```java
CadRasterizationOptions rasterization = new CadRasterizationOptions();
rasterization.setPageWidth(1200);
rasterization.setPageHeight(800);

PngOptions png = new PngOptions();
png.setColorType(PngColorType.TruecolorWithAlpha);
png.setCompressionLevel(9);
png.setVectorRasterizationOptions(rasterization);

try (Image drawing = Image.load("drawing.dwg")) {
    drawing.save("drawing.png", png);
}
```

## Constructors

| Name | Description |
| --- | --- |
| [PngOptions](#constructor)() | Initializes a new instance of the `PngOptions` class. |
| [PngOptions](#constructor_1)(PngOptions) | Creates a copy of an existing PNG options instance. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBitDepth](#getbitdepth)() | Returns the number of bits per PNG sample. |
| [getClass](#getclass)() |  |
| [getColorType](#getcolortype)() | Returns the type of the color. |
| [getCompressionLevel](#getcompressionlevel)() | Returns the Deflate compression level. |
| [getFilterType](#getfiltertype)() | Returns the filter type used during png file save process. |
| [getInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#getinterruptiontoken)() | Token that can be used to interrupt export operation |
| [getLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#getlayers)() | Returns a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [getOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#getoutputmode)() | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [getPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpalette)() | Returns the color palette. |
| [getPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpc3file)() | Returns the PC3 file full name. |
| [getProgressive](#getprogressive)() | Returns a value indicating whether this `PngOptions` is progressive. |
| [getRenderToGraphicsBound](../../com.aspose.cad.imageoptions/imageoptionsbase/#getrendertographicsbound)() | Returns a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [getResolutionSettings](../../com.aspose.cad.imageoptions/imageoptionsbase/#getresolutionsettings)() | Returns the resolution settings. |
| [getRotation](../../com.aspose.cad.imageoptions/imageoptionsbase/#getrotation)() | Returns the parameter for rotate, flip, or rotate and flip the image.. |
| [getSource](../../com.aspose.cad.imageoptions/imageoptionsbase/#getsource)() | Returns the source to create image in. |
| [getTargetFormat](#gettargetformat)() |  |
| [getTimeout](../../com.aspose.cad.imageoptions/imageoptionsbase/#gettimeout)() | Timeout value for export operation (in milliseconds). |
| [getUserWatermarkColor](../../com.aspose.cad.imageoptions/imageoptionsbase/#getuserwatermarkcolor)() | Color for user-generated watermark. |
| [getUserWatermarkText](../../com.aspose.cad.imageoptions/imageoptionsbase/#getuserwatermarktext)() | Text for user-generated watermark. |
| [getVectorRasterizationOptions](../../com.aspose.cad.imageoptions/imageoptionsbase/#getvectorrasterizationoptions)() | Returns the vector rasterization options. |
| [getXmpData](#getxmpdata)() | Returns the XMP metadata container. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setBitDepth](#setbitdepth)(byte) | Sets the number of bits per PNG sample. Grayscale and indexed color accept 1, 2, 4 or 8 bits; true color and alpha color modes accept 8 bits. |
| [setColorType](#setcolortype)(int) | Sets the type of the color. |
| [setCompressionLevel](#setcompressionlevel)(int) | Sets the Deflate compression level. |
| [setFilterType](#setfiltertype)(int) | Sets the filter type used during png file save process. |
| [setInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#setinterruptiontoken)(InterruptionToken) | Token that can be used to interrupt export operation |
| [setLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#setlayers)(String[]) | Sets a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [setOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#setoutputmode)(CadOutputMode) | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [setPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpalette)(IColorPalette) | Sets the color palette. |
| [setPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpc3file)(String) | Sets the PC3 file full name. |
| [setProgressive](#setprogressive)(boolean) | Sets a value indicating whether this `PngOptions` is progressive. |
| [setRenderToGraphicsBound](../../com.aspose.cad.imageoptions/imageoptionsbase/#setrendertographicsbound)(boolean) | Sets a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [setResolutionSettings](../../com.aspose.cad.imageoptions/imageoptionsbase/#setresolutionsettings)(ResolutionSetting) | Sets the resolution settings. |
| [setRotation](../../com.aspose.cad.imageoptions/imageoptionsbase/#setrotation)(int) | Sets the parameter for rotate, flip, or rotate and flip the image.. |
| [setSource](../../com.aspose.cad.imageoptions/imageoptionsbase/#setsource)(Source) | Sets the source to create image in. |
| [setTimeout](../../com.aspose.cad.imageoptions/imageoptionsbase/#settimeout)(int) | Timeout value for export operation (in milliseconds) |
| [setUserWatermarkColor](../../com.aspose.cad.imageoptions/imageoptionsbase/#setuserwatermarkcolor)(Color) | Color for user-generated watermark. |
| [setUserWatermarkText](../../com.aspose.cad.imageoptions/imageoptionsbase/#setuserwatermarktext)(String) | Text for user-generated watermark. |
| [setVectorRasterizationOptions](../../com.aspose.cad.imageoptions/imageoptionsbase/#setvectorrasterizationoptions)(VectorRasterizationOptions) | Sets the vector rasterization options. |
| [setXmpData](#setxmpdata)(XmpPacketWrapper) | Sets the XMP metadata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### PngOptions() {#constructor}

Initializes a new instance of the `PngOptions` class.

### PngOptions(PngOptions) {#constructor_1}

Creates a copy of an existing PNG options instance.

| Parameter | Type | Description |
| --- | --- | --- |
| pngOptions | PngOptions | options to copy |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBitDepth() {#getbitdepth}

Returns the number of bits per PNG sample.

```java
public byte getBitDepth()
```

**Returns:** the bit depth

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getColorType() {#getcolortype}

Returns the type of the color.

```java
public int getColorType()
```

**Returns:** The type of the color.

### getCompressionLevel() {#getcompressionlevel}

Returns the Deflate compression level.

```java
public int getCompressionLevel()
```

**Returns:** a value from `0` (store mode) to `9` (maximum compression)

### getFilterType() {#getfiltertype}

Returns the filter type used during png file save process.

```java
public int getFilterType()
```

**Returns:** the filter type used during png file save process.

### getProgressive() {#getprogressive}

Returns a value indicating whether this [`PngOptions`](../pngoptions/) is progressive.

```java
public boolean getProgressive()
```

**Returns:** `true` if progressive; otherwise, `false`.

### getTargetFormat() {#gettargetformat}

```java
public FileFormat getTargetFormat()
```

**Returns:** [FileFormat](../../../com.aspose.cad/fileformat/)

### getXmpData() {#getxmpdata}

Returns the XMP metadata container.

```java
public XmpPacketWrapper getXmpData()
```

**Returns:** The XMP data container.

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

### setBitDepth(byte) {#setbitdepth}

Sets the number of bits per PNG sample. Grayscale and indexed color accept 1, 2, 4 or
8 bits; true color and alpha color modes accept 8 bits.

```java
public void setBitDepth(byte value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte | bit depth compatible with the selected color type |

### setColorType(int) {#setcolortype}

Sets the type of the color.

```java
public void setColorType(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The type of the color. |

### setCompressionLevel(int) {#setcompressionlevel}

Sets the Deflate compression level.

```java
public void setCompressionLevel(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | value from `0` (store mode) to `9` (maximum compression) |

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | if `value` is outside the `0..9` range |

### setFilterType(int) {#setfiltertype}

Sets the filter type used during png file save process.

```java
public void setFilterType(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setProgressive(boolean) {#setprogressive}

Sets a value indicating whether this [`PngOptions`](../pngoptions/) is progressive.

```java
public void setProgressive(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | `true` if progressive; otherwise, `false`. |

### setXmpData(XmpPacketWrapper) {#setxmpdata}

Sets the XMP metadata container.

```java
public void setXmpData(XmpPacketWrapper value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | XmpPacketWrapper | The XMP data container. |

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
* namespace [com.aspose.cad.imageoptions](../../com.aspose.cad.imageoptions/)
* assembly [Aspose.CAD](../../)

