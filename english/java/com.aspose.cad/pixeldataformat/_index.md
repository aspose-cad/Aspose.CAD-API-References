---
title: "PixelDataFormat Class"
linktitle: "PixelDataFormat"
articleTitle: "PixelDataFormat"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.PixelDataFormat class. The pixel data format."
type: docs
weight: 720
url: "/java/com.aspose.cad/pixeldataformat/"
keywords: "PixelDataFormat, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## PixelDataFormat class

The pixel data format.

```java
public class PixelDataFormat
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) | Determines whether the specified Object is equal to this instance. |
| [getBitsPerPixel](#getbitsperpixel)() | Returns the bits per pixel. |
| [getChannelBits](#getchannelbits)() | Returns the bits count for each channel. |
| [getChannelsCount](#getchannelscount)() | Returns the channels count. |
| [getClass](#getclass)() |  |
| static [getCmyk](#getcmyk)() | Returns the `PixelDataFormat` defined for 32 bits per pixel with 8 bits for each of the cyan, magenta, yellow and black. |
| static [getGrayscale](#getgrayscale)() | Returns the `PixelDataFormat` defined for 8 bits per pixel with 8 bits representing grayscale intensity in the 0-255 interval. |
| static [getGrayscaleAlpha](#getgrayscalealpha)() | Returns the `PixelDataFormat` defined for 16 bits per pixel with 8 bits representing grayscale intensity in the 0-255 interval and additional 8 bit alpha component. |
| [getPixelFormat](#getpixelformat)() | Returns the pixel format. |
| static [getRgb16Bpp555](#getrgb16bpp555)() | Returns the `PixelDataFormat` defined for 16 bits per pixel with 5 bits for each of the red, green and blue, alpha is not defined. |
| static [getRgb24Bpp](#getrgb24bpp)() | Returns the `PixelDataFormat` defined for 24 bits per pixel with 8 bits for each of the alpha, red, green and blue, alpha is not defined. |
| static [getRgb24BppPng](#getrgb24bpppng)() | Returns the `PixelDataFormat` defined for 24 bits per pixel with 8 bits for each of the alpha, red, green and blue, alpha is not defined. |
| static [getRgb32Bpp](#getrgb32bpp)() | Returns the `PixelDataFormat` defined for 32 bits per pixel with 8 bits for each of the alpha, red, green and blue. |
| static [getRgbIndexed1Bpp](#getrgbindexed1bpp)() | Returns the `PixelDataFormat` defined for indexed 1 bit per color. The indexed pixel data storage is intended to allow data storage and retrieval everywhere the color palette is used. Use with caution, because may require conversion from one palette to another or from RGBA to indexed color model. |
| static [getRgbIndexed2Bpp](#getrgbindexed2bpp)() | Returns the `PixelDataFormat` defined for indexed 2 bit per color. The indexed pixel data storage is intended to allow data storage and retrieval everywhere the color palette is used. Use with caution, because may require conversion from one palette to another or from RGBA to indexed color model. |
| static [getRgbIndexed4Bpp](#getrgbindexed4bpp)() | Returns the `PixelDataFormat` defined for indexed 4 bit per color. The indexed pixel data storage is intended to allow data storage and retrieval everywhere the color palette is used. Use with caution, because may require conversion from one palette to another or from RGBA to indexed color model. |
| static [getRgbIndexed8Bpp](#getrgbindexed8bpp)() | Returns the `PixelDataFormat` defined for indexed 8 bit per color. The indexed pixel data storage is intended to allow data storage and retrieval everywhere the color palette is used. Use with caution, because may require conversion from one palette to another or from RGBA to indexed color model. |
| static [getRgba32Bpp](#getrgba32bpp)() | Returns the `PixelDataFormat` defined for 32 bits per pixel with 8 bits for each of the alpha, red, green and blue. |
| static [getYCbCr](#getycbcr)() | Returns the `PixelDataFormat` defined for 24 bits per pixel with 8 bits for each of the luma, blue-difference and red-difference chroma components. |
| static [getYcck](#getycck)() | Returns the `PixelDataFormat` defined for 32 bits per pixel with 8 bits for each of the luma, blue-difference, red-difference and black chroma components. |
| [hashCode](#hashcode)() | Returns a hash code for this instance. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](#op_equality)(PixelDataFormat, PixelDataFormat) | Returns result of equality for two `PixelDataFormat` classes. |
| static [op_Inequality](#op_inequality)(PixelDataFormat, PixelDataFormat) | Returns result of non-equality for two `PixelDataFormat` classes. |
| [toString](#tostring)() | Returns a String that represents this instance. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### equals(Object) {#equals}

Determines whether the specified [Object](http://docs.oracle.com/javase/7/docs/api/java/lang/Object.html?is-external=true) is equal to this instance.

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | The Object to compare with this instance. |

**Returns:** `true` if the specified [Object](http://docs.oracle.com/javase/7/docs/api/java/lang/Object.html?is-external=true) is equal to this instance; otherwise, `false`.

### getBitsPerPixel() {#getbitsperpixel}

Returns the bits per pixel.

```java
public int getBitsPerPixel()
```

**Returns:** The bits per pixel.

### getChannelBits() {#getchannelbits}

Returns the bits count for each channel.

```java
public int[] getChannelBits()
```

**Returns:** The channel bits.

### getChannelsCount() {#getchannelscount}

Returns the channels count.

```java
public int getChannelsCount()
```

**Returns:** The channels count.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCmyk() {#getcmyk}

Returns the `PixelDataFormat` defined for 32 bits per pixel with 8 bits for each of the cyan, magenta, yellow and black.

```java
public static PixelDataFormat getCmyk()
```

**Returns:** The `PixelDataFormat` defined for 32 bits per pixel with 8 bits for each of the cyan, magenta, yellow and black.

### getGrayscale() {#getgrayscale}

Returns the `PixelDataFormat` defined for 8 bits per pixel with 8 bits representing grayscale intensity in the 0-255 interval.

```java
public static PixelDataFormat getGrayscale()
```

**Returns:** The `PixelDataFormat` defined for 8 bits per pixel with 8 bits representing grayscale intensity in the 0-255 interval.

### getGrayscaleAlpha() {#getgrayscalealpha}

Returns the `PixelDataFormat` defined for 16 bits per pixel with 8 bits representing grayscale intensity in the 0-255 interval and additional 8 bit alpha component.

```java
public static PixelDataFormat getGrayscaleAlpha()
```

**Returns:** The `PixelDataFormat` defined for 16 bits per pixel with 8 bits representing grayscale intensity in the 0-255 interval and additional 8 bit alpha component.

### getPixelFormat() {#getpixelformat}

Returns the pixel format.

```java
public PixelFormat getPixelFormat()
```

**Returns:** The pixel format.

### getRgb16Bpp555() {#getrgb16bpp555}

Returns the `PixelDataFormat` defined for 16 bits per pixel with 5 bits for each of the red, green and blue, alpha is not defined.

```java
public static PixelDataFormat getRgb16Bpp555()
```

**Returns:** The `PixelDataFormat` defined for 16 bits per pixel with 5 bits for each of the red, green and blue, alpha is not defined.

### getRgb24Bpp() {#getrgb24bpp}

Returns the `PixelDataFormat` defined for 24 bits per pixel with 8 bits for each of the alpha, red, green and blue, alpha is not defined.

```java
public static PixelDataFormat getRgb24Bpp()
```

**Returns:** The `PixelDataFormat` defined for 24 bits per pixel with 8 bits for each of the alpha, red, green and blue, alpha is not defined.

### getRgb24BppPng() {#getrgb24bpppng}

Returns the `PixelDataFormat` defined for 24 bits per pixel with 8 bits for each of the alpha, red, green and blue, alpha is not defined.

```java
public static PixelDataFormat getRgb24BppPng()
```

**Returns:** The `PixelDataFormat` defined for 24 bits per pixel with 8 bits for each of the alpha, red, green and blue, alpha is not defined.

### getRgb32Bpp() {#getrgb32bpp}

Returns the `PixelDataFormat` defined for 32 bits per pixel with 8 bits for each of the alpha, red, green and blue.

```java
public static PixelDataFormat getRgb32Bpp()
```

**Returns:** The `PixelDataFormat` defined for 32 bits per pixel with 8 bits for each of the alpha, red, green and blue.

### getRgbIndexed1Bpp() {#getrgbindexed1bpp}

Returns the `PixelDataFormat` defined for indexed 1 bit per color.
The indexed pixel data storage is intended to allow data storage and retrieval everywhere the color palette is used.
Use with caution, because may require conversion from one palette to another or from RGBA to indexed color model.

```java
public static PixelDataFormat getRgbIndexed1Bpp()
```

**Returns:** The `PixelDataFormat` defined for indexed 1 bit per color.

### getRgbIndexed2Bpp() {#getrgbindexed2bpp}

Returns the `PixelDataFormat` defined for indexed 2 bit per color.
The indexed pixel data storage is intended to allow data storage and retrieval everywhere the color palette is used.
Use with caution, because may require conversion from one palette to another or from RGBA to indexed color model.

```java
public static PixelDataFormat getRgbIndexed2Bpp()
```

**Returns:** The `PixelDataFormat` defined for indexed 2 bit per color.

### getRgbIndexed4Bpp() {#getrgbindexed4bpp}

Returns the `PixelDataFormat` defined for indexed 4 bit per color.
The indexed pixel data storage is intended to allow data storage and retrieval everywhere the color palette is used.
Use with caution, because may require conversion from one palette to another or from RGBA to indexed color model.

```java
public static PixelDataFormat getRgbIndexed4Bpp()
```

**Returns:** The `PixelDataFormat` defined for indexed 4 bit per color.

### getRgbIndexed8Bpp() {#getrgbindexed8bpp}

Returns the `PixelDataFormat` defined for indexed 8 bit per color.
The indexed pixel data storage is intended to allow data storage and retrieval everywhere the color palette is used.
Use with caution, because may require conversion from one palette to another or from RGBA to indexed color model.

```java
public static PixelDataFormat getRgbIndexed8Bpp()
```

**Returns:** The `PixelDataFormat` defined for indexed 8 bit per color.

### getRgba32Bpp() {#getrgba32bpp}

Returns the `PixelDataFormat` defined for 32 bits per pixel with 8 bits for each of the alpha, red, green and blue.

```java
public static PixelDataFormat getRgba32Bpp()
```

**Returns:** The `PixelDataFormat` defined for 32 bits per pixel with 8 bits for each of the alpha, red, green and blue.

### getYCbCr() {#getycbcr}

Returns the `PixelDataFormat` defined for 24 bits per pixel with 8 bits for each of the luma, blue-difference and red-difference chroma components.

```java
public static PixelDataFormat getYCbCr()
```

**Returns:** The `PixelDataFormat` defined for 24 bits per pixel with 8 bits for each of the luma, blue-difference and red-difference chroma components.

### getYcck() {#getycck}

Returns the `PixelDataFormat` defined for 32 bits per pixel with 8 bits for each of the luma, blue-difference, red-difference and black chroma components.

```java
public static PixelDataFormat getYcck()
```

**Returns:** The `PixelDataFormat` defined for 32 bits per pixel with 8 bits for each of the luma, blue-difference, red-difference and black chroma components.

### hashCode() {#hashcode}

Returns a hash code for this instance.

```java
public int hashCode()
```

**Returns:** A hash code for this instance, suitable for use in hashing algorithms and data structures like a hash table.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Equality(PixelDataFormat, PixelDataFormat) {#op_equality}

Returns result of equality for two `PixelDataFormat` classes.

```java
public static boolean op_Equality(PixelDataFormat pixelFormat1, PixelDataFormat pixelFormat2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pixelFormat1 | PixelDataFormat | The first `PixelDataFormat` to compare. |
| pixelFormat2 | PixelDataFormat | The second `PixelDataFormat` to compare. |

**Returns:** `true` if both `pixelFormat1` and `pixelFormat2` contain equal data or both parameters are null.

### op_Inequality(PixelDataFormat, PixelDataFormat) {#op_inequality}

Returns result of non-equality for two `PixelDataFormat` classes.

```java
public static boolean op_Inequality(PixelDataFormat pixelFormat1, PixelDataFormat pixelFormat2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pixelFormat1 | PixelDataFormat | The first `PixelDataFormat` to compare. |
| pixelFormat2 | PixelDataFormat | The second `PixelDataFormat` to compare. |

**Returns:** `true` if both `pixelFormat1` and `pixelFormat2` contain non-equal data or one of the parameters is null.

### toString() {#tostring}

Returns a [String](http://docs.oracle.com/javase/7/docs/api/java/lang/String.html?is-external=true) that represents this instance.

```java
public String toString()
```

**Returns:** A [String](http://docs.oracle.com/javase/7/docs/api/java/lang/String.html?is-external=true) that represents this instance.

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

