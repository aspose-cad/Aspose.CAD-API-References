---
title: "ObjOptions Class"
linktitle: "ObjOptions"
articleTitle: "ObjOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.ObjOptions class. The OBJ options."
type: docs
weight: 330
url: "/java/com.aspose.cad.imageoptions/objoptions/"
keywords: "ObjOptions, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ObjOptions class

The OBJ options.

```java
public class ObjOptions extends ImageOptionsBase
```

## Constructors

| Name | Description |
| --- | --- |
| [ObjOptions](#constructor)() | Initializes a new instance of the ObjOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#getinterruptiontoken)() | Token that can be used to interrupt export operation |
| [getLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#getlayers)() | Returns a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [getMtlFileName](#getmtlfilename)() | Returns the MTL file name to be written inside a file. |
| [getMtlFileStream](#getmtlfilestream)() | Returns the MTL stream to output mtl file to. |
| [getOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#getoutputmode)() | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [getPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpalette)() | Returns the color palette. |
| [getPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpc3file)() | Returns the PC3 file full name. |
| [getPrecision](#getprecision)() | Returns the precision during faces formation. Lower value means more faces and details. Bigger value could lead to missing small parts of the drawing, e.g., small text. |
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
| [setInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#setinterruptiontoken)(InterruptionToken) | Token that can be used to interrupt export operation |
| [setLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#setlayers)(String[]) | Sets a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [setMtlFileName](#setmtlfilename)(String) | Sets the MTL file name to be written inside a file. |
| [setMtlFileStream](#setmtlfilestream)(InputStream) | Sets the MTL stream to output mtl file to. |
| [setOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#setoutputmode)(CadOutputMode) | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [setPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpalette)(IColorPalette) | Sets the color palette. |
| [setPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpc3file)(String) | Sets the PC3 file full name. |
| [setPrecision](#setprecision)(double) | Sets the precision during faces formation. Lower value means more faces and details. Bigger value could lead to missing small parts of the drawing, e.g., small text. |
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

### ObjOptions() {#constructor}

Initializes a new instance of the ObjOptions class.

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

### getMtlFileName() {#getmtlfilename}

Returns the MTL file name to be written inside a file.

```java
public final String getMtlFileName()
```

**Returns:** the MTL file name to be written inside a file.

### getMtlFileStream() {#getmtlfilestream}

Returns the MTL stream to output mtl file to.

```java
public final InputStream getMtlFileStream()
```

**Returns:** the MTL stream to output mtl file to.

### getPrecision() {#getprecision}

Returns the precision during faces formation.
Lower value means more faces and details. Bigger value could lead to missing small parts of the drawing, e.g., small text.

```java
public final double getPrecision()
```

**Returns:** the precision during faces formation. Lower value means more faces and details. Bigger value could lead to missing small parts of the drawing, e.g., small text.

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

### setMtlFileName(String) {#setmtlfilename}

Sets the MTL file name to be written inside a file.

```java
public final void setMtlFileName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the MTL file name to be written inside a file. |

### setMtlFileStream(InputStream) {#setmtlfilestream}

Sets the MTL stream to output mtl file to.

```java
public final void setMtlFileStream(InputStream value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InputStream | the MTL stream to output mtl file to. |

### setPrecision(double) {#setprecision}

Sets the precision during faces formation.
Lower value means more faces and details. Bigger value could lead to missing small parts of the drawing, e.g., small text.

```java
public final void setPrecision(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the precision during faces formation. Lower value means more faces and details. Bigger value could lead to missing small parts of the drawing, e.g., small text. |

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

