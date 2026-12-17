---
title: "JpegOptions Class"
linktitle: "JpegOptions"
articleTitle: "JpegOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.JpegOptions class. The jpeg file format create options."
type: docs
weight: 290
url: "/java/com.aspose.cad.imageoptions/jpegoptions/"
keywords: "JpegOptions, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## JpegOptions class

The jpeg file format create options.

```java
public class JpegOptions extends ImageOptionsBase
```

## Constructors

| Name | Description |
| --- | --- |
| [JpegOptions](#constructor)() | Initializes a new instance of the `JpegOptions` class. |
| [JpegOptions](#constructor_1)(JpegOptions) | Initializes a new instance of the `JpegOptions` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getCmykColorProfile](#getcmykcolorprofile)() | The destination CMYK color profile for CMYK jpeg images. Use for saving images. Must be in pair with RGBColorProfile for correct color conversion. |
| [getColorType](#getcolortype)() | Returns the color type for jpeg image. |
| [getComment](#getcomment)() | Returns the jpeg file comment. |
| [getCompressionType](#getcompressiontype)() | Returns the compression type. |
| [getExifData](#getexifdata)() | Get or set exif data container. |
| [getInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#getinterruptiontoken)() | Token that can be used to interrupt export operation |
| [getJfif](#getjfif)() | Returns the jfif. |
| [getLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#getlayers)() | Returns a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [getOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#getoutputmode)() | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [getPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpalette)() | Returns the color palette. |
| [getPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpc3file)() | Returns the PC3 file full name. |
| [getQuality](#getquality)() | Returns image quality. |
| [getRdOptSettings](#getrdoptsettings)() | Returns the RD optimizer settings. |
| [getRenderToGraphicsBound](../../com.aspose.cad.imageoptions/imageoptionsbase/#getrendertographicsbound)() | Returns a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [getResolutionSettings](../../com.aspose.cad.imageoptions/imageoptionsbase/#getresolutionsettings)() | Returns the resolution settings. |
| [getRgbColorProfile](#getrgbcolorprofile)() | The destination RGB color profile for CMYK jpeg images. Use for saving images. Must be in pair with CMYKColorProfile for correct color conversion. |
| [getRotation](../../com.aspose.cad.imageoptions/imageoptionsbase/#getrotation)() | Returns the parameter for rotate, flip, or rotate and flip the image.. |
| [getScaledQuality](#getscaledquality)() | The scaled quality. |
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
| [setCmykColorProfile](#setcmykcolorprofile)(StreamSource) | The destination CMYK color profile for CMYK jpeg images. Use for saving images. Must be in pair with RGBColorProfile for correct color conversion. |
| [setColorType](#setcolortype)(JpegCompressionColorMode) | Sets the color type for jpeg image. |
| [setComment](#setcomment)(String) | Sets the jpeg file comment. |
| [setCompressionType](#setcompressiontype)(int) | Sets the compression type. |
| [setExifData](#setexifdata)(JpegExifData) | Get or set exif data container |
| [setInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#setinterruptiontoken)(InterruptionToken) | Token that can be used to interrupt export operation |
| [setJfif](#setjfif)(JFIFData) | Sets the jfif. |
| [setLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#setlayers)(String[]) | Sets a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [setOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#setoutputmode)(CadOutputMode) | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [setPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpalette)(IColorPalette) | Sets the color palette. |
| [setPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpc3file)(String) | Sets the PC3 file full name. |
| [setQuality](#setquality)(int) | Sets image quality. |
| [setRdOptSettings](#setrdoptsettings)(RdOptimizerSettings) | Sets the RD optimizer settings. |
| [setRenderToGraphicsBound](../../com.aspose.cad.imageoptions/imageoptionsbase/#setrendertographicsbound)(boolean) | Sets a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [setResolutionSettings](../../com.aspose.cad.imageoptions/imageoptionsbase/#setresolutionsettings)(ResolutionSetting) | Sets the resolution settings. |
| [setRgbColorProfile](#setrgbcolorprofile)(StreamSource) | The destination RGB color profile for CMYK jpeg images. Use for saving images. Must be in pair with CMYKColorProfile for correct color conversion. |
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

### JpegOptions() {#constructor}

Initializes a new instance of the `JpegOptions` class.

### JpegOptions(JpegOptions) {#constructor_1}

Initializes a new instance of the `JpegOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| jpegOptions | JpegOptions | The JPEG options. |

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

### getCmykColorProfile() {#getcmykcolorprofile}

The destination CMYK color profile for CMYK jpeg images. Use for saving images. Must be in pair with RGBColorProfile for correct color conversion.

```java
public StreamSource getCmykColorProfile()
```

**Returns:** the destination CMYK color profile for CMYK jpeg images. Use for saving images. Must be in pair with RGBColorProfile for correct color conversion.

### getColorType() {#getcolortype}

Returns the color type for jpeg image.

```java
public JpegCompressionColorMode getColorType()
```

**Returns:** the color type for jpeg image.

### getComment() {#getcomment}

Returns the jpeg file comment.

```java
public String getComment()
```

**Returns:** the jpeg file comment.

### getCompressionType() {#getcompressiontype}

Returns the compression type.

```java
public int getCompressionType()
```

**Returns:** the compression type.

### getExifData() {#getexifdata}

Get or set exif data container.

```java
public JpegExifData getExifData()
```

**Returns:** get or set exif data container.

### getJfif() {#getjfif}

Returns the jfif.

```java
public JFIFData getJfif()
```

**Returns:** the jfif.

### getQuality() {#getquality}

Returns image quality.

```java
public int getQuality()
```

**Returns:** image quality.

### getRdOptSettings() {#getrdoptsettings}

Returns the RD optimizer settings.

```java
public RdOptimizerSettings getRdOptSettings()
```

**Returns:** The RD optimizer settings.

### getRgbColorProfile() {#getrgbcolorprofile}

The destination RGB color profile for CMYK jpeg images. Use for saving images. Must be in pair with CMYKColorProfile for correct color conversion.

```java
public StreamSource getRgbColorProfile()
```

**Returns:** the destination RGB color profile for CMYK jpeg images. Use for saving images. Must be in pair with CMYKColorProfile for correct color conversion.

### getScaledQuality() {#getscaledquality}

The scaled quality.

```java
public int getScaledQuality()
```

**Returns:** the scaled quality.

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

### setCmykColorProfile(StreamSource) {#setcmykcolorprofile}

The destination CMYK color profile for CMYK jpeg images. Use for saving images. Must be in pair with RGBColorProfile for correct color conversion.

```java
public void setCmykColorProfile(StreamSource value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StreamSource | The value to set. |

### setColorType(JpegCompressionColorMode) {#setcolortype}

Sets the color type for jpeg image.

```java
public void setColorType(JpegCompressionColorMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | JpegCompressionColorMode | The value to set. |

### setComment(String) {#setcomment}

Sets the jpeg file comment.

```java
public void setComment(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setCompressionType(int) {#setcompressiontype}

Sets the compression type.

```java
public void setCompressionType(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setExifData(JpegExifData) {#setexifdata}

Get or set exif data container

```java
public void setExifData(JpegExifData value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | JpegExifData | The value to set. |

### setJfif(JFIFData) {#setjfif}

Sets the jfif.

```java
public void setJfif(JFIFData value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | JFIFData | The value to set. |

### setQuality(int) {#setquality}

Sets image quality.

```java
public void setQuality(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setRdOptSettings(RdOptimizerSettings) {#setrdoptsettings}

Sets the RD optimizer settings.

```java
public void setRdOptSettings(RdOptimizerSettings value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | RdOptimizerSettings | The RD optimizer settings. |

### setRgbColorProfile(StreamSource) {#setrgbcolorprofile}

The destination RGB color profile for CMYK jpeg images. Use for saving images. Must be in pair with CMYKColorProfile for correct color conversion.

```java
public void setRgbColorProfile(StreamSource value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StreamSource | The value to set. |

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

