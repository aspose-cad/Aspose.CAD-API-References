---
title: "BmpOptions Class"
linktitle: "BmpOptions"
articleTitle: "BmpOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.BmpOptions class. The bmp file format creation options."
type: docs
weight: 30
url: "/java/com.aspose.cad.imageoptions/bmpoptions/"
keywords: "BmpOptions, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## BmpOptions class

The bmp file format creation options.

```java
public class BmpOptions extends ImageOptionsBase
```

## Constructors

| Name | Description |
| --- | --- |
| [BmpOptions](#constructor)() | Initializes a new instance of the `BmpOptions` class. |
| [BmpOptions](#constructor_1)(BmpOptions) | Initializes a new instance of the `BmpOptions` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBitsPerPixel](#getbitsperpixel)() | Returns the image bits per pixel count. |
| [getClass](#getclass)() |  |
| [getCompression](#getcompression)() | Returns the compression. |
| [getHorizontalResolution](#gethorizontalresolution)() | Deprecated. |
| [getInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#getinterruptiontoken)() | Token that can be used to interrupt export operation |
| [getLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#getlayers)() | Returns a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [getOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#getoutputmode)() | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [getPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpalette)() | Returns the color palette. |
| [getPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpc3file)() | Returns the PC3 file full name. |
| [getRenderToGraphicsBound](../../com.aspose.cad.imageoptions/imageoptionsbase/#getrendertographicsbound)() | Returns a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [getResolutionSettings](../../com.aspose.cad.imageoptions/imageoptionsbase/#getresolutionsettings)() | Returns the resolution settings. |
| [getRotation](../../com.aspose.cad.imageoptions/imageoptionsbase/#getrotation)() | Returns the parameter for rotate, flip, or rotate and flip the image.. |
| [getSource](../../com.aspose.cad.imageoptions/imageoptionsbase/#getsource)() | Returns the source to create image in. |
| [getTargetFormat](#gettargetformat)() |  |
| [getTimeout](../../com.aspose.cad.imageoptions/imageoptionsbase/#gettimeout)() | Timeout value for export operation (in milliseconds). |
| [getUserWatermarkColor](../../com.aspose.cad.imageoptions/imageoptionsbase/#getuserwatermarkcolor)() | Color for user-generated watermark. |
| [getUserWatermarkText](../../com.aspose.cad.imageoptions/imageoptionsbase/#getuserwatermarktext)() | Text for user-generated watermark. |
| [getVectorRasterizationOptions](../../com.aspose.cad.imageoptions/imageoptionsbase/#getvectorrasterizationoptions)() | Returns the vector rasterization options. |
| [getVerticalResolution](#getverticalresolution)() | Deprecated. |
| [getXmpData](../../com.aspose.cad.imageoptions/imageoptionsbase/#getxmpdata)() | Returns the XMP metadata container. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setBitsPerPixel](#setbitsperpixel)(int) | Sets the image bits per pixel count. |
| [setCompression](#setcompression)(long) | Sets the compression. |
| [setHorizontalResolution](#sethorizontalresolution)(double) | Deprecated. |
| [setInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#setinterruptiontoken)(InterruptionToken) | Token that can be used to interrupt export operation |
| [setLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#setlayers)(String[]) | Sets a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [setOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#setoutputmode)(CadOutputMode) | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [setPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpalette)(IColorPalette) | Sets the color palette. |
| [setPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpc3file)(String) | Sets the PC3 file full name. |
| [setRenderToGraphicsBound](../../com.aspose.cad.imageoptions/imageoptionsbase/#setrendertographicsbound)(boolean) | Sets a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [setResolutionSettings](../../com.aspose.cad.imageoptions/imageoptionsbase/#setresolutionsettings)(ResolutionSetting) | Sets the resolution settings. |
| [setRotation](../../com.aspose.cad.imageoptions/imageoptionsbase/#setrotation)(int) | Sets the parameter for rotate, flip, or rotate and flip the image.. |
| [setSource](../../com.aspose.cad.imageoptions/imageoptionsbase/#setsource)(Source) | Sets the source to create image in. |
| [setTimeout](../../com.aspose.cad.imageoptions/imageoptionsbase/#settimeout)(int) | Timeout value for export operation (in milliseconds) |
| [setUserWatermarkColor](../../com.aspose.cad.imageoptions/imageoptionsbase/#setuserwatermarkcolor)(Color) | Color for user-generated watermark. |
| [setUserWatermarkText](../../com.aspose.cad.imageoptions/imageoptionsbase/#setuserwatermarktext)(String) | Text for user-generated watermark. |
| [setVectorRasterizationOptions](../../com.aspose.cad.imageoptions/imageoptionsbase/#setvectorrasterizationoptions)(VectorRasterizationOptions) | Sets the vector rasterization options. |
| [setVerticalResolution](#setverticalresolution)(double) | Deprecated. |
| [setXmpData](../../com.aspose.cad.imageoptions/imageoptionsbase/#setxmpdata)(XmpPacketWrapper) | Sets the XMP metadata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### BmpOptions() {#constructor}

Initializes a new instance of the `BmpOptions` class.

### BmpOptions(BmpOptions) {#constructor_1}

Initializes a new instance of the `BmpOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| bmpOptions | BmpOptions | The BMP options. |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBitsPerPixel() {#getbitsperpixel}

Returns the image bits per pixel count.

```java
public int getBitsPerPixel()
```

**Returns:** The image bits per pixel count.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCompression() {#getcompression}

Returns the compression.

```java
public long getCompression()
```

**Returns:** The compression.

### getHorizontalResolution() {#gethorizontalresolution}

Deprecated.

```java
public double getHorizontalResolution()
```

**Returns:** The horizontal resolution.

Returns the horizontal resolution. Note due to the rounding the resulting resolution may slightly differ from the passed.

### getTargetFormat() {#gettargetformat}

```java
public FileFormat getTargetFormat()
```

**Returns:** [FileFormat](../../../com.aspose.cad/fileformat/)

### getVerticalResolution() {#getverticalresolution}

Deprecated.

```java
public double getVerticalResolution()
```

**Returns:** The vertical resolution.

Returns the vertical resolution. Note due to the rounding the resulting resolution may slightly differ from the passed.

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

### setBitsPerPixel(int) {#setbitsperpixel}

Sets the image bits per pixel count.

```java
public void setBitsPerPixel(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The image bits per pixel count. |

### setCompression(long) {#setcompression}

Sets the compression.

```java
public void setCompression(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | The compression. |

### setHorizontalResolution(double) {#sethorizontalresolution}

Deprecated.

```java
public void setHorizontalResolution(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the horizontal resolution. Note due to the rounding the resulting resolution may slightly differ from the passed. |

Sets the horizontal resolution. Note due to the rounding the resulting resolution may slightly differ from the passed.

### setVerticalResolution(double) {#setverticalresolution}

Deprecated.

```java
public void setVerticalResolution(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the vertical resolution. Note due to the rounding the resulting resolution may slightly differ from the passed. |

Sets the vertical resolution. Note due to the rounding the resulting resolution may slightly differ from the passed.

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

