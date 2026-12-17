---
title: "CmykColor Class"
linktitle: "CmykColor"
articleTitle: "CmykColor"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.CmykColor class. The CMYK color of pixel."
type: docs
weight: 80
url: "/java/com.aspose.cad/cmykcolor/"
keywords: "CmykColor, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CmykColor class

The CMYK color of pixel.

```java
public class CmykColor extends com.aspose.ms.lang.Struct<CmykColor>
```

## Constructors

| Name | Description |
| --- | --- |
| [CmykColor](#constructor)() | Initializes a new instance of the CmykColor class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(CmykColor) |  |
| [equals](#equals)(Object) |  |
| static [fromParams](#fromparams)(int, int, int, int) | Deprecated. use instead CmykColorHelper#fromComponents(int, int, int, int) |
| [getC](#getc)() | Returns the cyan component value of this `com.aspose.cad.Color` structure. |
| [getClass](#getclass)() |  |
| static [getEmpty](#getempty)() | Returns the empty. |
| [getK](#getk)() | Returns the black component value of this `com.aspose.cad.Color` structure. |
| [getM](#getm)() | Returns the magenta component value of this `com.aspose.cad.Color` structure. |
| [getY](#gety)() | Returns the yellow component value of this `com.aspose.cad.Color` structure. |
| [hashCode](#hashcode)() | The get hash code. |
| [isEmpty](#isempty)() | Returns a value indicating whether this `com.aspose.cad.Color` structure is uninitialized. |
| static [isEquals](#isequals)(CmykColor, CmykColor) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [toArgb32](#toargb32)(CmykColor[]) | Deprecated. use instead CmykColorHelper#toArgb32(int[]) |
| static [toCmyk](#tocmyk)(int[]) | Deprecated. use instead CmykColorHelper#toCmyk(int[]) |
| static [toCmyk](#tocmyk_1)(int) | Deprecated. use instead CmykColorHelper#toCmyk(int) |
| static [toColor](#tocolor)(CmykColor[]) | Deprecated. use instead CmykColorHelper#toArgb(int[]) |
| static [toColor](#tocolor_1)(CmykColor) | Deprecated. use instead CmykColorHelper#toArgb(int) |
| static [toColorIcc](#tocoloricc)(CmykColor[]) | Deprecated. use instead CmykColorHelper#toArgbIcc(int[]) |
| static [toColorIcc](#tocoloricc_1)(CmykColor) | Deprecated. use instead CmykColorHelper#toArgbIcc(int)} |
| static [toColorIcc](#tocoloricc_2)(CmykColor[], InputStream, InputStream) | Deprecated. use instead CmykColorHelper#toArgbIcc(int[], InputStream, InputStream) |
| static [toColorIcc](#tocoloricc_3)(CmykColor, InputStream, InputStream) | Deprecated. use instead CmykColorHelper#toArgbIcc(int, InputStream, InputStream) |
| [toString](#tostring)() |  |
| [toValue](#tovalue)() | The to value. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CmykColor() {#constructor}

Initializes a new instance of the CmykColor class.

### Clone() {#clone}

```java
public CmykColor Clone()
```

**Returns:** [CmykColor](../../../com.aspose.cad/cmykcolor/)

### CloneTo(CmykColor) {#cloneto}

```java
public void CloneTo(CmykColor that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | CmykColor |  |

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### fromParams(int, int, int, int) {#fromparams}

Deprecated. use instead CmykColorHelper#fromComponents(int, int, int, int)

```java
public static CmykColor fromParams(int cyan, int magenta, int yellow, int black)
```

| Parameter | Type | Description |
| --- | --- | --- |
| cyan | int | The cyan component. Valid values are 0 through 255. |
| magenta | int | The magenta component. Valid values are 0 through 255. |
| yellow | int | The yellow component. Valid values are 0 through 255. |
| black | int | The black component. Valid values are 0 through 255. |

**Returns:** The `CmykColor`.

Creates a `CmykColor` structure from a 32-bit cyan, magenta, yellow and black values.
This method is deprecated. Please use more effective CmykColorHelper#fromComponents(int, int, int, int).

### getC() {#getc}

Returns the cyan component value of this `com.aspose.cad.Color` structure.

```java
public byte getC()
```

**Returns:** The cyan component value of this `com.aspose.cad.Color`.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getEmpty() {#getempty}

Returns the empty.

```java
public static CmykColor getEmpty()
```

**Returns:** the empty.

### getK() {#getk}

Returns the black component value of this `com.aspose.cad.Color` structure.

The black component value of this `com.aspose.cad.Color`.

```java
public byte getK()
```

**Returns:** the black component value of this `com.aspose.cad.Color` structure. The black component value of this `com.aspose.cad.Color`.

### getM() {#getm}

Returns the magenta component value of this `com.aspose.cad.Color` structure.

```java
public byte getM()
```

**Returns:** The magenta component value of this `com.aspose.cad.Color`.

### getY() {#gety}

Returns the yellow component value of this `com.aspose.cad.Color` structure.

```java
public byte getY()
```

**Returns:** The yellow component value of this `com.aspose.cad.Color`.

### hashCode() {#hashcode}

The get hash code.

```java
public int hashCode()
```

**Returns:** The `int`.

### isEmpty() {#isempty}

Returns a value indicating whether this `com.aspose.cad.Color` structure is uninitialized.

```java
public boolean isEmpty()
```

**Returns:** This property returns true if this color is uninitialized; otherwise, false.

### isEquals(CmykColor, CmykColor) {#isequals}

```java
public static boolean isEquals(CmykColor obj1, CmykColor obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | CmykColor |  |
| obj2 | CmykColor |  |

**Returns:** boolean

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### toArgb32(CmykColor[]) {#toargb32}

Deprecated. use instead CmykColorHelper#toArgb32(int[])

```java
public static int[] toArgb32(CmykColor[] cmykPixels)
```

| Parameter | Type | Description |
| --- | --- | --- |
| cmykPixels | CmykColor[] | The pixels of CMYKColor type in CMYK format. |

**Returns:** The array of the 32-bit ARGB color.

The conversion from CMYKColor to 32-bit ARGB Color using icc conversion with default profiles.
This method is deprecated. Please use more effective `CmykColorHelper.toArgb32(int[])`.

### toCmyk(int[]) {#tocmyk}

Deprecated. use instead CmykColorHelper#toCmyk(int[])

```java
public static CmykColor[] toCmyk(int[] argbPixels)
```

| Parameter | Type | Description |
| --- | --- | --- |
| argbPixels | int[] | The pixels of 32-bit ARGB format. |

**Returns:** The `Aspose:Imaging:CmykColor[]`.

The conversion from 32-bit ARGB color to CMYKColor.
This method is deprecated. Please use more effective `CmykColorHelper.toCmyk(int[])`.

### toCmyk(int) {#tocmyk_1}

Deprecated. use instead CmykColorHelper#toCmyk(int)

```java
public static CmykColor toCmyk(int argbPixel)
```

| Parameter | Type | Description |
| --- | --- | --- |
| argbPixel | int | The pixel of 32-bit ARGB format. |

**Returns:** The `Aspose:Imaging:CmykColor`.

The conversion from 32-bit ARGB to CMYKColor.
This method is deprecated. Please use more effective `CmykColorHelper.toCmyk(int)`.

### toColor(CmykColor[]) {#tocolor}

Deprecated. use instead CmykColorHelper#toArgb(int[])

```java
public static Color[] toColor(CmykColor[] cmykPixels)
```

| Parameter | Type | Description |
| --- | --- | --- |
| cmykPixels | CmykColor[] | The pixels of CMYKColor type in CMYK format. |

**Returns:** The array of the ARGB colors.

The conversion from CMYKColor to Color using icc conversion with default profiles.
This method is deprecated. Please use more effective `CmykColorHelper.toArgb(int[])`.

### toColor(CmykColor) {#tocolor_1}

Deprecated. use instead CmykColorHelper#toArgb(int)

```java
public static Color toColor(CmykColor cmykPixel)
```

| Parameter | Type | Description |
| --- | --- | --- |
| cmykPixel | CmykColor | The pixels of CMYKColor type in CMYK format. |

**Returns:** The `com.aspose.cad.Color[]`.

The conversion from CMYKColor to Color.
This method is deprecated. Please use more effective `CmykColorHelper.toArgb(int)`.

### toColorIcc(CmykColor[]) {#tocoloricc}

Deprecated. use instead CmykColorHelper#toArgbIcc(int[])

```java
public static Color[] toColorIcc(CmykColor[] cmykPixels)
```

| Parameter | Type | Description |
| --- | --- | --- |
| cmykPixels | CmykColor[] | The pixels of CMYKColor type in CMYK format. |

**Returns:** The `com.aspose.cad.Color[]`.

The conversion from CMYKColor to Color using icc conversion with default profiles.
This method is deprecated. Please use more effective CmykColorHelper#toArgbIcc(int[]).

### toColorIcc(CmykColor) {#tocoloricc_1}

Deprecated. use instead CmykColorHelper#toArgbIcc(int)}

```java
public static Color toColorIcc(CmykColor cmykPixel)
```

| Parameter | Type | Description |
| --- | --- | --- |
| cmykPixel | CmykColor | The pixel of CMYKColor type in CMYK format. |

**Returns:** The `Color`.

The conversion from CMYKColor to Color using icc conversion with default profiles.
This method is deprecated. Please use more effective `CmykColorHelper.toArgbIcc(int)`.

### toColorIcc(CmykColor[], InputStream, InputStream) {#tocoloricc_2}

Deprecated. use instead CmykColorHelper#toArgbIcc(int[], InputStream, InputStream)

```java
public static Color[] toColorIcc(CmykColor[] cmykPixels, InputStream cmykIccStream, InputStream rgbIccStream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| cmykPixels | CmykColor[] | The pixels of CMYKColor type in CMYK format. |
| cmykIccStream | InputStream | The stream containing icc cmyk profile. |
| rgbIccStream | InputStream | The stream containing icc rgb profile. |

**Returns:** The `com.aspose.cad.Color[]`.

The conversion from CMYKColor to Color using icc conversion.
This method is deprecated. Please use more effective `CmykColorHelper.toArgbIcc(int[], InputStream, InputStream)`.

### toColorIcc(CmykColor, InputStream, InputStream) {#tocoloricc_3}

Deprecated. use instead CmykColorHelper#toArgbIcc(int, InputStream, InputStream)

```java
public static Color toColorIcc(CmykColor cmykPixel, InputStream cmykIccStream, InputStream rgbIccStream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| cmykPixel | CmykColor | The pixel of CMYKColor type in CMYK format. |
| cmykIccStream | InputStream | The stream containing icc cmyk profile. |
| rgbIccStream | InputStream | The stream containing icc rgb profile. |

**Returns:** The `Color`.

The conversion from CMYKColor to Color using icc conversion.
This method is deprecated. Please use more effective `CmykColorHelper.toArgbIcc(int, Stream, Stream)`.

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toValue() {#tovalue}

The to value.

```java
public long toValue()
```

**Returns:** The `long`.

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

