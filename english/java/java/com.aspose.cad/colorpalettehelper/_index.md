---
title: "ColorPaletteHelper Class"
linktitle: "ColorPaletteHelper"
articleTitle: "ColorPaletteHelper"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.ColorPaletteHelper class. Helper class for color palettes manipulation."
type: docs
weight: 160
url: "/java/com.aspose.cad/colorpalettehelper/"
keywords: "ColorPaletteHelper, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ColorPaletteHelper class

Helper class for color palettes manipulation.

```java
public final class ColorPaletteHelper
```

## Methods

| Name | Description |
| --- | --- |
| static [create4Bit](#create4bit)() | Creates the 4 bit color palette. |
| static [create4BitGrayscale](#create4bitgrayscale)(boolean) | Creates the 4 bit grayscale palette. |
| static [create8Bit](#create8bit)() | Creates the 8 bit color palette. |
| static [create8BitGrayscale](#create8bitgrayscale)(boolean) | Creates the 8 bit grayscale palette. |
| static [createMonochrome](#createmonochrome)() | Creates a monochrome color palette containing 2 colors only. |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| static [getCloseImagePalette](#getcloseimagepalette)(RasterImage, int) | Returns color palette from raster image (palletizes image) in case the image does not have one. In case palette exists it will be used instead performing calculations. |
| static [getDownscalePalette](#getdownscalepalette)(RasterImage) | Get 256 color palette, composed from upper bits of initial image color values. |
| static [getUniformColorPalette](#getuniformcolorpalette)(RasterImage) | Get uniform 256 color palette. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### create4Bit() {#create4bit}

Creates the 4 bit color palette.

```java
public static IColorPalette create4Bit()
```

**Returns:** The 4 bit color palette.

### create4BitGrayscale(boolean) {#create4bitgrayscale}

Creates the 4 bit grayscale palette.

```java
public static IColorPalette create4BitGrayscale(boolean minIsWhite)
```

| Parameter | Type | Description |
| --- | --- | --- |
| minIsWhite | boolean | if set to `true` the palette starts with white color, otherwise it starts with black color. |

**Returns:** The 4 bit grayscale palette.

### create8Bit() {#create8bit}

Creates the 8 bit color palette.

```java
public static IColorPalette create8Bit()
```

**Returns:** The 8 bit color palette.

### create8BitGrayscale(boolean) {#create8bitgrayscale}

Creates the 8 bit grayscale palette.

```java
public static IColorPalette create8BitGrayscale(boolean minIsWhite)
```

| Parameter | Type | Description |
| --- | --- | --- |
| minIsWhite | boolean | if set to `true` the palette starts with white color, otherwise it starts with black color. |

**Returns:** The 8 bit grayscale palette.

### createMonochrome() {#createmonochrome}

Creates a monochrome color palette containing 2 colors only.

```java
public static IColorPalette createMonochrome()
```

**Returns:** Color palette for monochrome images.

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

### getCloseImagePalette(RasterImage, int) {#getcloseimagepalette}

Returns color palette from raster image (palletizes image) in case the image does not have one. In case palette exists it will be used instead performing calculations.

```java
public static IColorPalette getCloseImagePalette(RasterImage image, int entriesCount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image | RasterImage | The raster image. |
| entriesCount | int | The desired entries count. |

**Returns:** The color palette which starts with the most frequent colors from the and contains entries.

### getDownscalePalette(RasterImage) {#getdownscalepalette}

Get 256 color palette, composed from upper bits of initial image color values.

```java
public static ColorPalette getDownscalePalette(RasterImage image)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image | RasterImage | The image. |

**Returns:** The `ColorPalette`.

### getUniformColorPalette(RasterImage) {#getuniformcolorpalette}

Get uniform 256 color palette.

```java
public static ColorPalette getUniformColorPalette(RasterImage image)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image | RasterImage | The image. |

**Returns:** The `ColorPalette`.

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

* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

