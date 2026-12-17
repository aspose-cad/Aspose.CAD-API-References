---
title: "PdfOptions Class"
linktitle: "PdfOptions"
articleTitle: "PdfOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.PdfOptions class. Configures PDF export. For ordinary CAD drawings, combine these options with CadRasterizationOptions. U3D input..."
type: docs
weight: 390
url: "/java/com.aspose.cad.imageoptions/pdfoptions/"
keywords: "PdfOptions, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## PdfOptions class

Configures PDF export.

For ordinary CAD drawings, combine these options with
[`CadRasterizationOptions`](../cadrasterizationoptions/). U3D input can instead be embedded as a single interactive
3D annotation by enabling [`PdfOptions.setIs3DContent(boolean)`](./setis3dcontent/).

```java
public class PdfOptions extends ImageOptionsBase
```

## Examples

```java
CadRasterizationOptions rasterization = new CadRasterizationOptions();
rasterization.setPageWidth(1600);
rasterization.setPageHeight(1600);

PdfOptions pdf = new PdfOptions();
pdf.setIs3DContent(true);
pdf.setVectorRasterizationOptions(rasterization);

try (Image model = Image.load("model.u3d")) {
    model.save("model.pdf", pdf);
}
```

## Constructors

| Name | Description |
| --- | --- |
| [PdfOptions](#constructor)() | Initializes a new instance of the PdfOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getCorePdfOptions](#getcorepdfoptions)() | Returns the core PDF options. |
| [getInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#getinterruptiontoken)() | Token that can be used to interrupt export operation |
| [getIs3DContent](#getis3dcontent)() | Returns whether U3D content is embedded in the PDF as an interactive 3D annotation. When enabled, one 3D model occupies the page inside the configured margins. |
| [getLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#getlayers)() | Returns a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [getOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#getoutputmode)() | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [getPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpalette)() | Returns the color palette. |
| [getPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#getpc3file)() | Returns the PC3 file full name. |
| [getPdfDocumentInfo](#getpdfdocumentinfo)() | Returns metadata for document. |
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
| [setCorePdfOptions](#setcorepdfoptions)(PdfDocumentOptions) | Sets the core PDF options. |
| [setInterruptionToken](../../com.aspose.cad.imageoptions/imageoptionsbase/#setinterruptiontoken)(InterruptionToken) | Token that can be used to interrupt export operation |
| [setIs3DContent](#setis3dcontent)(boolean) | Selects whether U3D content is embedded in the PDF as an interactive 3D annotation. |
| [setLayers](../../com.aspose.cad.imageoptions/imageoptionsbase/#setlayers)(String[]) | Sets a of layer names must be exported. All data will be exported without layers if names is not sets. |
| [setOutputMode](../../com.aspose.cad.imageoptions/imageoptionsbase/#setoutputmode)(CadOutputMode) | Whether to convert contents to target format as is, or render to lines and then save. Convert mode is availible for DWG\DXF, DWF source formats. |
| [setPalette](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpalette)(IColorPalette) | Sets the color palette. |
| [setPc3File](../../com.aspose.cad.imageoptions/imageoptionsbase/#setpc3file)(String) | Sets the PC3 file full name. |
| [setPdfDocumentInfo](#setpdfdocumentinfo)(PdfDocumentInfo) | Sets metadata for document. |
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

### PdfOptions() {#constructor}

Initializes a new instance of the PdfOptions class.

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

### getCorePdfOptions() {#getcorepdfoptions}

Returns the core PDF options.

```java
public PdfDocumentOptions getCorePdfOptions()
```

**Returns:** The core PDF options.

### getIs3DContent() {#getis3dcontent}

Returns whether U3D content is embedded in the PDF as an interactive 3D annotation.
When enabled, one 3D model occupies the page inside the configured margins.

```java
public final boolean getIs3DContent()
```

**Returns:** `true` for interactive 3D PDF export; otherwise `false`

### getPdfDocumentInfo() {#getpdfdocumentinfo}

Returns metadata for document.

```java
public PdfDocumentInfo getPdfDocumentInfo()
```

**Returns:** metadata for document.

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

### setCorePdfOptions(PdfDocumentOptions) {#setcorepdfoptions}

Sets the core PDF options.

```java
public void setCorePdfOptions(PdfDocumentOptions value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | PdfDocumentOptions | The core PDF options. |

### setIs3DContent(boolean) {#setis3dcontent}

Selects whether U3D content is embedded in the PDF as an interactive 3D annotation.

```java
public final void setIs3DContent(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | `true` for interactive 3D PDF export; `false` for regular export |

### setPdfDocumentInfo(PdfDocumentInfo) {#setpdfdocumentinfo}

Sets metadata for document.

```java
public void setPdfDocumentInfo(PdfDocumentInfo value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | PdfDocumentInfo | The value to set. |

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

