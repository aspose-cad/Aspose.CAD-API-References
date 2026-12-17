---
title: "Color Class"
linktitle: "Color"
articleTitle: "Color"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.Color class. The color of the pixel."
type: docs
weight: 110
url: "/java/com.aspose.cad/color/"
keywords: "Color, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Color class

The color of the pixel.

```java
public class Color extends com.aspose.ms.lang.Struct<Color>
```

## Constructors

| Name | Description |
| --- | --- |
| [Color](#constructor)() | Initializes a new instance of the Color class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(Color) |  |
| [equals](#equals)(Object) | Tests whether the specified object is a `com.aspose.cad.Color` structure and is equivalent to this `com.aspose.cad.Color` structure. |
| static [fromArgb](#fromargb)(int) | Creates a `com.aspose.cad.Color` structure from a 32-bit ARGB value. |
| static [fromArgb](#fromargb_1)(int, int, int, int) | Creates a `com.aspose.cad.Color` structure from the four ARGB component (alpha, red, green, and blue) values. Although this method allows a 32-bit value to be passed for each component, the value of each component is limited to 8 bits. |
| static [fromArgb](#fromargb_2)(byte, byte, byte, byte) | Creates a `com.aspose.cad.Color` structure from the four ARGB component (alpha, red, green, and blue) values. Although this method allows a 32-bit value to be passed for each component, the value of each component is limited to 8 bits. |
| static [fromArgb](#fromargb_3)(int, Color) | Creates a `com.aspose.cad.Color` structure from the specified `com.aspose.cad.Color` structure, but with the new specified alpha value. Although this method allows a 32-bit value to be passed for the alpha value, the value is limited to 8 bits. |
| static [fromArgb](#fromargb_4)(int, int, int) | Creates a `com.aspose.cad.Color` structure from the specified 8-bit color values (red, green, and blue). The alpha value is implicitly 255 (fully opaque). Although this method allows a 32-bit value to be passed for each color component, the value of each component is limited to 8 bits. |
| static [fromArgb](#fromargb_5)(byte, byte, byte) | Creates a `com.aspose.cad.Color` structure from the specified 8-bit color values (red, green, and blue). The alpha value is implicitly 255 (fully opaque). Although this method allows a 32-bit value to be passed for each color component, the value of each component is limited to 8 bits. |
| static [fromKnownColor](#fromknowncolor)(int) | Creates a `com.aspose.cad.Color` structure from the specified predefined color. |
| static [fromName](#fromname)(String) | Creates a `com.aspose.cad.Color` structure from the specified name of a predefined color. |
| [getA](#geta)() | Returns the alpha component value of this `com.aspose.cad.Color` structure. |
| static [getAliceBlue](#getaliceblue)() | Returns a system-defined color. |
| static [getAntiqueWhite](#getantiquewhite)() | Returns a system-defined color. |
| static [getAqua](#getaqua)() | Returns a system-defined color. |
| static [getAquamarine](#getaquamarine)() | Returns a system-defined color. |
| static [getAzure](#getazure)() | Returns a system-defined color. |
| [getB](#getb)() | Returns the blue component value of this `com.aspose.cad.Color` structure. |
| static [getBeige](#getbeige)() | Returns a system-defined color. |
| static [getBisque](#getbisque)() | Returns a system-defined color. |
| static [getBlack](#getblack)() | Returns a system-defined color. |
| static [getBlanchedAlmond](#getblanchedalmond)() | Returns a system-defined color. |
| static [getBlue](#getblue)() | Returns a system-defined color. |
| static [getBlueViolet](#getblueviolet)() | Returns a system-defined color. |
| [getBrightness](#getbrightness)() | Returns the hue-saturation-brightness (HSB) brightness value for this `com.aspose.cad.Color` structure. |
| static [getBrown](#getbrown)() | Returns a system-defined color. |
| static [getBurlyWood](#getburlywood)() | Returns a system-defined color. |
| static [getCadetBlue](#getcadetblue)() | Returns a system-defined color. |
| static [getChartreuse](#getchartreuse)() | Returns a system-defined color. |
| static [getChocolate](#getchocolate)() | Returns a system-defined color. |
| [getClass](#getclass)() |  |
| static [getCoral](#getcoral)() | Returns a system-defined color. |
| static [getCornflowerBlue](#getcornflowerblue)() | Returns a system-defined color. |
| static [getCornsilk](#getcornsilk)() | Returns a system-defined color. |
| static [getCrimson](#getcrimson)() | Returns a system-defined color. |
| static [getCyan](#getcyan)() | Returns a system-defined color. |
| static [getDarkBlue](#getdarkblue)() | Returns a system-defined color. |
| static [getDarkCyan](#getdarkcyan)() | Returns a system-defined color. |
| static [getDarkGoldenrod](#getdarkgoldenrod)() | Returns a system-defined color. |
| static [getDarkGray](#getdarkgray)() | Returns a system-defined color. |
| static [getDarkGreen](#getdarkgreen)() | Returns a system-defined color. |
| static [getDarkKhaki](#getdarkkhaki)() | Returns a system-defined color. |
| static [getDarkMagenta](#getdarkmagenta)() | Returns a system-defined color. |
| static [getDarkOliveGreen](#getdarkolivegreen)() | Returns a system-defined color. |
| static [getDarkOrange](#getdarkorange)() | Returns a system-defined color. |
| static [getDarkOrchid](#getdarkorchid)() | Returns a system-defined color. |
| static [getDarkRed](#getdarkred)() | Returns a system-defined color. |
| static [getDarkSalmon](#getdarksalmon)() | Returns a system-defined color. |
| static [getDarkSeaGreen](#getdarkseagreen)() | Returns a system-defined color. |
| static [getDarkSlateBlue](#getdarkslateblue)() | Returns a system-defined color. |
| static [getDarkSlateGray](#getdarkslategray)() | Returns a system-defined color. |
| static [getDarkTurquoise](#getdarkturquoise)() | Returns a system-defined color. |
| static [getDarkViolet](#getdarkviolet)() | Returns a system-defined color. |
| static [getDeepPink](#getdeeppink)() | Returns a system-defined color. |
| static [getDeepSkyBlue](#getdeepskyblue)() | Returns a system-defined color. |
| static [getDimGray](#getdimgray)() | Returns a system-defined color. |
| static [getDodgerBlue](#getdodgerblue)() | Returns a system-defined color. |
| static [getEmpty](#getempty)() | Returns an empty `Color`. |
| static [getFirebrick](#getfirebrick)() | Returns a system-defined color. |
| static [getFloralWhite](#getfloralwhite)() | Returns a system-defined color. |
| static [getForestGreen](#getforestgreen)() | Returns a system-defined color. |
| static [getFuchsia](#getfuchsia)() | Returns a system-defined color. |
| [getG](#getg)() | Returns the green component value of this `com.aspose.cad.Color` structure. |
| static [getGainsboro](#getgainsboro)() | Returns a system-defined color. |
| static [getGhostWhite](#getghostwhite)() | Returns a system-defined color. |
| static [getGold](#getgold)() | Returns a system-defined color. |
| static [getGoldenrod](#getgoldenrod)() | Returns a system-defined color. |
| static [getGray](#getgray)() | Returns a system-defined color. |
| static [getGreen](#getgreen)() | Returns a system-defined color. |
| static [getGreenYellow](#getgreenyellow)() | Returns a system-defined color. |
| static [getHoneydew](#gethoneydew)() | Returns a system-defined color. |
| static [getHotPink](#gethotpink)() | Returns a system-defined color. |
| [getHue](#gethue)() | Returns the hue-saturation-brightness (HSB) hue value, in degrees, for this `com.aspose.cad.Color` structure. |
| static [getIndianRed](#getindianred)() | Returns a system-defined color. |
| static [getIndigo](#getindigo)() | Returns a system-defined color. |
| static [getIvory](#getivory)() | Returns a system-defined color. |
| static [getKhaki](#getkhaki)() | Returns a system-defined color. |
| static [getLavender](#getlavender)() | Returns a system-defined color. |
| static [getLavenderBlush](#getlavenderblush)() | Returns a system-defined color. |
| static [getLawnGreen](#getlawngreen)() | Returns a system-defined color. |
| static [getLemonChiffon](#getlemonchiffon)() | Returns a system-defined color. |
| static [getLightBlue](#getlightblue)() | Returns a system-defined color. |
| static [getLightCoral](#getlightcoral)() | Returns a system-defined color. |
| static [getLightCyan](#getlightcyan)() | Returns a system-defined color. |
| static [getLightGoldenrodYellow](#getlightgoldenrodyellow)() | Returns a system-defined color. |
| static [getLightGray](#getlightgray)() | Returns a system-defined color. |
| static [getLightGreen](#getlightgreen)() | Returns a system-defined color. |
| static [getLightPink](#getlightpink)() | Returns a system-defined color. |
| static [getLightSalmon](#getlightsalmon)() | Returns a system-defined color. |
| static [getLightSeaGreen](#getlightseagreen)() | Returns a system-defined color. |
| static [getLightSkyBlue](#getlightskyblue)() | Returns a system-defined color. |
| static [getLightSlateGray](#getlightslategray)() | Returns a system-defined color. |
| static [getLightSteelBlue](#getlightsteelblue)() | Returns a system-defined color. |
| static [getLightYellow](#getlightyellow)() | Returns a system-defined color. |
| static [getLime](#getlime)() | Returns a system-defined color. |
| static [getLimeGreen](#getlimegreen)() | Returns a system-defined color. |
| static [getLinen](#getlinen)() | Returns a system-defined color. |
| static [getMagenta](#getmagenta)() | Returns a system-defined color. |
| static [getMaroon](#getmaroon)() | Returns a system-defined color. |
| static [getMediumAquamarine](#getmediumaquamarine)() | Returns a system-defined color. |
| static [getMediumBlue](#getmediumblue)() | Returns a system-defined color. |
| static [getMediumOrchid](#getmediumorchid)() | Returns a system-defined color. |
| static [getMediumPurple](#getmediumpurple)() | Returns a system-defined color. |
| static [getMediumSeaGreen](#getmediumseagreen)() | Returns a system-defined color. |
| static [getMediumSlateBlue](#getmediumslateblue)() | Returns a system-defined color. |
| static [getMediumSpringGreen](#getmediumspringgreen)() | Returns a system-defined color. |
| static [getMediumTurquoise](#getmediumturquoise)() | Returns a system-defined color. |
| static [getMediumVioletRed](#getmediumvioletred)() | Returns a system-defined color. |
| static [getMidnightBlue](#getmidnightblue)() | Returns a system-defined color. |
| static [getMintCream](#getmintcream)() | Returns a system-defined color. |
| static [getMistyRose](#getmistyrose)() | Returns a system-defined color. |
| static [getMoccasin](#getmoccasin)() | Returns a system-defined color. |
| [getName](#getname)() | Returns the name of this `com.aspose.cad.Color`. |
| static [getNavajoWhite](#getnavajowhite)() | Returns a system-defined color. |
| static [getNavy](#getnavy)() | Returns a system-defined color. |
| static [getOldLace](#getoldlace)() | Returns a system-defined color. |
| static [getOlive](#getolive)() | Returns a system-defined color. |
| static [getOliveDrab](#getolivedrab)() | Returns a system-defined color. |
| static [getOrange](#getorange)() | Returns a system-defined color. |
| static [getOrangeRed](#getorangered)() | Returns a system-defined color. |
| static [getOrchid](#getorchid)() | Returns a system-defined color. |
| static [getPaleGoldenrod](#getpalegoldenrod)() | Returns a system-defined color. |
| static [getPaleGreen](#getpalegreen)() | Returns a system-defined color. |
| static [getPaleTurquoise](#getpaleturquoise)() | Returns a system-defined color. |
| static [getPaleVioletRed](#getpalevioletred)() | Returns a system-defined color. |
| static [getPapayaWhip](#getpapayawhip)() | Returns a system-defined color. |
| static [getPeachPuff](#getpeachpuff)() | Returns a system-defined color. |
| static [getPeru](#getperu)() | Returns a system-defined color. |
| static [getPink](#getpink)() | Returns a system-defined color. |
| static [getPlum](#getplum)() | Returns a system-defined color. |
| static [getPowderBlue](#getpowderblue)() | Returns a system-defined color. |
| static [getPurple](#getpurple)() | Returns a system-defined color. |
| [getR](#getr)() | Returns the red component value of this `com.aspose.cad.Color` structure. |
| static [getRed](#getred)() | Returns a system-defined color. |
| static [getRosyBrown](#getrosybrown)() | Returns a system-defined color. |
| static [getRoyalBlue](#getroyalblue)() | Returns a system-defined color. |
| static [getSaddleBrown](#getsaddlebrown)() | Returns a system-defined color. |
| static [getSalmon](#getsalmon)() | Returns a system-defined color. |
| static [getSandyBrown](#getsandybrown)() | Returns a system-defined color. |
| [getSaturation](#getsaturation)() | Returns the hue-saturation-brightness (HSB) saturation value for this `com.aspose.cad.Color` structure. |
| static [getSeaGreen](#getseagreen)() | Returns a system-defined color. |
| static [getSeaShell](#getseashell)() | Returns a system-defined color. |
| static [getSienna](#getsienna)() | Returns a system-defined color. |
| static [getSilver](#getsilver)() | Returns a system-defined color. |
| static [getSkyBlue](#getskyblue)() | Returns a system-defined color. |
| static [getSlateBlue](#getslateblue)() | Returns a system-defined color. |
| static [getSlateGray](#getslategray)() | Returns a system-defined color. |
| static [getSnow](#getsnow)() | Returns a system-defined color. |
| static [getSpringGreen](#getspringgreen)() | Returns a system-defined color. |
| static [getSteelBlue](#getsteelblue)() | Returns a system-defined color. |
| static [getTan](#gettan)() | Returns a system-defined color. |
| static [getTeal](#getteal)() | Returns a system-defined color. |
| static [getThistle](#getthistle)() | Returns a system-defined color. |
| static [getTomato](#gettomato)() | Returns a system-defined color. |
| static [getTransparent](#gettransparent)() | Returns a system-defined color. |
| static [getTurquoise](#getturquoise)() | Returns a system-defined color. |
| static [getViolet](#getviolet)() | Returns a system-defined color. |
| static [getWheat](#getwheat)() | Returns a system-defined color. |
| static [getWhite](#getwhite)() | Returns a system-defined color. |
| static [getWhiteSmoke](#getwhitesmoke)() | Returns a system-defined color. |
| static [getYellow](#getyellow)() | Returns a system-defined color. |
| static [getYellowGreen](#getyellowgreen)() | Returns a system-defined color. |
| [hashCode](#hashcode)() | Returns a hash code for this `com.aspose.cad.Color` structure. |
| [isEmpty](#isempty)() | Returns a value indicating whether this `com.aspose.cad.Color` structure is uninitialized. |
| static [isEquals](#isequals)(Color, Color) |  |
| [isKnownColor](#isknowncolor)() | Returns a value indicating whether this `com.aspose.cad.Color` structure is a predefined color. Predefined colors are represented by the elements of the `com.aspose.cad.KnownColor` enumeration. |
| [isNamedColor](#isnamedcolor)() | Returns a value indicating whether this `com.aspose.cad.Color` structure is a named color or a member of the `com.aspose.cad.KnownColor` enumeration. |
| static [makeArgb](#makeargb)(byte, byte, byte, byte) | Makes the ARGB value. |
| static [makeArgb](#makeargb_1)(int, int, int, int) | Makes the ARGB value. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](#op_equality)(Color, Color) | Tests whether two specified `com.aspose.cad.Color` structures are equivalent. |
| static [op_Inequality](#op_inequality)(Color, Color) | Tests whether two specified `com.aspose.cad.Color` structures are different. |
| [toArgb](#toargb)() | Gets the 32-bit ARGB value of this `com.aspose.cad.Color` structure. |
| static [toCmyk](#tocmyk)(Color[]) | Deprecated. use instead CmykColorHelper#toCmyk(Color[]) |
| static [toCmyk](#tocmyk_1)(Color) | Deprecated. use instead CmykColorHelper#toCmyk(Color) |
| static [toCmykIcc](#tocmykicc)(Color) | Deprecated. use instead CmykColorHelper#toCmykIcc(Color) |
| static [toCmykIcc](#tocmykicc_1)(Color[]) | Deprecated. use instead CmykColorHelper#toCmykIcc(Color[]) |
| static [toCmykIcc](#tocmykicc_2)(Color[], InputStream, InputStream) | Deprecated. use instead CmykColorHelper.toCmykIcc(Color[], InputStream, InputStream) |
| static [toCmykIcc](#tocmykicc_3)(Color, InputStream, InputStream) | Deprecated. use instead CmykColorHelper.toCmykIcc(Color, InputStream, InputStream) |
| [toKnownColor](#toknowncolor)() | Gets the `com.aspose.cad.KnownColor` value of this `com.aspose.cad.Color` structure. |
| [toString](#tostring)() | Converts this `com.aspose.cad.Color` structure to a human-readable string. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Color() {#constructor}

Initializes a new instance of the Color class.

### Clone() {#clone}

```java
public Color Clone()
```

**Returns:** [Color](../../../com.aspose.cad/color/)

### CloneTo(Color) {#cloneto}

```java
public void CloneTo(Color that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | Color |  |

### equals(Object) {#equals}

Tests whether the specified object is a `com.aspose.cad.Color` structure and is equivalent to this `com.aspose.cad.Color` structure.

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object | The object to test. |

**Returns:** `true` if `obj` is a `com.aspose.cad.Color` structure equivalent to this `com.aspose.cad.Color` structure; otherwise, false.

### fromArgb(int) {#fromargb}

Creates a `com.aspose.cad.Color` structure from a 32-bit ARGB value.

```java
public static Color fromArgb(int argb)
```

| Parameter | Type | Description |
| --- | --- | --- |
| argb | int | A value specifying the 32-bit ARGB value. |

**Returns:** The `com.aspose.cad.Color` structure that this method creates.

### fromArgb(int, int, int, int) {#fromargb_1}

Creates a `com.aspose.cad.Color` structure from the four ARGB component (alpha, red, green, and blue) values. Although this method allows a 32-bit value to be passed for each component, the value of each component is limited to 8 bits.

```java
public static Color fromArgb(int alpha, int red, int green, int blue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| alpha | int | The alpha component. Valid values are 0 through 255. |
| red | int | The red component. Valid values are 0 through 255. |
| green | int | The green component. Valid values are 0 through 255. |
| blue | int | The blue component. Valid values are 0 through 255. |

**Returns:** The `com.aspose.cad.Color` that this method creates.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | `alpha`, `red`, `green`, or `blue` is less than 0 or greater than 255. |

### fromArgb(byte, byte, byte, byte) {#fromargb_2}

Creates a `com.aspose.cad.Color` structure from the four ARGB component (alpha, red, green, and blue) values. Although this method allows a 32-bit value to be passed for each component, the value of each component is limited to 8 bits.

```java
public static Color fromArgb(byte alpha, byte red, byte green, byte blue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| alpha | byte | The alpha component. Valid values are 0 through 255. |
| red | byte | The red component. Valid values are 0 through 255. |
| green | byte | The green component. Valid values are 0 through 255. |
| blue | byte | The blue component. Valid values are 0 through 255. |

**Returns:** The `com.aspose.cad.Color` that this method creates.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | `alpha`, `red`, `green`, or `blue` is less than 0 or greater than 255. |

### fromArgb(int, Color) {#fromargb_3}

Creates a `com.aspose.cad.Color` structure from the specified `com.aspose.cad.Color` structure, but with the new specified alpha value. Although this method allows a 32-bit value to be passed for the alpha value, the value is limited to 8 bits.

```java
public static Color fromArgb(int alpha, Color baseColor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| alpha | int | The alpha value for the new `com.aspose.cad.Color`. Valid values are 0 through 255. |
| baseColor | Color | The `com.aspose.cad.Color` from which to create the new `com.aspose.cad.Color`. |

**Returns:** The `com.aspose.cad.Color` that this method creates.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | `alpha` is less than 0 or greater than 255. |

### fromArgb(int, int, int) {#fromargb_4}

Creates a `com.aspose.cad.Color` structure from the specified 8-bit color values (red, green, and blue). The alpha value is implicitly 255 (fully opaque). Although this method allows a 32-bit value to be passed for each color component, the value of each component is limited to 8 bits.

```java
public static Color fromArgb(int red, int green, int blue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| red | int | The red component value for the new `com.aspose.cad.Color`. Valid values are 0 through 255. |
| green | int | The green component value for the new `com.aspose.cad.Color`. Valid values are 0 through 255. |
| blue | int | The blue component value for the new `com.aspose.cad.Color`. Valid values are 0 through 255. |

**Returns:** The `com.aspose.cad.Color` that this method creates.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | `red`, `green`, or `blue` is less than 0 or greater than 255. |

### fromArgb(byte, byte, byte) {#fromargb_5}

Creates a `com.aspose.cad.Color` structure from the specified 8-bit color values (red, green, and blue). The alpha value is implicitly 255 (fully opaque). Although this method allows a 32-bit value to be passed for each color component, the value of each component is limited to 8 bits.

```java
public static Color fromArgb(byte red, byte green, byte blue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| red | byte | The red component value for the new `com.aspose.cad.Color`. Valid values are 0 through 255. |
| green | byte | The green component value for the new `com.aspose.cad.Color`. Valid values are 0 through 255. |
| blue | byte | The blue component value for the new `com.aspose.cad.Color`. Valid values are 0 through 255. |

**Returns:** The `com.aspose.cad.Color` that this method creates.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | `red`, `green`, or `blue` is less than 0 or greater than 255. |

### fromKnownColor(int) {#fromknowncolor}

Creates a `com.aspose.cad.Color` structure from the specified predefined color.

```java
public static Color fromKnownColor(int color)
```

| Parameter | Type | Description |
| --- | --- | --- |
| color | int | An element of the `com.aspose.cad.KnownColor` enumeration. |

**Returns:** The `com.aspose.cad.Color` that this method creates.

### fromName(String) {#fromname}

Creates a `com.aspose.cad.Color` structure from the specified name of a predefined color.

```java
public static Color fromName(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | A string that is the name of a predefined color. Valid names are the same as the names of the elements of the `com.aspose.cad.KnownColor` enumeration. |

**Returns:** The `com.aspose.cad.Color` that this method creates.

### getA() {#geta}

Returns the alpha component value of this `com.aspose.cad.Color` structure.

```java
public byte getA()
```

**Returns:** The alpha component value of this `com.aspose.cad.Color`.

### getAliceBlue() {#getaliceblue}

Returns a system-defined color.

```java
public static Color getAliceBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getAntiqueWhite() {#getantiquewhite}

Returns a system-defined color.

```java
public static Color getAntiqueWhite()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getAqua() {#getaqua}

Returns a system-defined color.

```java
public static Color getAqua()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getAquamarine() {#getaquamarine}

Returns a system-defined color.

```java
public static Color getAquamarine()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getAzure() {#getazure}

Returns a system-defined color.

```java
public static Color getAzure()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getB() {#getb}

Returns the blue component value of this `com.aspose.cad.Color` structure.

```java
public byte getB()
```

**Returns:** The blue component value of this `com.aspose.cad.Color`.

### getBeige() {#getbeige}

Returns a system-defined color.

```java
public static Color getBeige()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getBisque() {#getbisque}

Returns a system-defined color.

```java
public static Color getBisque()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getBlack() {#getblack}

Returns a system-defined color.

```java
public static Color getBlack()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getBlanchedAlmond() {#getblanchedalmond}

Returns a system-defined color.

```java
public static Color getBlanchedAlmond()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getBlue() {#getblue}

Returns a system-defined color.

```java
public static Color getBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getBlueViolet() {#getblueviolet}

Returns a system-defined color.

```java
public static Color getBlueViolet()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getBrightness() {#getbrightness}

Returns the hue-saturation-brightness (HSB) brightness value for this `com.aspose.cad.Color` structure.

```java
public float getBrightness()
```

**Returns:** The brightness of this `com.aspose.cad.Color`. The brightness ranges from 0.0 through 1.0, where 0.0 represents black and 1.0 represents white.

### getBrown() {#getbrown}

Returns a system-defined color.

```java
public static Color getBrown()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getBurlyWood() {#getburlywood}

Returns a system-defined color.

```java
public static Color getBurlyWood()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getCadetBlue() {#getcadetblue}

Returns a system-defined color.

```java
public static Color getCadetBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getChartreuse() {#getchartreuse}

Returns a system-defined color.

```java
public static Color getChartreuse()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getChocolate() {#getchocolate}

Returns a system-defined color.

```java
public static Color getChocolate()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCoral() {#getcoral}

Returns a system-defined color.

```java
public static Color getCoral()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getCornflowerBlue() {#getcornflowerblue}

Returns a system-defined color.

```java
public static Color getCornflowerBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getCornsilk() {#getcornsilk}

Returns a system-defined color.

```java
public static Color getCornsilk()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getCrimson() {#getcrimson}

Returns a system-defined color.

```java
public static Color getCrimson()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getCyan() {#getcyan}

Returns a system-defined color.

```java
public static Color getCyan()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkBlue() {#getdarkblue}

Returns a system-defined color.

```java
public static Color getDarkBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkCyan() {#getdarkcyan}

Returns a system-defined color.

```java
public static Color getDarkCyan()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkGoldenrod() {#getdarkgoldenrod}

Returns a system-defined color.

```java
public static Color getDarkGoldenrod()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkGray() {#getdarkgray}

Returns a system-defined color.

```java
public static Color getDarkGray()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkGreen() {#getdarkgreen}

Returns a system-defined color.

```java
public static Color getDarkGreen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkKhaki() {#getdarkkhaki}

Returns a system-defined color.

```java
public static Color getDarkKhaki()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkMagenta() {#getdarkmagenta}

Returns a system-defined color.

```java
public static Color getDarkMagenta()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkOliveGreen() {#getdarkolivegreen}

Returns a system-defined color.

```java
public static Color getDarkOliveGreen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkOrange() {#getdarkorange}

Returns a system-defined color.

```java
public static Color getDarkOrange()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkOrchid() {#getdarkorchid}

Returns a system-defined color.

```java
public static Color getDarkOrchid()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkRed() {#getdarkred}

Returns a system-defined color.

```java
public static Color getDarkRed()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkSalmon() {#getdarksalmon}

Returns a system-defined color.

```java
public static Color getDarkSalmon()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkSeaGreen() {#getdarkseagreen}

Returns a system-defined color.

```java
public static Color getDarkSeaGreen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkSlateBlue() {#getdarkslateblue}

Returns a system-defined color.

```java
public static Color getDarkSlateBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkSlateGray() {#getdarkslategray}

Returns a system-defined color.

```java
public static Color getDarkSlateGray()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkTurquoise() {#getdarkturquoise}

Returns a system-defined color.

```java
public static Color getDarkTurquoise()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDarkViolet() {#getdarkviolet}

Returns a system-defined color.

```java
public static Color getDarkViolet()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDeepPink() {#getdeeppink}

Returns a system-defined color.

```java
public static Color getDeepPink()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDeepSkyBlue() {#getdeepskyblue}

Returns a system-defined color.

```java
public static Color getDeepSkyBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDimGray() {#getdimgray}

Returns a system-defined color.

```java
public static Color getDimGray()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getDodgerBlue() {#getdodgerblue}

Returns a system-defined color.

```java
public static Color getDodgerBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getEmpty() {#getempty}

Returns an empty `Color`.

```java
public static Color getEmpty()
```

**Returns:** The empty `Color`.

### getFirebrick() {#getfirebrick}

Returns a system-defined color.

```java
public static Color getFirebrick()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getFloralWhite() {#getfloralwhite}

Returns a system-defined color.

```java
public static Color getFloralWhite()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getForestGreen() {#getforestgreen}

Returns a system-defined color.

```java
public static Color getForestGreen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getFuchsia() {#getfuchsia}

Returns a system-defined color.

```java
public static Color getFuchsia()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getG() {#getg}

Returns the green component value of this `com.aspose.cad.Color` structure.

```java
public byte getG()
```

**Returns:** The green component value of this `com.aspose.cad.Color`.

### getGainsboro() {#getgainsboro}

Returns a system-defined color.

```java
public static Color getGainsboro()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getGhostWhite() {#getghostwhite}

Returns a system-defined color.

```java
public static Color getGhostWhite()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getGold() {#getgold}

Returns a system-defined color.

```java
public static Color getGold()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getGoldenrod() {#getgoldenrod}

Returns a system-defined color.

```java
public static Color getGoldenrod()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getGray() {#getgray}

Returns a system-defined color.

```java
public static Color getGray()
```

**Returns:** A `com.aspose.cad.Color` structure representing a system-defined color.

### getGreen() {#getgreen}

Returns a system-defined color.

```java
public static Color getGreen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getGreenYellow() {#getgreenyellow}

Returns a system-defined color.

```java
public static Color getGreenYellow()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getHoneydew() {#gethoneydew}

Returns a system-defined color.

```java
public static Color getHoneydew()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getHotPink() {#gethotpink}

Returns a system-defined color.

```java
public static Color getHotPink()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getHue() {#gethue}

Returns the hue-saturation-brightness (HSB) hue value, in degrees, for this `com.aspose.cad.Color` structure.

```java
public float getHue()
```

**Returns:** The hue, in degrees, of this `com.aspose.cad.Color`. The hue is measured in degrees, ranging from 0.0 through 360.0, in HSB color space.

### getIndianRed() {#getindianred}

Returns a system-defined color.

```java
public static Color getIndianRed()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getIndigo() {#getindigo}

Returns a system-defined color.

```java
public static Color getIndigo()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getIvory() {#getivory}

Returns a system-defined color.

```java
public static Color getIvory()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getKhaki() {#getkhaki}

Returns a system-defined color.

```java
public static Color getKhaki()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLavender() {#getlavender}

Returns a system-defined color.

```java
public static Color getLavender()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLavenderBlush() {#getlavenderblush}

Returns a system-defined color.

```java
public static Color getLavenderBlush()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLawnGreen() {#getlawngreen}

Returns a system-defined color.

```java
public static Color getLawnGreen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLemonChiffon() {#getlemonchiffon}

Returns a system-defined color.

```java
public static Color getLemonChiffon()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLightBlue() {#getlightblue}

Returns a system-defined color.

```java
public static Color getLightBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLightCoral() {#getlightcoral}

Returns a system-defined color.

```java
public static Color getLightCoral()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLightCyan() {#getlightcyan}

Returns a system-defined color.

```java
public static Color getLightCyan()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLightGoldenrodYellow() {#getlightgoldenrodyellow}

Returns a system-defined color.

```java
public static Color getLightGoldenrodYellow()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLightGray() {#getlightgray}

Returns a system-defined color.

```java
public static Color getLightGray()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLightGreen() {#getlightgreen}

Returns a system-defined color.

```java
public static Color getLightGreen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLightPink() {#getlightpink}

Returns a system-defined color.

```java
public static Color getLightPink()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLightSalmon() {#getlightsalmon}

Returns a system-defined color.

```java
public static Color getLightSalmon()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLightSeaGreen() {#getlightseagreen}

Returns a system-defined color.

```java
public static Color getLightSeaGreen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLightSkyBlue() {#getlightskyblue}

Returns a system-defined color.

```java
public static Color getLightSkyBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLightSlateGray() {#getlightslategray}

Returns a system-defined color.

```java
public static Color getLightSlateGray()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLightSteelBlue() {#getlightsteelblue}

Returns a system-defined color.

```java
public static Color getLightSteelBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLightYellow() {#getlightyellow}

Returns a system-defined color.

```java
public static Color getLightYellow()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLime() {#getlime}

Returns a system-defined color.

```java
public static Color getLime()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLimeGreen() {#getlimegreen}

Returns a system-defined color.

```java
public static Color getLimeGreen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getLinen() {#getlinen}

Returns a system-defined color.

```java
public static Color getLinen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getMagenta() {#getmagenta}

Returns a system-defined color.

```java
public static Color getMagenta()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getMaroon() {#getmaroon}

Returns a system-defined color.

```java
public static Color getMaroon()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getMediumAquamarine() {#getmediumaquamarine}

Returns a system-defined color.

```java
public static Color getMediumAquamarine()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getMediumBlue() {#getmediumblue}

Returns a system-defined color.

```java
public static Color getMediumBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getMediumOrchid() {#getmediumorchid}

Returns a system-defined color.

```java
public static Color getMediumOrchid()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getMediumPurple() {#getmediumpurple}

Returns a system-defined color.

```java
public static Color getMediumPurple()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getMediumSeaGreen() {#getmediumseagreen}

Returns a system-defined color.

```java
public static Color getMediumSeaGreen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getMediumSlateBlue() {#getmediumslateblue}

Returns a system-defined color.

```java
public static Color getMediumSlateBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getMediumSpringGreen() {#getmediumspringgreen}

Returns a system-defined color.

```java
public static Color getMediumSpringGreen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getMediumTurquoise() {#getmediumturquoise}

Returns a system-defined color.

```java
public static Color getMediumTurquoise()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getMediumVioletRed() {#getmediumvioletred}

Returns a system-defined color.

```java
public static Color getMediumVioletRed()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getMidnightBlue() {#getmidnightblue}

Returns a system-defined color.

```java
public static Color getMidnightBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getMintCream() {#getmintcream}

Returns a system-defined color.

```java
public static Color getMintCream()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getMistyRose() {#getmistyrose}

Returns a system-defined color.

```java
public static Color getMistyRose()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getMoccasin() {#getmoccasin}

Returns a system-defined color.

```java
public static Color getMoccasin()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getName() {#getname}

Returns the name of this `com.aspose.cad.Color`.

```java
public String getName()
```

**Returns:** The name of this `com.aspose.cad.Color`.

### getNavajoWhite() {#getnavajowhite}

Returns a system-defined color.

```java
public static Color getNavajoWhite()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getNavy() {#getnavy}

Returns a system-defined color.

```java
public static Color getNavy()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getOldLace() {#getoldlace}

Returns a system-defined color.

```java
public static Color getOldLace()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getOlive() {#getolive}

Returns a system-defined color.

```java
public static Color getOlive()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getOliveDrab() {#getolivedrab}

Returns a system-defined color.

```java
public static Color getOliveDrab()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getOrange() {#getorange}

Returns a system-defined color.

```java
public static Color getOrange()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getOrangeRed() {#getorangered}

Returns a system-defined color.

```java
public static Color getOrangeRed()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getOrchid() {#getorchid}

Returns a system-defined color.

```java
public static Color getOrchid()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getPaleGoldenrod() {#getpalegoldenrod}

Returns a system-defined color.

```java
public static Color getPaleGoldenrod()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getPaleGreen() {#getpalegreen}

Returns a system-defined color.

```java
public static Color getPaleGreen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getPaleTurquoise() {#getpaleturquoise}

Returns a system-defined color.

```java
public static Color getPaleTurquoise()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getPaleVioletRed() {#getpalevioletred}

Returns a system-defined color.

```java
public static Color getPaleVioletRed()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getPapayaWhip() {#getpapayawhip}

Returns a system-defined color.

```java
public static Color getPapayaWhip()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getPeachPuff() {#getpeachpuff}

Returns a system-defined color.

```java
public static Color getPeachPuff()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getPeru() {#getperu}

Returns a system-defined color.

```java
public static Color getPeru()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getPink() {#getpink}

Returns a system-defined color.

```java
public static Color getPink()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getPlum() {#getplum}

Returns a system-defined color.

```java
public static Color getPlum()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getPowderBlue() {#getpowderblue}

Returns a system-defined color.

```java
public static Color getPowderBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getPurple() {#getpurple}

Returns a system-defined color.

```java
public static Color getPurple()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getR() {#getr}

Returns the red component value of this `com.aspose.cad.Color` structure.

```java
public byte getR()
```

**Returns:** The red component value of this `com.aspose.cad.Color`.

### getRed() {#getred}

Returns a system-defined color.

```java
public static Color getRed()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getRosyBrown() {#getrosybrown}

Returns a system-defined color.

```java
public static Color getRosyBrown()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getRoyalBlue() {#getroyalblue}

Returns a system-defined color.

```java
public static Color getRoyalBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getSaddleBrown() {#getsaddlebrown}

Returns a system-defined color.

```java
public static Color getSaddleBrown()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getSalmon() {#getsalmon}

Returns a system-defined color.

```java
public static Color getSalmon()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getSandyBrown() {#getsandybrown}

Returns a system-defined color.

```java
public static Color getSandyBrown()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getSaturation() {#getsaturation}

Returns the hue-saturation-brightness (HSB) saturation value for this `com.aspose.cad.Color` structure.

```java
public float getSaturation()
```

**Returns:** The saturation of this `com.aspose.cad.Color`. The saturation ranges from 0.0 through 1.0, where 0.0 is grayscale and 1.0 is the most saturated.

### getSeaGreen() {#getseagreen}

Returns a system-defined color.

```java
public static Color getSeaGreen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getSeaShell() {#getseashell}

Returns a system-defined color.

```java
public static Color getSeaShell()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getSienna() {#getsienna}

Returns a system-defined color.

```java
public static Color getSienna()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getSilver() {#getsilver}

Returns a system-defined color.

```java
public static Color getSilver()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getSkyBlue() {#getskyblue}

Returns a system-defined color.

```java
public static Color getSkyBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getSlateBlue() {#getslateblue}

Returns a system-defined color.

```java
public static Color getSlateBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getSlateGray() {#getslategray}

Returns a system-defined color.

```java
public static Color getSlateGray()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getSnow() {#getsnow}

Returns a system-defined color.

```java
public static Color getSnow()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getSpringGreen() {#getspringgreen}

Returns a system-defined color.

```java
public static Color getSpringGreen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getSteelBlue() {#getsteelblue}

Returns a system-defined color.

```java
public static Color getSteelBlue()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getTan() {#gettan}

Returns a system-defined color.

```java
public static Color getTan()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getTeal() {#getteal}

Returns a system-defined color.

```java
public static Color getTeal()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getThistle() {#getthistle}

Returns a system-defined color.

```java
public static Color getThistle()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getTomato() {#gettomato}

Returns a system-defined color.

```java
public static Color getTomato()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getTransparent() {#gettransparent}

Returns a system-defined color.

```java
public static Color getTransparent()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getTurquoise() {#getturquoise}

Returns a system-defined color.

```java
public static Color getTurquoise()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getViolet() {#getviolet}

Returns a system-defined color.

```java
public static Color getViolet()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getWheat() {#getwheat}

Returns a system-defined color.

```java
public static Color getWheat()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getWhite() {#getwhite}

Returns a system-defined color.

```java
public static Color getWhite()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getWhiteSmoke() {#getwhitesmoke}

Returns a system-defined color.

```java
public static Color getWhiteSmoke()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getYellow() {#getyellow}

Returns a system-defined color.

```java
public static Color getYellow()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### getYellowGreen() {#getyellowgreen}

Returns a system-defined color.

```java
public static Color getYellowGreen()
```

**Returns:** A `com.aspose.cad.Color` representing a system-defined color.

### hashCode() {#hashcode}

Returns a hash code for this `com.aspose.cad.Color` structure.

```java
public int hashCode()
```

**Returns:** An integer value that specifies the hash code for this `com.aspose.cad.Color`.

### isEmpty() {#isempty}

Returns a value indicating whether this `com.aspose.cad.Color` structure is uninitialized.

```java
public boolean isEmpty()
```

**Returns:** This property returns true if this color is uninitialized; otherwise, false.

### isEquals(Color, Color) {#isequals}

```java
public static boolean isEquals(Color obj1, Color obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | Color |  |
| obj2 | Color |  |

**Returns:** boolean

### isKnownColor() {#isknowncolor}

Returns a value indicating whether this `com.aspose.cad.Color` structure is a predefined color. Predefined colors are represented by the elements of the `com.aspose.cad.KnownColor` enumeration.

```java
public boolean isKnownColor()
```

**Returns:** `true` if this `com.aspose.cad.Color` was created from a predefined color by using either the `com.aspose.cad.Color#fromName(String)` method or the `com.aspose.cad.Color#fromKnownColor(int)` method; otherwise, false.

### isNamedColor() {#isnamedcolor}

Returns a value indicating whether this `com.aspose.cad.Color` structure is a named color or a member of the `com.aspose.cad.KnownColor` enumeration.

```java
public boolean isNamedColor()
```

**Returns:** `true` if this `com.aspose.cad.Color` was created by using either the `com.aspose.cad.Color#fromName(String)` method or the `com.aspose.cad.Color#fromKnownColor(int)` method; otherwise, false.

### makeArgb(byte, byte, byte, byte) {#makeargb}

Makes the ARGB value.

```java
public static long makeArgb(byte alpha, byte red, byte green, byte blue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| alpha | byte | The alpha component. |
| red | byte | The red component. |
| green | byte | The green component. |
| blue | byte | The blue component. |

**Returns:** The ARGB component containing the alpha, red, green and blue components.

### makeArgb(int, int, int, int) {#makeargb_1}

Makes the ARGB value.

```java
public static int makeArgb(int alpha, int red, int green, int blue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| alpha | int | The alpha component. |
| red | int | The red component. |
| green | int | The green component. |
| blue | int | The blue component. |

**Returns:** The ARGB component containing the alpha, red, green and blue components.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Equality(Color, Color) {#op_equality}

Tests whether two specified `com.aspose.cad.Color` structures are equivalent.

```java
public static boolean op_Equality(Color left, Color right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Color | The `com.aspose.cad.Color` that is to the left of the equality operator. |
| right | Color | The `com.aspose.cad.Color` that is to the right of the equality operator. |

**Returns:** `true` if the two `com.aspose.cad.Color` structures are equal; otherwise, false.

### op_Inequality(Color, Color) {#op_inequality}

Tests whether two specified `com.aspose.cad.Color` structures are different.

```java
public static boolean op_Inequality(Color left, Color right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | Color | The `com.aspose.cad.Color` that is to the left of the inequality operator. |
| right | Color | The `com.aspose.cad.Color` that is to the right of the inequality operator. |

**Returns:** `true` if the two `com.aspose.cad.Color` structures are different; otherwise, false.

### toArgb() {#toargb}

Gets the 32-bit ARGB value of this `com.aspose.cad.Color` structure.

```java
public int toArgb()
```

**Returns:** The 32-bit ARGB value of this `com.aspose.cad.Color`.

### toCmyk(Color[]) {#tocmyk}

Deprecated. use instead CmykColorHelper#toCmyk(Color[])

```java
public static CmykColor[] toCmyk(Color[] pixels)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pixels | Color[] | The pixels of Color type in RGB format. |

**Returns:** The `Aspose:Imaging:CmykColor[]`.

The conversion from Color to CMYKColor.
This method is deprecated. Please use more effective `CmykColorHelper.toCmyk(Color[])`.

### toCmyk(Color) {#tocmyk_1}

Deprecated. use instead CmykColorHelper#toCmyk(Color)

```java
public static CmykColor toCmyk(Color pixel)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pixel | Color | The pixel of Color type in RGB format. |

**Returns:** The `CmykColor`.

The conversion from Color to CmykColor.
This method is deprecated. Please use more effective `CmykColorHelper.toCmyk(Color)`.

### toCmykIcc(Color) {#tocmykicc}

Deprecated. use instead CmykColorHelper#toCmykIcc(Color)

```java
public static CmykColor toCmykIcc(Color pixel)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pixel | Color | The pixel of Color type in RGB format. |

**Returns:** The `CmykColor`.

The conversion from Color to CMYKColor using icc conversion with default profiles.
This method is deprecated. Please use more effective `CmykColorHelper.toCmykIcc(Color)`.

### toCmykIcc(Color[]) {#tocmykicc_1}

Deprecated. use instead CmykColorHelper#toCmykIcc(Color[])

```java
public static CmykColor[] toCmykIcc(Color[] pixels)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pixels | Color[] | The pixels of Color type in RGB format. |

**Returns:** The `CmykColor[]`.

The conversion from Color to CMYKColor using icc conversion with default profiles.
This method is deprecated. Please use more effective `CmykColorHelper.toCmykIcc(Color[])`.

### toCmykIcc(Color[], InputStream, InputStream) {#tocmykicc_2}

Deprecated. use instead CmykColorHelper.toCmykIcc(Color[], InputStream, InputStream)

```java
public static CmykColor[] toCmykIcc(Color[] pixels, InputStream rgbIccStream, InputStream cmykIccStream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pixels | Color[] | The pixels of Color type in RGB format. |
| rgbIccStream | InputStream | The stream containing icc rgb profile. |
| cmykIccStream | InputStream | The stream containing icc cmyk profile. |

**Returns:** The `CmykColor[]`.

The conversion from Color to CMYKColor using icc conversion.
This method is deprecated. Please use more effective `CmykColorHelper.toCmykIcc(Color[], InputStream, InputStream)`.

### toCmykIcc(Color, InputStream, InputStream) {#tocmykicc_3}

Deprecated. use instead CmykColorHelper.toCmykIcc(Color, InputStream, InputStream)

```java
public static CmykColor toCmykIcc(Color pixel, InputStream rgbIccStream, InputStream cmykIccStream)
```

| Parameter | Type | Description |
| --- | --- | --- |
| pixel | Color | The pixel of Color type in RGB format. |
| rgbIccStream | InputStream | The stream containing icc rgb profile. |
| cmykIccStream | InputStream | The stream containing icc cmyk profile. |

**Returns:** The `CmykColor[]`.

The conversion from Color to CMYKColor using icc conversion with default profiles.
This method is deprecated. Please use more effective `CmykColorHelper.toCmykIcc(Color, InputStream, InputStream)`.

### toKnownColor() {#toknowncolor}

Gets the `com.aspose.cad.KnownColor` value of this `com.aspose.cad.Color` structure.

```java
public int toKnownColor()
```

**Returns:** An element of the `com.aspose.cad.KnownColor` enumeration, if the `com.aspose.cad.Color` is created from a predefined color by using either the `com.aspose.cad.Color#fromName(String)` method or the `com.aspose.cad.Color#fromKnownColor(int)` method; otherwise, 0.

### toString() {#tostring}

Converts this `com.aspose.cad.Color` structure to a human-readable string.

```java
public String toString()
```

**Returns:** A string that is the name of this `com.aspose.cad.Color`, if the `com.aspose.cad.Color` is created from a predefined color by using either the `com.aspose.cad.Color#fromName(String)` method or the `com.aspose.cad.Color#fromKnownColor(int)` method; otherwise, a string that consists of the ARGB component names and their values.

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

