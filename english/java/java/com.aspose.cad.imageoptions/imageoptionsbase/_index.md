---
title: "ImageOptionsBase Class"
linktitle: "ImageOptionsBase"
articleTitle: "ImageOptionsBase"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.ImageOptionsBase class. The image base options."
type: docs
weight: 270
url: "/java/com.aspose.cad.imageoptions/imageoptionsbase/"
keywords: "ImageOptionsBase, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ImageOptionsBase class

The image base options.

```java
public abstract class ImageOptionsBase
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getInterruptionToken](#getinterruptiontoken)() | Token that can be used to interrupt export operation |
| [getLayers](#getlayers)() | Returns a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [getOutputMode](#getoutputmode)() | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [getPalette](#getpalette)() | Returns the color palette. |
| [getPc3File](#getpc3file)() | Returns the PC3 file full name. |
| [getRenderToGraphicsBound](#getrendertographicsbound)() | Returns a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [getResolutionSettings](#getresolutionsettings)() | Returns the resolution settings. |
| [getRotation](#getrotation)() | Returns the parameter for rotate, flip, or rotate and flip the image.. |
| [getSource](#getsource)() | Returns the source to create image in. |
| abstract [getTargetFormat](#gettargetformat)() |  |
| [getTimeout](#gettimeout)() | Timeout value for export operation (in milliseconds). |
| [getUserWatermarkColor](#getuserwatermarkcolor)() | Color for user-generated watermark. |
| [getUserWatermarkText](#getuserwatermarktext)() | Text for user-generated watermark. |
| [getVectorRasterizationOptions](#getvectorrasterizationoptions)() | Returns the vector rasterization options. |
| [getXmpData](#getxmpdata)() | Returns the XMP metadata container. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setInterruptionToken](#setinterruptiontoken)(InterruptionToken) | Token that can be used to interrupt export operation |
| [setLayers](#setlayers)(String[]) | Sets a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [setOutputMode](#setoutputmode)(CadOutputMode) | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [setPalette](#setpalette)(IColorPalette) | Sets the color palette. |
| [setPc3File](#setpc3file)(String) | Sets the PC3 file full name. |
| [setRenderToGraphicsBound](#setrendertographicsbound)(boolean) | Sets a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |
| [setResolutionSettings](#setresolutionsettings)(ResolutionSetting) | Sets the resolution settings. |
| [setRotation](#setrotation)(int) | Sets the parameter for rotate, flip, or rotate and flip the image.. |
| [setSource](#setsource)(Source) | Sets the source to create image in. |
| [setTimeout](#settimeout)(int) | Timeout value for export operation (in milliseconds) |
| [setUserWatermarkColor](#setuserwatermarkcolor)(Color) | Color for user-generated watermark. |
| [setUserWatermarkText](#setuserwatermarktext)(String) | Text for user-generated watermark. |
| [setVectorRasterizationOptions](#setvectorrasterizationoptions)(VectorRasterizationOptions) | Sets the vector rasterization options. |
| [setXmpData](#setxmpdata)(XmpPacketWrapper) | Sets the XMP metadata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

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

### getInterruptionToken() {#getinterruptiontoken}

Token that can be used to interrupt export operation

```java
public final InterruptionToken getInterruptionToken()
```

**Returns:** token that can be used to interrupt export operation.

### getLayers() {#getlayers}

Returns a of layer names must be exported. All data will be exported without layers if names is not sets.

```java
public final String[] getLayers()
```

**Returns:** a of layer names must be exported. All data will be exported without layers if names is not sets.

### getOutputMode() {#getoutputmode}

Whether to convert contents to target format as is, or render to lines and then save.
Convert mode is availible for DWG\DXF, DWF source formats.

```java
public final CadOutputMode getOutputMode()
```

**Returns:** whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats.

### getPalette() {#getpalette}

Returns the color palette.

```java
public IColorPalette getPalette()
```

**Returns:** The color palette.

### getPc3File() {#getpc3file}

Returns the PC3 file full name.

```java
public final String getPc3File()
```

**Returns:** the PC3 file full name.

### getRenderToGraphicsBound() {#getrendertographicsbound}

Returns a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false).

```java
public final boolean getRenderToGraphicsBound()
```

**Returns:** a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false).

### getResolutionSettings() {#getresolutionsettings}

Returns the resolution settings.

```java
public ResolutionSetting getResolutionSettings()
```

**Returns:** the resolution settings.

### getRotation() {#getrotation}

Returns the parameter for rotate, flip, or rotate and flip the image..

```java
public int getRotation()
```

**Returns:** the parameter for rotate, flip, or rotate and flip the image..

### getSource() {#getsource}

Returns the source to create image in.

```java
public Source getSource()
```

**Returns:** The source to create image in.

### getTargetFormat() {#gettargetformat}

```java
public abstract FileFormat getTargetFormat()
```

**Returns:** [FileFormat](../../../com.aspose.cad/fileformat/)

### getTimeout() {#gettimeout}

Timeout value for export operation (in milliseconds).

```java
public final int getTimeout()
```

**Returns:** timeout value for export operation (in milliseconds).

### getUserWatermarkColor() {#getuserwatermarkcolor}

Color for user-generated watermark.

```java
public final Color getUserWatermarkColor()
```

**Returns:** color for user-generated watermark.

### getUserWatermarkText() {#getuserwatermarktext}

Text for user-generated watermark.

```java
public final String getUserWatermarkText()
```

**Returns:** text for user-generated watermark.

### getVectorRasterizationOptions() {#getvectorrasterizationoptions}

Returns the vector rasterization options.

```java
public VectorRasterizationOptions getVectorRasterizationOptions()
```

**Returns:** The vector rasterization options.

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

### setInterruptionToken(InterruptionToken) {#setinterruptiontoken}

Token that can be used to interrupt export operation

```java
public final void setInterruptionToken(InterruptionToken value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InterruptionToken | token that can be used to interrupt export operation. |

### setLayers(String[]) {#setlayers}

Sets a of layer names must be exported. All data will be exported without layers if names is not sets.

```java
public final void setLayers(String[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String[] | The value to set. |

### setOutputMode(CadOutputMode) {#setoutputmode}

Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats.

```java
public final void setOutputMode(CadOutputMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadOutputMode | The value to set. |

### setPalette(IColorPalette) {#setpalette}

Sets the color palette.

```java
public void setPalette(IColorPalette value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IColorPalette | The color palette. |

### setPc3File(String) {#setpc3file}

Sets the PC3 file full name.

```java
public final void setPc3File(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setRenderToGraphicsBound(boolean) {#setrendertographicsbound}

Sets a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false).

```java
public final void setRenderToGraphicsBound(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating which image sizes to use when rendering: graphic sizes (true, default) or set in metadata (false). |

### setResolutionSettings(ResolutionSetting) {#setresolutionsettings}

Sets the resolution settings.

```java
public void setResolutionSettings(ResolutionSetting value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ResolutionSetting | The value to set. |

### setRotation(int) {#setrotation}

Sets the parameter for rotate, flip, or rotate and flip the image..

```java
public void setRotation(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setSource(Source) {#setsource}

Sets the source to create image in.

```java
public void setSource(Source value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Source | The source to create image in. |

### setTimeout(int) {#settimeout}

Timeout value for export operation (in milliseconds)

```java
public final void setTimeout(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setUserWatermarkColor(Color) {#setuserwatermarkcolor}

Color for user-generated watermark.

```java
public final void setUserWatermarkColor(Color value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color | color for user-generated watermark. |

### setUserWatermarkText(String) {#setuserwatermarktext}

Text for user-generated watermark.

```java
public final void setUserWatermarkText(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | text for user-generated watermark. |

### setVectorRasterizationOptions(VectorRasterizationOptions) {#setvectorrasterizationoptions}

Sets the vector rasterization options.

```java
public void setVectorRasterizationOptions(VectorRasterizationOptions value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | VectorRasterizationOptions | The vector rasterization options. |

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

* namespace [com.aspose.cad.imageoptions](../../com.aspose.cad.imageoptions/)
* assembly [Aspose.CAD](../../)

