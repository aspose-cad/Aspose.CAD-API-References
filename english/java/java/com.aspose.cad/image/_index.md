---
title: "Image Class"
linktitle: "Image"
articleTitle: "Image"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.Image class. Base class for drawings loaded by Aspose.CAD. Use one of the `load` factory methods to open a drawing and DisposableObject.close(..."
type: docs
weight: 520
url: "/java/com.aspose.cad/image/"
keywords: "Image, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Image class

Base class for drawings loaded by Aspose.CAD.

Use one of the `load` factory methods to open a drawing and [`DisposableObject.close()`](../disposableobject/close/)
(or try-with-resources) to release its streams and other native resources. Export settings
are supplied through an [`ImageOptionsBase`](../../com.aspose.cad.imageoptions/imageoptionsbase/) implementation.

The following example renders a drawing to PNG at a fixed page size:

```java
public abstract class Image extends DataStreamSupporter implements IObjectWithBounds
```

## Examples

```java
CadRasterizationOptions rasterization = new CadRasterizationOptions();
rasterization.setPageWidth(1200);
rasterization.setPageHeight(800);

PngOptions png = new PngOptions();
png.setVectorRasterizationOptions(rasterization);

try (Image drawing = Image.load("drawing.dwg")) {
    drawing.save("drawing.png", png);
}
```

## Methods

| Name | Description |
| --- | --- |
| abstract [cacheData](../../com.aspose.cad/datastreamsupporter/#cachedata)() | Caches the data and ensures no additional data loading will be performed from the underlying `DataStreamSupporter.DataStreamContainer`. |
| static [canLoad](#canload)(String) | Determines whether image can be loaded from the specified file path. |
| static [canLoad](#canload_1)(String, LoadOptions) | Determines whether an image can be loaded from the specified file path and optionally using the specified open options |
| static [canLoad](#canload_2)(InputStream) | Determines whether image can be loaded from the specified stream. |
| static [canLoad](#canload_3)(InputStream, LoadOptions) | Determines whether image can be loaded from the specified stream and optionally using the specified `loadOptions`. |
| [canSave](#cansave)(ImageOptionsBase) | Determines whether this drawing can be exported with the supplied save options. |
| [close](../../com.aspose.cad/disposableobject/#close)() | Implements the Closable interface and can be used in the try-with-resources statement since JDK 1.7. This method simply call dispose method. |
| [dispose](../../com.aspose.cad/disposableobject/#dispose)() | Disposes the current instance. |
| [equals](#equals)(Object) |  |
| [getAnnotationService](#getannotationservice)() | Returns the annotation service. |
| [getBounds](#getbounds)() | Returns the bounds of this drawing. The returned rectangle starts at the origin and uses the current [`image size`](./getsize/); calling this method also verifies that the image has not been disposed. |
| [getClass](#getclass)() |  |
| [getContainer](#getcontainer)() | Returns the parent image that contains this image. A `null` value identifies a top-level drawing. Follow the container chain when an operation must be applied to the owning drawing: |
| [getCustomProperties](#getcustomproperties)() | Returns format-specific custom properties exposed by an overriding image implementation. The base class does not provide custom properties. |
| [getDataStreamContainer](../../com.aspose.cad/datastreamsupporter/#getdatastreamcontainer)() | Returns the object's data stream. |
| [getDepth](#getdepth)() | Returns the drawing depth reported by this image implementation. The base implementation returns `0`; format-specific subclasses may override it when depth is meaningful. |
| [getDisposed](../../com.aspose.cad/disposableobject/#getdisposed)() | Returns a value indicating whether this instance is disposed. |
| static [getFileFormat](#getfileformat)(String) | Returns the file format. |
| static [getFileFormat](#getfileformat_1)(InputStream) | Returns the file format. |
| abstract [getHeight](#getheight)() | Returns the current drawing height. |
| [getPalette](#getpalette)() | Returns the color palette associated with this image. |
| [getSize](#getsize)() | Returns the current drawing dimensions as a new `Size` value. |
| [getStrings](#getstrings)() | Returns all string values from image. |
| [getUnitType](#getunittype)() | Returns current unit type. |
| [getUnitlessDefaultUnitType](#getunitlessdefaultunittype)() | Assumed unit type when UnitType is set to Unitless |
| [getWatermarkGuardService](#getwatermarkguardservice)() | Returns the watermark service associated with this drawing. |
| abstract [getWidth](#getwidth)() | Returns the current drawing width. |
| [hashCode](#hashcode)() |  |
| abstract [isCached](../../com.aspose.cad/datastreamsupporter/#iscached)() | Returns a value indicating whether object's data is cached currently and no data reading is required. |
| static [load](#load)(String, LoadOptions) | Loads a drawing from a file using the specified options. |
| static [load](#load_1)(String) | Loads a drawing from a file using default `LoadOptions`. |
| static [load](#load_2)(InputStream, LoadOptions) | Loads a drawing from an input stream using the specified options. |
| static [load](#load_3)(InputStream, String, LoadOptions) | Loads a drawing from a stream and uses `fileName` as the format hint. This overload is useful when the stream itself has no file-system name. |
| static [load](#load_4)(InputStream) | Loads a drawing from an input stream using default `LoadOptions`. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [save](#save)() | Saves the image data to the underlying stream. |
| [save](#save_1)(String, ImageOptionsBase) | Exports this drawing to a file using the specified format options. The concrete [`ImageOptionsBase`](../../com.aspose.cad.imageoptions/imageoptionsbase/) implementation selects the target format. |
| [save](#save_2)(OutputStream, ImageOptionsBase) | Exports this drawing to an output stream using the specified format options. The method writes synchronously and does not close the caller-owned stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(OutputStream) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(RandomAccessFile) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String) | Saves the object's data to the specified file location. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String, boolean) | Saves the object's data to the specified file location. |
| [setPalette](#setpalette)(IColorPalette) | Replaces the color palette associated with this image. Palette change notifications are raised before and after the value is replaced; assigning the current instance has no effect. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### canLoad(String) {#canload}

Determines whether image can be loaded from the specified file path.

```java
public static boolean canLoad(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The file path. |

**Returns:** `true` if image can be loaded from the specified file; otherwise, `false`.

### canLoad(String, LoadOptions) {#canload_1}

Determines whether an image can be loaded from the specified file path and optionally using the specified open options

```java
public static boolean canLoad(String filePath, LoadOptions loadOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The file path. |
| loadOptions | LoadOptions | The load options. |

**Returns:** `true` if an image can be loaded from the specified file; otherwise, `false`.

### canLoad(InputStream) {#canload_2}

Determines whether image can be loaded from the specified stream.

```java
public static boolean canLoad(InputStream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | The stream to load from. |

**Returns:** `true` if image can be loaded from the specified stream; otherwise, `false`.

### canLoad(InputStream, LoadOptions) {#canload_3}

Determines whether image can be loaded from the specified stream and optionally using the specified `loadOptions`.

```java
public static boolean canLoad(InputStream stream, LoadOptions loadOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | The stream to load from. |
| loadOptions | LoadOptions | The load options. |

**Returns:** `true` if image can be loaded from the specified stream; otherwise, `false`.

### canSave(ImageOptionsBase) {#cansave}

Determines whether this drawing can be exported with the supplied save options.

```java
public final boolean canSave(ImageOptionsBase options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| options | ImageOptionsBase | save options that identify the target format |

**Returns:** `true` when the target format is supported for this drawing

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAnnotationService() {#getannotationservice}

Returns the annotation service.

The annotation service.

```java
public IAnnotationService getAnnotationService()
```

**Returns:** the annotation service.

### getBounds() {#getbounds}

Returns the bounds of this drawing.
The returned rectangle starts at the origin and uses the current
[`image size`](./getsize/); calling this method also verifies
that the image has not been disposed.

```java
public final Rectangle getBounds()
```

**Returns:** a new rectangle describing the drawing bounds

| Exception | Condition |
| --- | --- |
| ObjectDisposedException | if this image has already been disposed |

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getContainer() {#getcontainer}

Returns the parent image that contains this image.
A `null` value identifies a top-level drawing. Follow the container
chain when an operation must be applied to the owning drawing:

```java
public final Image getContainer()
```

**Returns:** the parent image, or `null` for a top-level drawing

### getCustomProperties() {#getcustomproperties}

Returns format-specific custom properties exposed by an overriding image
implementation. The base class does not provide custom properties.

```java
public Map<String,String> getCustomProperties()
```

**Returns:** the custom property map in an overriding implementation

| Exception | Condition |
| --- | --- |
| NotImplementedException | always in the base implementation |

### getDepth() {#getdepth}

Returns the drawing depth reported by this image implementation.
The base implementation returns `0`; format-specific subclasses
may override it when depth is meaningful.

```java
public int getDepth()
```

**Returns:** the drawing depth, or `0` when it is not defined

### getFileFormat(String) {#getfileformat}

Returns the file format.

```java
public static FileFormat getFileFormat(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | The file path. |

**Returns:** The determined file format.

### getFileFormat(InputStream) {#getfileformat_1}

Returns the file format.

```java
public static FileFormat getFileFormat(InputStream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | The stream. |

**Returns:** The determined file format.

### getHeight() {#getheight}

Returns the current drawing height.

```java
public abstract int getHeight()
```

**Returns:** the drawing height

### getPalette() {#getpalette}

Returns the color palette associated with this image.

```java
public final IColorPalette getPalette()
```

**Returns:** the current palette, which may be `null`

### getSize() {#getsize}

Returns the current drawing dimensions as a new `Size` value.

```java
public final Size getSize()
```

**Returns:** a size composed from [`Image.getWidth()`](./getwidth/) and [`Image.getHeight()`](./getheight/)

| Exception | Condition |
| --- | --- |
| ObjectDisposedException | if this image has already been disposed |

### getStrings() {#getstrings}

Returns all string values from image.

```java
public String[] getStrings()
```

**Returns:** The array with string values.

### getUnitType() {#getunittype}

Returns current unit type.

```java
public UnitType getUnitType()
```

**Returns:** current unit type.

### getUnitlessDefaultUnitType() {#getunitlessdefaultunittype}

Assumed unit type when UnitType is set to Unitless

```java
public UnitType getUnitlessDefaultUnitType()
```

**Returns:** assumed unit type when UnitType is set to Unitless.

### getWatermarkGuardService() {#getwatermarkguardservice}

Returns the watermark service associated with this drawing.

The service is created lazily and reused for the lifetime of this drawing. The
returned implementation also implements [`IWatermarkGuardService`](../../com.aspose.cad.watermarkguard/iwatermarkguardservice/); cast it to
that public interface to configure text or image watermark operations.

```java
public com.aspose.cad_internal.watermarkguard.IWatermarkGuardInternal getWatermarkGuardService()
```

**Returns:** the drawing's watermark service implementation

### getWidth() {#getwidth}

Returns the current drawing width.

```java
public abstract int getWidth()
```

**Returns:** the drawing width

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### load(String, LoadOptions) {#load}

Loads a drawing from a file using the specified options.

The returned image owns resources associated with the drawing and should be closed:

```java
public static Image load(String filePath, LoadOptions loadOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | path of the drawing to load |
| loadOptions | LoadOptions | loading options; must not be `null` |

**Returns:** the loaded drawing

### load(String) {#load_1}

Loads a drawing from a file using default `LoadOptions`.

```java
public static Image load(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | path of the drawing to load |

**Returns:** the loaded drawing

### load(InputStream, LoadOptions) {#load_2}

Loads a drawing from an input stream using the specified options.

```java
public static Image load(InputStream stream, LoadOptions loadOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | stream containing the drawing data |
| loadOptions | LoadOptions | loading options; must not be `null` |

**Returns:** the loaded drawing

### load(InputStream, String, LoadOptions) {#load_3}

Loads a drawing from a stream and uses `fileName` as the format hint.
This overload is useful when the stream itself has no file-system name.

```java
public static Image load(InputStream stream, String fileName, LoadOptions loadOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | stream containing the drawing data |
| fileName | String | file name, including its extension, used as a format hint |
| loadOptions | LoadOptions | loading options, or `null` to use defaults |

**Returns:** the loaded drawing

### load(InputStream) {#load_4}

Loads a drawing from an input stream using default `LoadOptions`.

```java
public static Image load(InputStream stream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream | stream containing the drawing data |

**Returns:** the loaded drawing

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### save() {#save}

Saves the image data to the underlying stream.

```java
public final void save()
```

### save(String, ImageOptionsBase) {#save_1}

Exports this drawing to a file using the specified format options.
The concrete [`ImageOptionsBase`](../../com.aspose.cad.imageoptions/imageoptionsbase/) implementation selects the target format.

```java
public void save(String filePath, ImageOptionsBase options)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | destination file path |
| options | ImageOptionsBase | options for the target format; must not be `null` |

| Exception | Condition |
| --- | --- |
| ArgumentNullException | if `options` is `null` |
| [ImageSaveException](../../../com.aspose.cad.cadexceptions/imagesaveexception/) | if the drawing cannot be exported |

### save(OutputStream, ImageOptionsBase) {#save_2}

Exports this drawing to an output stream using the specified format options.
The method writes synchronously and does not close the caller-owned stream.

```java
public void save(OutputStream stream, ImageOptionsBase optionsBase)
```

| Parameter | Type | Description |
| --- | --- | --- |
| stream | OutputStream | destination stream; it remains open after this method returns |
| optionsBase | ImageOptionsBase | options for the target format; must not be `null` |

| Exception | Condition |
| --- | --- |
| ArgumentNullException | if `optionsBase` is `null` |
| ArgumentException | if the requested target format is not supported |
| [ImageSaveException](../../../com.aspose.cad.cadexceptions/imagesaveexception/) | if the drawing cannot be exported |

### setPalette(IColorPalette) {#setpalette}

Replaces the color palette associated with this image.
Palette change notifications are raised before and after the value is
replaced; assigning the current instance has no effect.

```java
public final void setPalette(IColorPalette value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IColorPalette | the new palette, or `null` to remove the palette |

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

* class [DataStreamSupporter](../datastreamsupporter/)
* interface [IObjectWithBounds](../iobjectwithbounds/)
* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

