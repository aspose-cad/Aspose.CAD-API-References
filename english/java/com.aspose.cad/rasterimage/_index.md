---
title: "RasterImage Class"
linktitle: "RasterImage"
articleTitle: "RasterImage"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.RasterImage class. Represents a raster image supporting raster graphics operations."
type: docs
weight: 770
url: "/java/com.aspose.cad/rasterimage/"
keywords: "RasterImage, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## RasterImage class

Represents a raster image supporting raster graphics operations.

```java
public abstract class RasterImage extends Image implements IRasterImageArgb32PixelLoader
```

## Methods

| Name | Description |
| --- | --- |
| abstract [adjustBrightness](#adjustbrightness)(int) | Adjust of a brightness for image. |
| abstract [adjustContrast](#adjustcontrast)(float) | Image contrasting |
| abstract [adjustGamma](#adjustgamma)(float, float, float) | Gamma-correction of an image. |
| abstract [adjustGamma](#adjustgamma_1)(float) | Gamma-correction of an image. |
| abstract [binarizeBradley](#binarizebradley)(double) | Binarization of an image using Bradley's adaptive thresholding algorithm using the integral image thresholding |
| abstract [binarizeFixed](#binarizefixed)(byte) | Binarization of an image with predefined threshold |
| abstract [binarizeOtsu](#binarizeotsu)() | Binarization of an image with Otsu thresholding |
| abstract [cacheData](../../com.aspose.cad/datastreamsupporter/#cachedata)() | Caches the data and ensures no additional data loading will be performed from the underlying `DataStreamSupporter.DataStreamContainer`. |
| static [canLoad](../../com.aspose.cad/image/#canload)(String) | Determines whether image can be loaded from the specified file path. |
| static [canLoad](../../com.aspose.cad/image/#canload)(String, LoadOptions) | Determines whether an image can be loaded from the specified file path and optionally using the specified open options |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream) | Determines whether image can be loaded from the specified stream. |
| static [canLoad](../../com.aspose.cad/image/#canload)(InputStream, LoadOptions) | Determines whether image can be loaded from the specified stream and optionally using the specified `loadOptions`. |
| [canSave](../../com.aspose.cad/image/#cansave)(ImageOptionsBase) | Determines whether this drawing can be exported with the supplied save options. |
| [close](../../com.aspose.cad/disposableobject/#close)() | Implements the Closable interface and can be used in the try-with-resources statement since JDK 1.7. This method simply call dispose method. |
| abstract [crop](#crop)(Rectangle) | Cropping the image. |
| [crop](#crop_1)(int, int, int, int) | Crop image with shifts. |
| [dispose](../../com.aspose.cad/disposableobject/#dispose)() | Disposes the current instance. |
| [dither](#dither)(DitheringMethod, int) | Performs dithering on the current image. |
| abstract [dither](#dither_1)(DitheringMethod, int, IColorPalette) | Performs dithering on the current image. |
| [equals](#equals)(Object) |  |
| [getAnnotationService](../../com.aspose.cad/image/#getannotationservice)() | Returns the annotation service. |
| [getArgb32Pixel](#getargb32pixel)(int, int) | Returns an image 32-bit ARGB pixel. |
| abstract [getBitsPerPixel](#getbitsperpixel)() | Returns the image bits per pixel count. |
| [getBounds](../../com.aspose.cad/image/#getbounds)() | Returns the bounds of this drawing. The returned rectangle starts at the origin and uses the current [`image size`](../image/#getsize); calling this method also verifies that the image has not been disposed. |
| [getClass](#getclass)() |  |
| [getContainer](../../com.aspose.cad/image/#getcontainer)() | Returns the parent image that contains this image. A `null` value identifies a top-level drawing. Follow the container chain when an operation must be applied to the owning drawing: |
| [getCustomProperties](../../com.aspose.cad/image/#getcustomproperties)() | Returns format-specific custom properties exposed by an overriding image implementation. The base class does not provide custom properties. |
| [getDataStreamContainer](../../com.aspose.cad/datastreamsupporter/#getdatastreamcontainer)() | Returns the object's data stream. |
| [getDefaultArgb32Pixels](#getdefaultargb32pixels)(Rectangle) | Returns the default 32-bit ARGB pixels array. |
| [getDefaultPixels](#getdefaultpixels)(Rectangle, IPartialArgb32PixelLoader) | Supplies default pixels to the partial pixel loader. |
| [getDefaultRawData](#getdefaultrawdata)(Rectangle, IPartialRawDataLoader, RawDataSettings) | Supplies default raw data to the partial raw-data loader. |
| [getDefaultRawData](#getdefaultrawdata_1)(Rectangle, RawDataSettings) | Returns the default raw data array. |
| [getDepth](../../com.aspose.cad/image/#getdepth)() | Returns the drawing depth reported by this image implementation. The base implementation returns `0`; format-specific subclasses may override it when depth is meaningful. |
| [getDisposed](../../com.aspose.cad/disposableobject/#getdisposed)() | Returns a value indicating whether this instance is disposed. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(String) | Returns the file format. |
| static [getFileFormat](../../com.aspose.cad/image/#getfileformat)(InputStream) | Returns the file format. |
| abstract [getHeight](../../com.aspose.cad/image/#getheight)() | Returns the current drawing height. |
| [getHorizontalResolution](#gethorizontalresolution)() | Returns the horizontal resolution, in pixels per inch, of this `RasterImage`. |
| [getPalette](../../com.aspose.cad/image/#getpalette)() | Returns the color palette associated with this image. |
| [getPixel](#getpixel)(int, int) | Returns an image pixel. |
| [getRawCustomColorConverter](#getrawcustomcolorconverter)() | Returns the custom color converter |
| [getRawDataFormat](#getrawdataformat)() | Returns the raw data format. |
| [getRawDataSettings](#getrawdatasettings)() | Returns the current raw data settings. Note when using these settings the data loads without conversion. |
| [getRawFallbackIndex](#getrawfallbackindex)() | Returns the fallback index to use when palette index is out of bounds |
| [getRawIndexedColorConverter](#getrawindexedcolorconverter)() | Returns the indexed color converter |
| [getRawLineSize](#getrawlinesize)() | Returns the raw line size in bytes. |
| [getSize](../../com.aspose.cad/image/#getsize)() | Returns the current drawing dimensions as a new `Size` value. |
| [getStrings](../../com.aspose.cad/image/#getstrings)() | Returns all string values from image. |
| [getTransparentColor](#gettransparentcolor)() | Returns the image transparent color. |
| [getUnitType](../../com.aspose.cad/image/#getunittype)() | Returns current unit type. |
| [getUnitlessDefaultUnitType](../../com.aspose.cad/image/#getunitlessdefaultunittype)() | Assumed unit type when UnitType is set to Unitless |
| [getVerticalResolution](#getverticalresolution)() | Returns the vertical resolution, in pixels per inch, of this `RasterImage`. |
| [getWatermarkGuardService](../../com.aspose.cad/image/#getwatermarkguardservice)() | Returns the watermark service associated with this drawing. |
| abstract [getWidth](../../com.aspose.cad/image/#getwidth)() | Returns the current drawing width. |
| abstract [grayscale](#grayscale)() | Transformation of an image to its grayscale representation |
| [hasAlpha](#hasalpha)() | Gets a value indicating whether this instance has alpha. |
| [hasTransparentColor](#hastransparentcolor)() | Gets a value indicating whether image has transparent color. |
| [hashCode](#hashcode)() |  |
| abstract [isCached](../../com.aspose.cad/datastreamsupporter/#iscached)() | Returns a value indicating whether object's data is cached currently and no data reading is required. |
| [isRawDataAvailable](#israwdataavailable)() | Returns a value indicating whether raw data loading is available. |
| static [load](../../com.aspose.cad/image/#load)(String, LoadOptions) | Loads a drawing from a file using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(String) | Loads a drawing from a file using default `LoadOptions`. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, LoadOptions) | Loads a drawing from an input stream using the specified options. |
| static [load](../../com.aspose.cad/image/#load)(InputStream, String, LoadOptions) | Loads a drawing from a stream and uses `fileName` as the format hint. This overload is useful when the stream itself has no file-system name. |
| static [load](../../com.aspose.cad/image/#load)(InputStream) | Loads a drawing from an input stream using default `LoadOptions`. |
| [loadArgb32Pixels](#loadargb32pixels)(Rectangle) | Loads 32-bit ARGB pixels. |
| [loadCmykPixels](#loadcmykpixels)(Rectangle) | Loads pixels in CMYK format. |
| [loadPartialArgb32Pixels](#loadpartialargb32pixels)(Rectangle, IPartialArgb32PixelLoader) | Loads 32-bit ARGB pixels partially by packs. |
| [loadPartialPixels](#loadpartialpixels)(Rectangle, IPartialPixelLoader) | Loads pixels partially by packs. |
| [loadPixels](#loadpixels)(Rectangle) | Loads pixels. |
| [loadRawData](#loadrawdata)(Rectangle, RawDataSettings, IPartialRawDataLoader) | Loads raw data. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readScanLine](#readscanline)(int) | Reads the whole scan line by the specified scan line index. |
| [readScanLineArgb](#readscanlineargb)(int) | Reads the whole scan line by the specified scan line index. |
| abstract [resize](#resize)(int, int, ResizeType) | Resizes the image. |
| abstract [resize](#resize_1)(int, int, ImageResizeSettings) | Resizes the image. |
| abstract [rotate](#rotate)(float, boolean, Color) | Rotate image around the center. |
| [save](../../com.aspose.cad/image/#save)() | Saves the image data to the underlying stream. |
| [save](../../com.aspose.cad/image/#save)(String, ImageOptionsBase) | Exports this drawing to a file using the specified format options. The concrete [`ImageOptionsBase`](../../com.aspose.cad.imageoptions/imageoptionsbase/) implementation selects the target format. |
| [save](../../com.aspose.cad/image/#save)(OutputStream, ImageOptionsBase) | Exports this drawing to an output stream using the specified format options. The method writes synchronously and does not close the caller-owned stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(OutputStream) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(RandomAccessFile) | Saves the object's data to the specified stream. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String) | Saves the object's data to the specified file location. |
| [save](../../com.aspose.cad/datastreamsupporter/#save)(String, boolean) | Saves the object's data to the specified file location. |
| [saveArgb32Pixels](#saveargb32pixels)(Rectangle, int[]) | Saves the 32-bit ARGB pixels. |
| [saveCmykPixels](#savecmykpixels)(Rectangle, CmykColor[]) | Saves the pixels. |
| [savePixels](#savepixels)(Rectangle, Color[]) | Saves the pixels. |
| [saveRawData](#saverawdata)(byte[], int, Rectangle, RawDataSettings) | Saves the raw data. |
| [setArgb32Pixel](#setargb32pixel)(int, int, int) | Sets an image 32-bit ARGB pixel for the specified position. |
| [setHorizontalResolution](#sethorizontalresolution)(double) | Sets the horizontal resolution, in pixels per inch, of this `RasterImage`. |
| [setPalette](#setpalette)(IColorPalette, boolean) | Sets the image palette. |
| [setPalette](../../com.aspose.cad/image/#setpalette)(IColorPalette) | Replaces the color palette associated with this image. Palette change notifications are raised before and after the value is replaced; assigning the current instance has no effect. |
| [setPixel](#setpixel)(int, int, Color) | Sets an image pixel for the specified position. |
| [setRawCustomColorConverter](#setrawcustomcolorconverter)(IColorConverter) | Sets the custom color converter |
| [setRawFallbackIndex](#setrawfallbackindex)(int) | Sets the fallback index to use when palette index is out of bounds |
| [setRawIndexedColorConverter](#setrawindexedcolorconverter)(IIndexedColorConverter) | Sets the indexed color converter |
| [setResolution](#setresolution)(double, double) | Sets the resolution for this `RasterImage`. |
| [setTransparentColor](#settransparentcolor)(boolean) | Sets the image transparent color. |
| [setTransparentColor](#settransparentcolor_1)(Color) | Sets the image transparent color. |
| [setVerticalResolution](#setverticalresolution)(double) | Sets the vertical resolution, in pixels per inch, of this `RasterImage`. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeScanLine](#writescanline)(int, int[]) | Writes the whole scan line to the specified scan line index. |
| [writeScanLine](#writescanline_1)(int, Color[]) | Writes the whole scan line to the specified scan line index. |

### adjustBrightness(int) {#adjustbrightness}

Adjust of a brightness for image.

```java
public abstract void adjustBrightness(int brightness)
```

| Parameter | Type | Description |
| --- | --- | --- |
| brightness | int | Brightness value. |

### adjustContrast(float) {#adjustcontrast}

Image contrasting

```java
public abstract void adjustContrast(float contrast)
```

| Parameter | Type | Description |
| --- | --- | --- |
| contrast | float | Contrast value (in range [-100; 100]) |

### adjustGamma(float, float, float) {#adjustgamma}

Gamma-correction of an image.

```java
public abstract void adjustGamma(float gammaRed, float gammaGreen, float gammaBlue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| gammaRed | float | Gamma for red channel coefficient |
| gammaGreen | float | Gamma for green channel coefficient |
| gammaBlue | float | Gamma for blue channel coefficient |

### adjustGamma(float) {#adjustgamma_1}

Gamma-correction of an image.

```java
public abstract void adjustGamma(float gamma)
```

| Parameter | Type | Description |
| --- | --- | --- |
| gamma | float | Gamma for red, green and blue channels coefficient |

### binarizeBradley(double) {#binarizebradley}

Binarization of an image using Bradley's adaptive thresholding algorithm using the integral image thresholding

```java
public abstract void binarizeBradley(double brightnessDifference)
```

| Parameter | Type | Description |
| --- | --- | --- |
| brightnessDifference | double | The brightness difference between pixel and the average of an s x s window of pixels centered around this pixel. |

### binarizeFixed(byte) {#binarizefixed}

Binarization of an image with predefined threshold

```java
public abstract void binarizeFixed(byte threshold)
```

| Parameter | Type | Description |
| --- | --- | --- |
| threshold | byte | Threshold value. If corresponding gray value of a pixel is greater than threshold, a value of 255 will be assigned to it, 0 otherwise. |

### binarizeOtsu() {#binarizeotsu}

Binarization of an image with Otsu thresholding

```java
public abstract void binarizeOtsu()
```

### crop(Rectangle) {#crop}

Cropping the image.

```java
public abstract void crop(Rectangle rectangle)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rectangle | Rectangle | The rectangle. |

### crop(int, int, int, int) {#crop_1}

Crop image with shifts.

```java
public void crop(int leftShift, int rightShift, int topShift, int bottomShift)
```

| Parameter | Type | Description |
| --- | --- | --- |
| leftShift | int | The left shift. |
| rightShift | int | The right shift. |
| topShift | int | The top shift. |
| bottomShift | int | The bottom shift. |

### dither(DitheringMethod, int) {#dither}

Performs dithering on the current image.

```java
public void dither(DitheringMethod ditheringMethod, int bitsCount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ditheringMethod | DitheringMethod | The dithering method. |
| bitsCount | int | The final bits count for dithering. |

### dither(DitheringMethod, int, IColorPalette) {#dither_1}

Performs dithering on the current image.

```java
public abstract void dither(DitheringMethod ditheringMethod, int bitsCount, IColorPalette customPalette)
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

### getArgb32Pixel(int, int) {#getargb32pixel}

Returns an image 32-bit ARGB pixel.

```java
public int getArgb32Pixel(int x, int y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | int | The pixel x location. |
| y | int | The pixel y location. |

**Returns:** The 32-bit ARGB pixel for the specified location.

### getBitsPerPixel() {#getbitsperpixel}

Returns the image bits per pixel count.

```java
public abstract int getBitsPerPixel()
```

**Returns:** The image bits per pixel count.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getDefaultArgb32Pixels(Rectangle) {#getdefaultargb32pixels}

Returns the default 32-bit ARGB pixels array.

```java
public int[] getDefaultArgb32Pixels(Rectangle rectangle)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rectangle | Rectangle | The rectangle to get pixels for. |

**Returns:** The default pixels array.

### getDefaultPixels(Rectangle, IPartialArgb32PixelLoader) {#getdefaultpixels}

Supplies default pixels to the partial pixel loader.

```java
public void getDefaultPixels(Rectangle rectangle, IPartialArgb32PixelLoader partialPixelLoader)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rectangle | Rectangle | The rectangle to get pixels for. |
| partialPixelLoader | IPartialArgb32PixelLoader | The partial pixel loader. |

### getDefaultRawData(Rectangle, IPartialRawDataLoader, RawDataSettings) {#getdefaultrawdata}

Supplies default raw data to the partial raw-data loader.

```java
public void getDefaultRawData(Rectangle rectangle, IPartialRawDataLoader partialRawDataLoader, RawDataSettings rawDataSettings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rectangle | Rectangle | The rectangle to get raw data for. |
| partialRawDataLoader | IPartialRawDataLoader | The partial raw data loader. |
| rawDataSettings | RawDataSettings | The raw data settings. |

### getDefaultRawData(Rectangle, RawDataSettings) {#getdefaultrawdata_1}

Returns the default raw data array.

```java
public byte[] getDefaultRawData(Rectangle rectangle, RawDataSettings rawDataSettings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rectangle | Rectangle | The rectangle to get raw data for. |
| rawDataSettings | RawDataSettings | The raw data settings. |

**Returns:** The default raw data array.

### getHorizontalResolution() {#gethorizontalresolution}

Returns the horizontal resolution, in pixels per inch, of this `RasterImage`.

Note by default this value is always 96 since different platforms cannot return the screen resolution. You may consider using the SetResolution method for updating both resolution values in single call.

```java
public double getHorizontalResolution()
```

**Returns:** The horizontal resolution.

### getPixel(int, int) {#getpixel}

Returns an image pixel.

```java
public Color getPixel(int x, int y)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | int | The pixel x location. |
| y | int | The pixel y location. |

**Returns:** The pixel color for the specified location.

### getRawCustomColorConverter() {#getrawcustomcolorconverter}

Returns the custom color converter

```java
public IColorConverter getRawCustomColorConverter()
```

**Returns:** The custom color converter

### getRawDataFormat() {#getrawdataformat}

Returns the raw data format.

```java
public PixelDataFormat getRawDataFormat()
```

**Returns:** The raw data format.

### getRawDataSettings() {#getrawdatasettings}

Returns the current raw data settings. Note when using these settings the data loads without conversion.

```java
public RawDataSettings getRawDataSettings()
```

**Returns:** The current raw data settings.

### getRawFallbackIndex() {#getrawfallbackindex}

Returns the fallback index to use when palette index is out of bounds

```java
public int getRawFallbackIndex()
```

**Returns:** The fallback index to use when palette index is out of bounds

### getRawIndexedColorConverter() {#getrawindexedcolorconverter}

Returns the indexed color converter

```java
public IIndexedColorConverter getRawIndexedColorConverter()
```

**Returns:** The indexed color converter

### getRawLineSize() {#getrawlinesize}

Returns the raw line size in bytes.

```java
public int getRawLineSize()
```

**Returns:** The raw line size in bytes.

### getTransparentColor() {#gettransparentcolor}

Returns the image transparent color.

```java
public Color getTransparentColor()
```

**Returns:** the image transparent color.

### getVerticalResolution() {#getverticalresolution}

Returns the vertical resolution, in pixels per inch, of this `RasterImage`.

Note by default this value is always 96 since different platforms cannot return the screen resolution. You may consider using the SetResolution method for updating both resolution values in single call.

```java
public double getVerticalResolution()
```

**Returns:** The vertical resolution.

### grayscale() {#grayscale}

Transformation of an image to its grayscale representation

```java
public abstract void grayscale()
```

### hasAlpha() {#hasalpha}

Gets a value indicating whether this instance has alpha.

```java
public boolean hasAlpha()
```

**Returns:** `true` if this instance has alpha; otherwise, `false`.

### hasTransparentColor() {#hastransparentcolor}

Gets a value indicating whether image has transparent color.

```java
public boolean hasTransparentColor()
```

**Returns:** boolean

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isRawDataAvailable() {#israwdataavailable}

Returns a value indicating whether raw data loading is available.

```java
public boolean isRawDataAvailable()
```

**Returns:** `true` if this raw data loading is available; otherwise, `false`.

### loadArgb32Pixels(Rectangle) {#loadargb32pixels}

Loads 32-bit ARGB pixels.

```java
public int[] loadArgb32Pixels(Rectangle rectangle)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rectangle | Rectangle | The rectangle to load pixels from. |

**Returns:** The loaded 32-bit ARGB pixels array.

### loadCmykPixels(Rectangle) {#loadcmykpixels}

Loads pixels in CMYK format.

```java
public CmykColor[] loadCmykPixels(Rectangle rectangle)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rectangle | Rectangle | The rectangle to load pixels from. |

**Returns:** The loaded CMYK pixels array.

### loadPartialArgb32Pixels(Rectangle, IPartialArgb32PixelLoader) {#loadpartialargb32pixels}

Loads 32-bit ARGB pixels partially by packs.

```java
public void loadPartialArgb32Pixels(Rectangle desiredRectangle, IPartialArgb32PixelLoader pixelLoader)
```

| Parameter | Type | Description |
| --- | --- | --- |
| desiredRectangle | Rectangle | The desired rectangle. |
| pixelLoader | IPartialArgb32PixelLoader | The 32-bit ARGB pixel loader. |

### loadPartialPixels(Rectangle, IPartialPixelLoader) {#loadpartialpixels}

Loads pixels partially by packs.

```java
public void loadPartialPixels(Rectangle desiredRectangle, IPartialPixelLoader pixelLoader)
```

| Parameter | Type | Description |
| --- | --- | --- |
| desiredRectangle | Rectangle | The desired rectangle. |
| pixelLoader | IPartialPixelLoader | The pixel loader. |

### loadPixels(Rectangle) {#loadpixels}

Loads pixels.

```java
public Color[] loadPixels(Rectangle rectangle)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rectangle | Rectangle | The rectangle to load pixels from. |

**Returns:** The loaded pixels array.

### loadRawData(Rectangle, RawDataSettings, IPartialRawDataLoader) {#loadrawdata}

Loads raw data.

```java
public void loadRawData(Rectangle rectangle, RawDataSettings rawDataSettings, IPartialRawDataLoader rawDataLoader)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rectangle | Rectangle | The rectangle to load raw data from. |
| rawDataSettings | RawDataSettings | The raw data settings to use for loaded data. Note if data is not in the format specified then data conversion will be performed. |
| rawDataLoader | IPartialRawDataLoader | The raw data loader. |

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### readScanLine(int) {#readscanline}

Reads the whole scan line by the specified scan line index.

```java
public Color[] readScanLine(int scanLineIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scanLineIndex | int | Zero based index of the scan line. |

**Returns:** The scan line pixel color values array.

### readScanLineArgb(int) {#readscanlineargb}

Reads the whole scan line by the specified scan line index.

```java
public int[] readScanLineArgb(int scanLineIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scanLineIndex | int | Zero based index of the scan line. |

**Returns:** The scan line pixel color values array as ARGB.

### resize(int, int, ResizeType) {#resize}

Resizes the image.

```java
public abstract void resize(int newWidth, int newHeight, ResizeType resizeType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| newWidth | int | The new width. |
| newHeight | int | The new height. |
| resizeType | ResizeType | The resize type. |

### resize(int, int, ImageResizeSettings) {#resize_1}

Resizes the image.

```java
public abstract void resize(int newWidth, int newHeight, ImageResizeSettings settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| newWidth | int | The new width. |
| newHeight | int | The new height. |
| settings | ImageResizeSettings | The resize settings. |

### rotate(float, boolean, Color) {#rotate}

Rotate image around the center.

```java
public abstract void rotate(float angle, boolean resizeProportionally, Color backgroundColor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| angle | float | The rotate angle in degrees. Positive values will rotate clockwise. |
| resizeProportionally | boolean | if set to `true` you will have your image size changed according to rotated rectangle (corner points) projections in other case that leaves dimensions untouched and only internal image contents are rotated. |
| backgroundColor | Color | Color of the background. |

### saveArgb32Pixels(Rectangle, int[]) {#saveargb32pixels}

Saves the 32-bit ARGB pixels.

```java
public void saveArgb32Pixels(Rectangle rectangle, int[] pixels)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rectangle | Rectangle | The rectangle to save pixels to. |
| pixels | int[] | The 32-bit ARGB pixels array. |

### saveCmykPixels(Rectangle, CmykColor[]) {#savecmykpixels}

Saves the pixels.

```java
public void saveCmykPixels(Rectangle rectangle, CmykColor[] pixels)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rectangle | Rectangle | The rectangle to save pixels to. |
| pixels | CmykColor[] | The CMYK pixels array. |

### savePixels(Rectangle, Color[]) {#savepixels}

Saves the pixels.

```java
public void savePixels(Rectangle rectangle, Color[] pixels)
```

| Parameter | Type | Description |
| --- | --- | --- |
| rectangle | Rectangle | The rectangle to save pixels to. |
| pixels | Color[] | The pixels array. |

### saveRawData(byte[], int, Rectangle, RawDataSettings) {#saverawdata}

Saves the raw data.

```java
public void saveRawData(byte[] data, int dataOffset, Rectangle rectangle, RawDataSettings rawDataSettings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | byte[] | The raw data. |
| dataOffset | int | The starting raw data offset. |
| rectangle | Rectangle | The raw data rectangle. |
| rawDataSettings | RawDataSettings | The raw data settings the data is in. |

### setArgb32Pixel(int, int, int) {#setargb32pixel}

Sets an image 32-bit ARGB pixel for the specified position.

```java
public void setArgb32Pixel(int x, int y, int argb32Color)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | int | The pixel x location. |
| y | int | The pixel y location. |
| argb32Color | int | The 32-bit ARGB pixel for the specified position. |

### setHorizontalResolution(double) {#sethorizontalresolution}

Sets the horizontal resolution, in pixels per inch, of this `RasterImage`.

Note by default this value is always 96 since different platforms cannot return the screen resolution. You may consider using the SetResolution method for updating both resolution values in single call.

```java
public void setHorizontalResolution(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The horizontal resolution. |

### setPalette(IColorPalette, boolean) {#setpalette}

Sets the image palette.

```java
public void setPalette(IColorPalette palette, boolean updateColors)
```

| Parameter | Type | Description |
| --- | --- | --- |
| palette | IColorPalette | The palette to set. |
| updateColors | boolean | if set to `true` colors will be updated according to the new palette; otherwise color indexes remain unchanged. Note that unchanged indexes may crash the image on loading if some indexes have no corresponding palette entries. |

### setPixel(int, int, Color) {#setpixel}

Sets an image pixel for the specified position.

```java
public void setPixel(int x, int y, Color color)
```

| Parameter | Type | Description |
| --- | --- | --- |
| x | int | The pixel x location. |
| y | int | The pixel y location. |
| color | Color | The pixel color for the specified position. |

### setRawCustomColorConverter(IColorConverter) {#setrawcustomcolorconverter}

Sets the custom color converter

```java
public void setRawCustomColorConverter(IColorConverter value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IColorConverter | The custom color converter |

### setRawFallbackIndex(int) {#setrawfallbackindex}

Sets the fallback index to use when palette index is out of bounds

```java
public void setRawFallbackIndex(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The fallback index to use when palette index is out of bounds |

### setRawIndexedColorConverter(IIndexedColorConverter) {#setrawindexedcolorconverter}

Sets the indexed color converter

```java
public void setRawIndexedColorConverter(IIndexedColorConverter value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IIndexedColorConverter | The indexed color converter |

### setResolution(double, double) {#setresolution}

Sets the resolution for this `RasterImage`.

```java
public void setResolution(double dpiX, double dpiY)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dpiX | double | The horizontal resolution, in dots per inch, of the `RasterImage`. |
| dpiY | double | The vertical resolution, in dots per inch, of the `RasterImage`. |

### setTransparentColor(boolean) {#settransparentcolor}

Sets the image transparent color.

```java
public void setTransparentColor(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setTransparentColor(Color) {#settransparentcolor_1}

Sets the image transparent color.

```java
public void setTransparentColor(Color value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color | the image transparent color. |

### setVerticalResolution(double) {#setverticalresolution}

Sets the vertical resolution, in pixels per inch, of this `RasterImage`.

Note by default this value is always 96 since different platforms cannot return the screen resolution. You may consider using the SetResolution method for updating both resolution values in single call.

```java
public void setVerticalResolution(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | The vertical resolution. |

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

### writeScanLine(int, int[]) {#writescanline}

Writes the whole scan line to the specified scan line index.

```java
public void writeScanLine(int scanLineIndex, int[] pixels)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scanLineIndex | int | Zero based index of the scan line. |
| pixels | int[] | The pixel colors array as ARGB to write. |

### writeScanLine(int, Color[]) {#writescanline_1}

Writes the whole scan line to the specified scan line index.

```java
public void writeScanLine(int scanLineIndex, Color[] pixels)
```

| Parameter | Type | Description |
| --- | --- | --- |
| scanLineIndex | int | Zero based index of the scan line. |
| pixels | Color[] | The pixel colors array to write. |

### See Also

* class [Image](../image/)
* interface [IRasterImageArgb32PixelLoader](../irasterimageargb32pixelloader/)
* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

