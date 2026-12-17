---
title: "WebPOptions Class"
linktitle: "WebPOptions"
articleTitle: "WebPOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.WebPOptions class. WEBP image options"
type: docs
weight: 590
url: "/java/com.aspose.cad.imageoptions/webpoptions/"
keywords: "WebPOptions, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## WebPOptions class

WEBP image options

```java
public class WebPOptions extends ImageOptionsBase
```

## Constructors

| Name | Description |
| --- | --- |
| [WebPOptions](#constructor)() | Initializes a new instance of the WebPOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAnimBackgroundColor](#getanimbackgroundcolor)() | Returns the color of the animation background. |
| [getAnimLoopCount](#getanimloopcount)() | Returns the animation loop count. |
| [getClass](#getclass)() |  |
| [getInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#getinterruptiontoken)() | Token that can be used to interrupt export operation |
| [getLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#getlayers)() | Returns a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [getLossless](#getlossless)() | Returns a value indicating whether this `WebPOptions` is lossless. |
| [getOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#getoutputmode)() | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [getPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpalette)() | Returns the color palette. |
| [getPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpc3file)() | Returns the PC3 file full name. |
| [getQuality](#getquality)() | Returns the quality. |
| [getRenderToGraphicsBound](../../com.aspose.cad.imageoptions/imageoptionsbase/#getrendertographicsbound)() | Returns a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [getResolutionSettings](../../com.aspose.cad.imageoptions/imageoptionsbase/#getresolutionsettings)() | Returns the resolution settings. |
| [getRotation](../../com.aspose.cad.imageoptions/imageoptionsbase/#getrotation)() | Returns the parameter for rotate, flip, or rotate and flip the image.. |
| [getSource](../../com.aspose.cad.imageoptions/imageoptionsbase/#getsource)() | Returns the source to create image in. |
| [getTargetFormat](#gettargetformat)() |  |
| [getTimeout](../../com.aspose.cad.imageoptions/imageoptionsbase/#gettimeout)() | Timeout value for export operation (in milliseconds). |
| [getUserWatermarkColor](../../com.aspose.cad.imageoptions/imageoptionsbase/#getuserwatermarkcolor)() | Color for user-generated watermark. |
| [getUserWatermarkText](../../com.aspose.cad.imageoptions/imageoptionsbase/#getuserwatermarktext)() | Text for user-generated watermark. |
| [getVectorRasterizationOptions](../../com.aspose.cad.imageoptions/imageoptionsbase/#getvectorrasterizationoptions)() | Returns the vector rasterization options. |
| [getXmpData](../../com.aspose.cad.imageoptions/imageoptionsbase/#getxmpdata)() | Returns the XMP metadata container. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAnimBackgroundColor](#setanimbackgroundcolor)(long) | Sets the color of the animation background. |
| [setAnimLoopCount](#setanimloopcount)(int) | Sets the animation loop count. |
| [setInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#setinterruptiontoken)(InterruptionToken) | Token that can be used to interrupt export operation |
| [setLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#setlayers)(String[]) | Sets a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [setLossless](#setlossless)(boolean) | Sets a value indicating whether this `WebPOptions` is lossless. |
| [setOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#setoutputmode)(CadOutputMode) | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [setPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpalette)(IColorPalette) | Sets the color palette. |
| [setPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpc3file)(String) | Sets the PC3 file full name. |
| [setQuality](#setquality)(float) | Sets the quality. |
| [setRenderToGraphicsBound](../../com.aspose.cad.imageoptions/imageoptionsbase/#setrendertographicsbound)(boolean) | Sets a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [setResolutionSettings](../../com.aspose.cad.imageoptions/imageoptionsbase/#setresolutionsettings)(ResolutionSetting) | Sets the resolution settings. |
| [setRotation](../../com.aspose.cad.imageoptions/imageoptionsbase/#setrotation)(int) | Sets the parameter for rotate, flip, or rotate and flip the image.. |
| [setSource](../../com.aspose.cad.imageoptions/imageoptionsbase/#setsource)(Source) | Sets the source to create image in. |
| [setTimeout](../../com.aspose.cad.imageoptions/imageoptionsbase/#settimeout)(int) | Timeout value for export operation (in milliseconds) |
| [setUserWatermarkColor](../../com.aspose.cad.imageoptions/imageoptionsbase/#setuserwatermarkcolor)(Color) | Color for user-generated watermark. |
| [setUserWatermarkText](../../com.aspose.cad.imageoptions/imageoptionsbase/#setuserwatermarktext)(String) | Text for user-generated watermark. |
| [setVectorRasterizationOptions](../../com.aspose.cad.imageoptions/imageoptionsbase/#setvectorrasterizationoptions)(VectorRasterizationOptions) | Sets the vector rasterization options. |
| [setXmpData](../../com.aspose.cad.imageoptions/imageoptionsbase/#setxmpdata)(XmpPacketWrapper) | Sets the XMP metadata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### WebPOptions() {#constructor}

Initializes a new instance of the WebPOptions class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAnimBackgroundColor() {#getanimbackgroundcolor}

Returns the color of the animation background.

```java
public final long getAnimBackgroundColor()
```

**Returns:** The color of the animation background.

### getAnimLoopCount() {#getanimloopcount}

Returns the animation loop count.

```java
public final int getAnimLoopCount()
```

**Returns:** The animation loop count, 0 - infinity.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getLossless() {#getlossless}

Returns a value indicating whether this [`WebPOptions`](../webpoptions/) is lossless.

```java
public final boolean getLossless()
```

**Returns:** `true` if lossless; otherwise, `false`.

### getQuality() {#getquality}

Returns the quality.

```java
public final float getQuality()
```

**Returns:** The quality.

### getTargetFormat() {#gettargetformat}

```java
public FileFormat getTargetFormat()
```

**Returns:** [FileFormat](../../../com.aspose.cad/fileformat/)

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

### setAnimBackgroundColor(long) {#setanimbackgroundcolor}

Sets the color of the animation background.

```java
public final void setAnimBackgroundColor(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | The color of the animation background. |

### setAnimLoopCount(int) {#setanimloopcount}

Sets the animation loop count.

```java
public final void setAnimLoopCount(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The animation loop count, 0 - infinity. |

### setLossless(boolean) {#setlossless}

Sets a value indicating whether this [`WebPOptions`](../webpoptions/) is lossless.

```java
public final void setLossless(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | `true` if lossless; otherwise, `false`. |

### setQuality(float) {#setquality}

Sets the quality.

```java
public final void setQuality(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float | The quality. |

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

