---
title: "RasterCachedImage Class"
linktitle: "RasterCachedImage"
articleTitle: "RasterCachedImage"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.RasterCachedImage class. Represents a raster image supporting raster graphics operations. This image caches pixel data when required."
type: docs
weight: 760
url: "/java/com.aspose.cad/rastercachedimage/"
keywords: "RasterCachedImage, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## RasterCachedImage class

Represents a raster image supporting raster graphics operations. This image caches pixel data when required.

```java
public abstract class RasterCachedImage extends RasterImage
```

## Methods

| Name | Description |
| --- | --- |
| [adjustBrightness](#adjustbrightness)(int) | Adjust of a brightness for image. |
| [adjustContrast](#adjustcontrast)(float) | Image contrasting |
| [adjustGamma](#adjustgamma)(float, float, float) | Gamma-correction of an image. |
| [adjustGamma](#adjustgamma_1)(float) | Gamma-correction of an image. |
| [binarizeBradley](#binarizebradley)(double) | Binarization of an image using Bradley's adaptive thresholding algorithm using the integral image thresholding |
| [binarizeFixed](#binarizefixed)(byte) | Binarization of an image with predefined threshold |
| [binarizeOtsu](#binarizeotsu)() | Binarization of an image with Otsu thresholding |
| [cacheData](#cachedata)() | Caches the data and ensures no additional data loading will be performed from the underlying `DataStreamSupporter.DataStreamContainer`. |
| static [canLoad](../../com.aspose.cad/image/#canload)(String) | Determines whether image can be loaded from the specified file path. |
| static [canLoad](../../com.aspose.cad/image/#canload)(String, LoadOptions) | Determines whether an image can be loaded from the specified file path and optionally using the specified open options |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream) | Determines whether image can be loaded from the specified stream. |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream, LoadOptions) | Determines whether image can be loaded from the specified stream and optionally using the specified `loadOptions`. |
| [canSave](../../com.aspose.cad/image/#cansave)(ImageOptionsBase) | Determines whether this drawing can be exported with the supplied save options. |
| [close](../../com.aspose.cad/disposableobject/#close)() | Implements the Closable interface and can be used in the try-with-resources statement since JDK 1.7. This method simply call dispose method. |
| [crop](#crop)(Rectangle) | Cropping the image. |
| [crop](../../com.aspose.cad/rasterimage/#crop)(int, int, int, int) | Crop image with shifts. |
| [dispose](../../com.aspose.cad/disposableobject/#dispose)() | Disposes the current instance. |
| [dither](#dither)(DitheringMethod, int, IColorPalette) | Performs dithering on the current image. |
| [dither](../../com.aspose.cad/rasterimage/#dither)(DitheringMethod, int) | Performs dithering on the current image. |
| [equals](#equals)(Object) |  |
| [getAnnotationService](../../com.aspose.cad/image/#getannotationservice)() | Returns the annotation service. |
| [getArgb32Pixel](../../com.aspose.cad/rasterimage/#getargb32pixel)(int, int) | Returns an image 32-bit ARGB pixel. |
| abstract [getBitsPerPixel](../../com.aspose.cad/rasterimage/#getbitsperpixel)() | Returns the image bits per pixel count. |
| [getBounds](../../com.aspose.cad/image/#getbounds)() | Returns the bounds of this drawing. The returned rectangle starts at the origin and uses the current [`image size`](../image/#getsize); calling this method also verifies that the image has not been disposed. |
| [getClass](#getclass)() |  |
| [getContainer](../../com.aspose.cad/image/#getcontainer)() | Returns the parent image that contains this image. A `null` value identifies a top-level drawing. Follow the container chain when an operation must be applied to the owning drawing: |
| [getCustomProperties](../../com.aspose.cad/image/#getcustomproperties)() | Returns format-specific custom properties exposed by an overriding image implementation. The base class does not provide custom properties. |
| [getDataStreamContainer](../../com.aspose.cad/datastreamsupporter/#getdatastreamcontainer)() | Returns the object's data stream. |
| [getDefaultArgb32Pixels](../../com.aspose.cad/rasterimage/#getdefaultargb32pixels)(Rectangle) | Returns the default 32-bit ARGB pixels array. |
| [getDefaultPixels](../../com.aspose.cad/rasterimage/#getdefaultpixels)(Rectangle, IPartialArgb32PixelLoader) | Supplies default pixels to the partial pixel loader. |
| [getDefaultRawData](../../com.aspose.cad/rasterimage/#getdefaultrawdata)(Rectangle, IPartialRawDataLoader, RawDataSettings) | Supplies default raw data to the partial raw-data loader. |
| [getDefaultRawData](../../com.aspose.cad/rasterimage/#getdefaultrawdata)(Rectangle, RawDataSettings) | Returns the default raw data array. |
| [getDepth](../../com.aspose.cad/image/#getdepth)() | Returns the drawing depth reported by this image implementation. The base implementation returns `0`; format-specific subclasses may override it when depth is meaningful. |
| [getDisposed](../../com.aspose.cad/disposableobject/#getdisposed)() | Returns a value indicating whether this instance is disposed. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(String) | Returns the file format. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(InputStream) | Returns the file format. |
| [getFormatSpecificPalette](#getformatspecificpalette)() | Returns palette from format-specific places |
| abstract [getHeight](../../com.aspose.cad/image/#getheight)() | Returns the current drawing height. |
| [getHorizontalResolution](../../com.aspose.cad/rasterimage/#gethorizontalresolution)() | Returns the horizontal resolution, in pixels per inch, of this `RasterImage`. |
| [getPalette](../../com.aspose.cad/image/#getpalette)() | Returns the color palette associated with this image. |
| [getPixel](../../com.aspose.cad/rasterimage/#getpixel)(int, int) | Returns an image pixel. |
| [getRawCustomColorConverter](../../com.aspose.cad/rasterimage/#getrawcustomcolorconverter)() | Returns the custom color converter |
| [getRawDataFormat](../../com.aspose.cad/rasterimage/#getrawdataformat)() | Returns the raw data format. |
| [getRawDataSettings](../../com.aspose.cad/rasterimage/#getrawdatasettings)() | Returns the current raw data settings. Note when using these settings the data loads without conversion. |
| [getRawFallbackIndex](../../com.aspose.cad/rasterimage/#getrawfallbackindex)() | Returns the fallback index to use when palette index is out of bounds |
| [getRawIndexedColorConverter](../../com.aspose.cad/rasterimage/#getrawindexedcolorconverter)() | Returns the indexed color converter |
| [getRawLineSize](../../com.aspose.cad/rasterimage/#getrawlinesize)() | Returns the raw line size in bytes. |
| [getSize](../../com.aspose.cad/image/#getsize)() | Returns the current drawing dimensions as a new `Size` value. |
| [getStrings](../../com.aspose.cad/image/#getstrings)() | Returns all string values from image. |
| [getTransparentColor](../../com.aspose.cad/rasterimage/#gettransparentcolor)() | Returns the image transparent color. |
| [getUnitType](../../com.aspose.cad/image/#getunittype)() | Returns current unit type. |
| [getUnitlessDefaultUnitType](../../com.aspose.cad/image/#getunitlessdefaultunittype)() | Assumed unit type when UnitType is set to Unitless |
| [getVerticalResolution](../../com.aspose.cad/rasterimage/#getverticalresolution)() | Returns the vertical resolution, in pixels per inch, of this `RasterImage`. |
| [getWatermarkGuardService](../../com.aspose.cad/image/#getwatermarkguardservice)() | Returns the watermark service associated with this drawing. |
| abstract [getWidth](../../com.aspose.cad/image/#getwidth)() | Returns the current drawing width. |
| [grayscale](#grayscale)() | Transformation of an image to its grayscale representation |
| [hasAlpha](../../com.aspose.cad/rasterimage/#hasalpha)() | Gets a value indicating whether this instance has alpha. |
| [hasTransparentColor](../../com.aspose.cad/rasterimage/#hastransparentcolor)() | Gets a value indicating whether image has transparent color. |
| [hashCode](#hashcode)() |  |
| [isCached](#iscached)() | Returns a value indicating whether image data is cached currently. |
| [isRawDataAvailable](../../com.aspose.cad/rasterimage/#israwdataavailable)() | Returns a value indicating whether raw data loading is available. |
| static [load](../../com.aspose.cad/image/#load)(String, LoadOptions) | Loads a drawing from a file using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(String) | Loads a drawing from a file using default `LoadOptions`. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, LoadOptions) | Loads a drawing from an input stream using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, String, LoadOptions) | Loads a drawing from a stream and uses `fileName` as the format hint. This overload is useful when the stream itself has no file-system name. |
| static [load](../../com.aspose.cad/image/#load)(InputStream) | Loads a drawing from an input stream using default `LoadOptions`. |
| [loadArgb32Pixels](../../com.aspose.cad/rasterimage/#loadargb32pixels)(Rectangle) | Loads 32-bit ARGB pixels. |
| [loadCmykPixels](../../com.aspose.cad/rasterimage/#loadcmykpixels)(Rectangle) | Loads pixels in CMYK format. |
| [loadPartialArgb32Pixels](../../com.aspose.cad/rasterimage/#loadpartialargb32pixels)(Rectangle, IPartialArgb32PixelLoader) | Loads 32-bit ARGB pixels partially by packs. |
| [loadPartialPixels](../../com.aspose.cad/rasterimage/#loadpartialpixels)(Rectangle, IPartialPixelLoader) | Loads pixels partially by packs. |
| [loadPixels](../../com.aspose.cad/rasterimage/#loadpixels)(Rectangle) | Loads pixels. |
| [loadRawData](../../com.aspose.cad/rasterimage/#loadrawdata)(Rectangle, RawDataSettings, IPartialRawDataLoader) | Loads raw data. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readScanLine](../../com.aspose.cad/rasterimage/#readscanline)(int) | Reads the whole scan line by the specified scan line index. |
| [readScanLineArgb](../../com.aspose.cad/rasterimage/#readscanlineargb)(int) | Reads the whole scan line by the specified scan line index. |
| [resize](#resize)(int, int, ResizeType) | Resizes the image. |
| [resize](#resize_1)(int, int, ImageResizeSettings) | Resizes the image. |
| [rotate](#rotate)(float, boolean, Color) | Rotate image around the center. |
| [save](../../com.aspose.cad/image/#save)() | Saves the image data to the underlying stream. |
| [save](../../com.aspose.cad/image/#save)(String, ImageOptionsBase) | Exports this drawing to a file using the specified format options. The concrete [`ImageOptionsBase`](../../com.aspose.cad.imageoptions/imageoptionsbase/) implementation selects the target format. |
| [save](../../com.aspose.cad/image/#save)(OutputStream, ImageOptionsBase) | Exports this drawing to an output stream using the specified format options. The method writes synchronously and does not close the caller-owned stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(OutputStream) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(RandomAccessFile) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String) | Saves the object's data to the specified file location. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String, boolean) | Saves the object's data to the specified file location. |
| [saveArgb32Pixels](../../com.aspose.cad/rasterimage/#saveargb32pixels)(Rectangle, int[]) | Saves the 32-bit ARGB pixels. |
| [saveCmykPixels](../../com.aspose.cad/rasterimage/#savecmykpixels)(Rectangle, CmykColor[]) | Saves the pixels. |
| [savePixels](../../com.aspose.cad/rasterimage/#savepixels)(Rectangle, Color[]) | Saves the pixels. |
| [saveRawData](../../com.aspose.cad/rasterimage/#saverawdata)(byte[], int, Rectangle, RawDataSettings) | Saves the raw data. |
| [setArgb32Pixel](../../com.aspose.cad/rasterimage/#setargb32pixel)(int, int, int) | Sets an image 32-bit ARGB pixel for the specified position. |
| [setFormatSpecificPalette](#setformatspecificpalette)(IColorPalette) | Sets palette into format-specific places |
| [setHorizontalResolution](../../com.aspose.cad/rasterimage/#sethorizontalresolution)(double) | Sets the horizontal resolution, in pixels per inch, of this `RasterImage`. |
| [setPalette](../../com.aspose.cad/rasterimage/#setpalette)(IColorPalette, boolean) | Sets the image palette. |
| [setPalette](../../com.aspose.cad/image/#setpalette)(IColorPalette) | Replaces the color palette associated with this image. Palette change notifications are raised before and after the value is replaced; assigning the current instance has no effect. |
| [setPixel](../../com.aspose.cad/rasterimage/#setpixel)(int, int, Color) | Sets an image pixel for the specified position. |
| [setRawCustomColorConverter](../../com.aspose.cad/rasterimage/#setrawcustomcolorconverter)(IColorConverter) | Sets the custom color converter |
| [setRawFallbackIndex](../../com.aspose.cad/rasterimage/#setrawfallbackindex)(int) | Sets the fallback index to use when palette index is out of bounds |
| [setRawIndexedColorConverter](../../com.aspose.cad/rasterimage/#setrawindexedcolorconverter)(IIndexedColorConverter) | Sets the indexed color converter |
| [setResolution](../../com.aspose.cad/rasterimage/#setresolution)(double, double) | Sets the resolution for this `RasterImage`. |
| [setTransparentColor](../../com.aspose.cad/rasterimage/#settransparentcolor)(boolean) | Sets the image transparent color. |
| [setTransparentColor](../../com.aspose.cad/rasterimage/#settransparentcolor)(Color) | Sets the image transparent color. |
| [setVerticalResolution](../../com.aspose.cad/rasterimage/#setverticalresolution)(double) | Sets the vertical resolution, in pixels per inch, of this `RasterImage`. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeScanLine](../../com.aspose.cad/rasterimage/#writescanline)(int, int[]) | Writes the whole scan line to the specified scan line index. |
| [writeScanLine](../../com.aspose.cad/rasterimage/#writescanline)(int, Color[]) | Writes the whole scan line to the specified scan line index. |

### adjustBrightness(int) {#adjustbrightness}

Adjust of a brightness for image.

```java
public void adjustBrightness(int brightness)
```

| Parameter | Type | Description |
| --- | --- | --- |
| brightness | int | Brightness value. |

### adjustContrast(float) {#adjustcontrast}

Image contrasting

```java
public void adjustContrast(float contrast)
```

| Parameter | Type | Description |
| --- | --- | --- |
| contrast | float | Contrast value (in range [-100; 100]) |

### adjustGamma(float, float, float) {#adjustgamma}

Gamma-correction of an image.

```java
public void adjustGamma(float gammaRed, float gammaGreen, float gammaBlue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| gammaRed | float | Gamma for red channel coefficient. |
| gammaGreen | float | Gamma for green channel coefficient. |
| gammaBlue | float | Gamma for blue channel coefficient. |

### adjustGamma(float) {#adjustgamma_1}

Gamma-correction of an image.

```java
public void adjustGamma(float gamma)
```

| Parameter | Type | Description |
| --- | --- | --- |
| gamma | float | Gamma for red, green and blue channels coefficient |

### binarizeBradley(double) {#binarizebradley}

Binarization of an image using Bradley's adaptive thresholding algorithm using the integral image thresholding

```java
public void binarizeBradley(double brightnessDifference)
```

| Parameter | Type | Description |
| --- | --- | --- |
| brightnessDifference | double | The brightness difference between pixel and the average of an s x s window of pixels centered around this pixel. |

### binarizeFixed(byte) {#binarizefixed}

Binarization of an image with predefined threshold

```java
public void binarizeFixed(byte threshold)
```

| Parameter | Type | Description |
| --- | --- | --- |
| threshold | byte | Threshold value. If corresponding gray value of a pixel is greater than threshold, a value of 255 will be assigned to it, 0 otherwise. |

### binarizeOtsu() {#binarizeotsu}

Binarization of an image with Otsu thresholding

```java
public void binarizeOtsu()
```

### cacheData() {#cachedata}

Caches the data and ensures no additional data loading will be performed from the underlying `DataStreamSupporter.DataStreamContainer`.

```java
public final void cacheData()
```

### crop(Rectangle) {#crop}

Cropping the image.

```java
public void crop(Rectangle rectangle)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rectangle | Rectangle | The rectangle. |

### dither(DitheringMethod, int, IColorPalette) {#dither}

Performs dithering on the current image.

```java
public void dither(DitheringMethod ditheringMethod, int bitsCount, IColorPalette customPalette)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ditheringMethod | DitheringMethod | The dithering method. |
| bitsCount | int | The final bits count for dithering. |
| customPalette | IColorPalette | The custom palette for dithering. |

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

### getFormatSpecificPalette() {#getformatspecificpalette}

Returns palette from format-specific places

```java
public IColorPalette getFormatSpecificPalette()
```

**Returns:** Format-specific `IColorPalette`.

### grayscale() {#grayscale}

Transformation of an image to its grayscale representation

```java
public void grayscale()
```

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isCached() {#iscached}

Returns a value indicating whether image data is cached currently.

```java
public final boolean isCached()
```

**Returns:** `true` if image data is cached; otherwise, `false`.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### resize(int, int, ResizeType) {#resize}

Resizes the image.

```java
public final void resize(int newWidth, int newHeight, ResizeType resizeType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| newWidth | int | The new width. |
| newHeight | int | The new height. |
| resizeType | ResizeType | The resize type. |

### resize(int, int, ImageResizeSettings) {#resize_1}

Resizes the image.

```java
public final void resize(int newWidth, int newHeight, ImageResizeSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| newWidth | int | The new width. |
| newHeight | int | The new height. |
| settings | ImageResizeSettings | The resize settings. |

### rotate(float, boolean, Color) {#rotate}

Rotate image around the center.

```java
public void rotate(float angle, boolean resizeProportionally, Color backgroundColor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| angle | float | The rotate angle in degrees. Positive values will rotate clockwise. |
| resizeProportionally | boolean | if set to `true` you will have your image size changed according to rotated rectangle (corner points) projections in other case that leaves dimensions untouched and only internal image contents are rotated. |
| backgroundColor | Color | Color of the background. |

### setFormatSpecificPalette(IColorPalette) {#setformatspecificpalette}

Sets palette into format-specific places

```java
public void setFormatSpecificPalette(IColorPalette newPalette)
```

| Parameter | Type | Description |
| --- | --- | --- |
| newPalette | IColorPalette | New 32-bit ARGB palette. |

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

* class [RasterImage](../rasterimage/)
* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

