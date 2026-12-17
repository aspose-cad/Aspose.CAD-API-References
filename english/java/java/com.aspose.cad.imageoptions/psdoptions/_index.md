---
title: "PsdOptions Class"
linktitle: "PsdOptions"
articleTitle: "PsdOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.PsdOptions class. The psd file format create options."
type: docs
weight: 420
url: "/java/com.aspose.cad.imageoptions/psdoptions/"
keywords: "PsdOptions, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## PsdOptions class

The psd file format create options.

```java
public class PsdOptions extends ImageOptionsBase
```

## Constructors

| Name | Description |
| --- | --- |
| [PsdOptions](#constructor)() | Initializes a new instance of the `PsdOptions` class. |
| [PsdOptions](#constructor_1)(PsdOptions) | Initializes a new instance of the `PsdOptions` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getChannelBitsCount](#getchannelbitscount)() | Returns the bits count per color channel. |
| [getChannelsCount](#getchannelscount)() | Returns the color channels count. |
| [getClass](#getclass)() |  |
| [getColorMode](#getcolormode)() | Returns the psd color mode. |
| [getCompressionMethod](#getcompressionmethod)() | Returns the psd compression method. |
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
| [getVersion](#getversion)() | Returns the psd file version. |
| [getXmpData](#getxmpdata)() | Get or set XMP data container. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setChannelBitsCount](#setchannelbitscount)(short) | Sets the bits count per color channel. |
| [setChannelsCount](#setchannelscount)(short) | Sets the color channels count. |
| [setColorMode](#setcolormode)(short) | Sets the psd color mode. |
| [setCompressionMethod](#setcompressionmethod)(short) | Sets the psd compression method. |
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
| [setVersion](#setversion)(int) | Sets the psd file version. |
| [setXmpData](#setxmpdata)(XmpPacketWrapper) | Get or set XMP data container |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### PsdOptions() {#constructor}

Initializes a new instance of the `PsdOptions` class.

### PsdOptions(PsdOptions) {#constructor_1}

Initializes a new instance of the `PsdOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| options | PsdOptions | The options. |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getChannelBitsCount() {#getchannelbitscount}

Returns the bits count per color channel.

```java
public short getChannelBitsCount()
```

**Returns:** The bits count per color channel.

### getChannelsCount() {#getchannelscount}

Returns the color channels count.

```java
public short getChannelsCount()
```

**Returns:** The color channels count.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getColorMode() {#getcolormode}

Returns the psd color mode.

```java
public short getColorMode()
```

**Returns:** The color mode.

### getCompressionMethod() {#getcompressionmethod}

Returns the psd compression method.

```java
public short getCompressionMethod()
```

**Returns:** The compression method.

### getTargetFormat() {#gettargetformat}

```java
public FileFormat getTargetFormat()
```

**Returns:** [FileFormat](../../../com.aspose.cad/fileformat/)

### getVersion() {#getversion}

Returns the psd file version.

```java
public int getVersion()
```

**Returns:** The psd file version.

### getXmpData() {#getxmpdata}

Get or set XMP data container.

```java
public XmpPacketWrapper getXmpData()
```

**Returns:** get or set XMP data container.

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

### setChannelBitsCount(short) {#setchannelbitscount}

Sets the bits count per color channel.

```java
public void setChannelBitsCount(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The bits count per color channel. |

### setChannelsCount(short) {#setchannelscount}

Sets the color channels count.

```java
public void setChannelsCount(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The color channels count. |

### setColorMode(short) {#setcolormode}

Sets the psd color mode.

```java
public void setColorMode(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The color mode. |

### setCompressionMethod(short) {#setcompressionmethod}

Sets the psd compression method.

```java
public void setCompressionMethod(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | The compression method. |

### setVersion(int) {#setversion}

Sets the psd file version.

```java
public void setVersion(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The psd file version. |

### setXmpData(XmpPacketWrapper) {#setxmpdata}

Get or set XMP data container

```java
public void setXmpData(XmpPacketWrapper value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | XmpPacketWrapper | The value to set. |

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

