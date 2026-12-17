---
title: "GifOptions Class"
linktitle: "GifOptions"
articleTitle: "GifOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.GifOptions class. The gif file format creation options."
type: docs
weight: 180
url: "/java/com.aspose.cad.imageoptions/gifoptions/"
keywords: "GifOptions, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## GifOptions class

The gif file format creation options.

```java
public class GifOptions extends ImageOptionsBase
```

## Constructors

| Name | Description |
| --- | --- |
| [GifOptions](#constructor)() | Initializes a new instance of the `GifOptions` class. |
| [GifOptions](#constructor_1)(GifOptions) | Initializes a new instance of the `GifOptions` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBackgroundColorIndex](#getbackgroundcolorindex)() | Returns the GIF background color index. |
| [getClass](#getclass)() |  |
| [getColorResolution](#getcolorresolution)() | Returns the GIF color resolution. |
| [getDoPaletteCorrection](#getdopalettecorrection)() | Returns a value indicating whether palette correction is applied. |
| [getInterlaced](#getinterlaced)() | `true` if image should be interlaced. |
| [getInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#getinterruptiontoken)() | Token that can be used to interrupt export operation |
| [getLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#getlayers)() | Returns a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [getOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#getoutputmode)() | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [getPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpalette)() | Returns the color palette. |
| [getPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpc3file)() | Returns the PC3 file full name. |
| [getPixelAspectRatio](#getpixelaspectratio)() | Returns the GIF pixel aspect ratio. |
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
| [hasTrailer](#hastrailer)() | Specifies a value indicating whether GIF has trailer. |
| [hashCode](#hashcode)() |  |
| [isPaletteSorted](#ispalettesorted)() | Returns a value indicating whether palette entries are sorted. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setBackgroundColorIndex](#setbackgroundcolorindex)(byte) | Sets the GIF background color index. |
| [setColorResolution](#setcolorresolution)(byte) | Sets the GIF color resolution. |
| [setDoPaletteCorrection](#setdopalettecorrection)(boolean) | Sets a value indicating whether palette correction is applied. |
| [setInterlaced](#setinterlaced)(boolean) | `true` if image should be interlaced. |
| [setInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#setinterruptiontoken)(InterruptionToken) | Token that can be used to interrupt export operation |
| [setLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#setlayers)(String[]) | Sets a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [setOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#setoutputmode)(CadOutputMode) | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [setPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpalette)(IColorPalette) | Sets the color palette. |
| [setPaletteSorted](#setpalettesorted)(boolean) | Sets a value indicating whether palette entries are sorted. |
| [setPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpc3file)(String) | Sets the PC3 file full name. |
| [setPixelAspectRatio](#setpixelaspectratio)(byte) | Sets the GIF pixel aspect ratio. |
| [setRenderToGraphicsBound](../../com.aspose.cad.imageoptions/imageoptionsbase/#setrendertographicsbound)(boolean) | Sets a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [setResolutionSettings](../../com.aspose.cad.imageoptions/imageoptionsbase/#setresolutionsettings)(ResolutionSetting) | Sets the resolution settings. |
| [setRotation](../../com.aspose.cad.imageoptions/imageoptionsbase/#setrotation)(int) | Sets the parameter for rotate, flip, or rotate and flip the image.. |
| [setSource](../../com.aspose.cad.imageoptions/imageoptionsbase/#setsource)(Source) | Sets the source to create image in. |
| [setTimeout](../../com.aspose.cad.imageoptions/imageoptionsbase/#settimeout)(int) | Timeout value for export operation (in milliseconds) |
| [setTrailer](#settrailer)(boolean) | Sets a value indicating whether GIF has trailer. |
| [setUserWatermarkColor](../../com.aspose.cad.imageoptions/imageoptionsbase/#setuserwatermarkcolor)(Color) | Color for user-generated watermark. |
| [setUserWatermarkText](../../com.aspose.cad.imageoptions/imageoptionsbase/#setuserwatermarktext)(String) | Text for user-generated watermark. |
| [setVectorRasterizationOptions](../../com.aspose.cad.imageoptions/imageoptionsbase/#setvectorrasterizationoptions)(VectorRasterizationOptions) | Sets the vector rasterization options. |
| [setXmpData](#setxmpdata)(XmpPacketWrapper) | Sets the XMP metadata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### GifOptions() {#constructor}

Initializes a new instance of the `GifOptions` class.

### GifOptions(GifOptions) {#constructor_1}

Initializes a new instance of the `GifOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| gifOptions | GifOptions | The GIF Options. |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBackgroundColorIndex() {#getbackgroundcolorindex}

Returns the GIF background color index.

```java
public byte getBackgroundColorIndex()
```

**Returns:** The GIF background color index.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getColorResolution() {#getcolorresolution}

Returns the GIF color resolution.

Color Resolution - Number of bits per primary color available to the original image, minus 1. This value represents the size of the entire palette from which the colors in the graphic were selected, not the number of colors actually used in the graphic. For example, if the value in this field is 3, then the palette of the original image had 4 bits per primary color available to create the image. This value should be set to indicate the richness of the original palette, even if not every color from the whole palette is available on the source machine.

```java
public byte getColorResolution()
```

**Returns:** The color resolution.

### getDoPaletteCorrection() {#getdopalettecorrection}

Returns a value indicating whether palette correction is applied.

Palette correction means that whenever image is exported to GIF the source image colors will be analyzed in order to build the best matching palette (in case image Palette does not exist or not specified in the options). The analyze process takes some time however the output image will have the best matching color palette and result is visually better.

```java
public boolean getDoPaletteCorrection()
```

**Returns:** `true` if palette correction is applied; otherwise, `false`.

### getInterlaced() {#getinterlaced}

`true` if image should be interlaced.

```java
public boolean getInterlaced()
```

**Returns:** true if image should be interlaced.

### getPixelAspectRatio() {#getpixelaspectratio}

Returns the GIF pixel aspect ratio.

Pixel Aspect Ratio - Factor used to compute an approximation of the aspect ratio of the pixel in the original image. If the value of the field is not 0, this approximation of the aspect ratio is computed based on the formula: Aspect Ratio = (Pixel Aspect Ratio + 15) / 64 The Pixel Aspect Ratio is defined to be the quotient of the pixel's width over its height. The value range in this field allows specification of the widest pixel of 4:1 to the tallest pixel of 1:4 in increments of 1/64th. Values : 0 - No aspect ratio information is given. 1..255 - Value used in the computation.

```java
public byte getPixelAspectRatio()
```

**Returns:** The GIF pixel aspect ratio.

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

### hasTrailer() {#hastrailer}

Specifies a value indicating whether GIF has trailer.

```java
public boolean hasTrailer()
```

**Returns:** `true` if GIF has trailer; otherwise, `false`.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isPaletteSorted() {#ispalettesorted}

Returns a value indicating whether palette entries are sorted.

```java
public boolean isPaletteSorted()
```

**Returns:** `true` if palette entries are sorted; otherwise, `false`.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setBackgroundColorIndex(byte) {#setbackgroundcolorindex}

Sets the GIF background color index.

```java
public void setBackgroundColorIndex(byte value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte | The GIF background color index. |

### setColorResolution(byte) {#setcolorresolution}

Sets the GIF color resolution.

Color Resolution - Number of bits per primary color available to the original image, minus 1. This value represents the size of the entire palette from which the colors in the graphic were selected, not the number of colors actually used in the graphic. For example, if the value in this field is 3, then the palette of the original image had 4 bits per primary color available to create the image. This value should be set to indicate the richness of the original palette, even if not every color from the whole palette is available on the source machine.

```java
public void setColorResolution(byte value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte | The color resolution. |

### setDoPaletteCorrection(boolean) {#setdopalettecorrection}

Sets a value indicating whether palette correction is applied.

Palette correction means that whenever image is exported to GIF the source image colors will be analyzed in order to build the best matching palette (in case image Palette does not exist or not specified in the options). The analyze process takes some time however the output image will have the best matching color palette and result is visually better.

```java
public void setDoPaletteCorrection(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | `true` if palette correction is applied; otherwise, `false`. |

### setInterlaced(boolean) {#setinterlaced}

`true` if image should be interlaced.

```java
public void setInterlaced(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setPaletteSorted(boolean) {#setpalettesorted}

Sets a value indicating whether palette entries are sorted.

```java
public void setPaletteSorted(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | `true` if palette entries are sorted; otherwise, `false`. |

### setPixelAspectRatio(byte) {#setpixelaspectratio}

Sets the GIF pixel aspect ratio.

Pixel Aspect Ratio - Factor used to compute an approximation of the aspect ratio of the pixel in the original image. If the value of the field is not 0, this approximation of the aspect ratio is computed based on the formula: Aspect Ratio = (Pixel Aspect Ratio + 15) / 64 The Pixel Aspect Ratio is defined to be the quotient of the pixel's width over its height. The value range in this field allows specification of the widest pixel of 4:1 to the tallest pixel of 1:4 in increments of 1/64th. Values : 0 - No aspect ratio information is given. 1..255 - Value used in the computation.

```java
public void setPixelAspectRatio(byte value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte | The GIF pixel aspect ratio. |

### setTrailer(boolean) {#settrailer}

Sets a value indicating whether GIF has trailer.

```java
public void setTrailer(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | `true` if GIF has trailer; otherwise, `false`. |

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

