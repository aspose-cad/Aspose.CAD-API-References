---
title: "ColorPalette Class"
linktitle: "ColorPalette"
articleTitle: "ColorPalette"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.ColorPalette class. Defines an array of colors that make up a color palette. The colors are 32-bit ARGB colors. Not inheritable."
type: docs
weight: 150
url: "/java/com.aspose.cad/colorpalette/"
keywords: "ColorPalette, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ColorPalette class

Defines an array of colors that make up a color palette. The colors are 32-bit ARGB colors. Not inheritable.

```java
public final class ColorPalette implements IColorPalette
```

## Constructors

| Name | Description |
| --- | --- |
| [ColorPalette](#constructor)(int[], boolean) | Initializes a new instance of the `ColorPalette` class. |
| [ColorPalette](#constructor_1)(int[]) | Initializes a new instance of the `ColorPalette` class and IsCompactPalette is false. |
| [ColorPalette](#constructor_2)(Color[], boolean) | Initializes a new instance of the `ColorPalette` class. |
| [ColorPalette](#constructor_3)(Color[]) | Initializes a new instance of the `ColorPalette` class and IsCompactPalette is false. |

## Methods

| Name | Description |
| --- | --- |
| static [copyPalette](#copypalette)(IColorPalette, boolean) | Copies the palette. |
| static [copyPalette](#copypalette_1)(IColorPalette) | Copies the palette. |
| [equals](#equals)(Object) |  |
| [getArgb32Color](#getargb32color)(int) | Returns the 32-bit ARGB palette color by index. |
| [getArgb32Entries](#getargb32entries)() | Returns an array of 32-bit ARGB structures. |
| [getClass](#getclass)() |  |
| [getColor](#getcolor)(int) | Returns the palette color by index. |
| [getEntries](#getentries)() | Returns an array of `com.aspose.cad.Color` structures. |
| [getEntriesCount](#getentriescount)() | Returns the entries count. |
| [getNearestColorIndex](#getnearestcolorindex)(int) | Returns the index of the nearest color. |
| [getNearestColorIndex](#getnearestcolorindex_1)(Color) | Returns the index of the nearest color. |
| [hashCode](#hashcode)() |  |
| [isCompactPalette](#iscompactpalette)() | Returns a value indicating whether compact palette is used. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### ColorPalette(int[], boolean) {#constructor}

Initializes a new instance of the `ColorPalette` class.

| Parameter | Type | Description |
| --- | --- | --- |
| argb32Entries | int[] | The 32-bit ARGB color palette entries. |
| isCompactPalette | boolean | Indicating whether compact it palette. |

### ColorPalette(int[]) {#constructor_1}

Initializes a new instance of the `ColorPalette` class and IsCompactPalette is false.

| Parameter | Type | Description |
| --- | --- | --- |
| argb32Entries | int[] | The 32-bit ARGB color palette entries. |

### ColorPalette(Color[], boolean) {#constructor_2}

Initializes a new instance of the `ColorPalette` class.

| Parameter | Type | Description |
| --- | --- | --- |
| entries | Color[] | The color palette entries. |
| isCompactPalette | boolean | Indicating whether compact it palette. |

### ColorPalette(Color[]) {#constructor_3}

Initializes a new instance of the `ColorPalette` class and IsCompactPalette is false.

| Parameter | Type | Description |
| --- | --- | --- |
| entries | Color[] | The color palette entries. |

### copyPalette(IColorPalette, boolean) {#copypalette}

Copies the palette.

```java
public static ColorPalette copyPalette(IColorPalette colorPalette, boolean useCompactPalette)
```

| Parameter | Type | Description |
| --- | --- | --- |
| colorPalette | IColorPalette | The color palette. |
| useCompactPalette | boolean | Indicating whether compact palette. |

**Returns:** The newly created and copied palette or null if null palette passed.

### copyPalette(IColorPalette) {#copypalette_1}

Copies the palette.

```java
public static ColorPalette copyPalette(IColorPalette colorPalette)
```

| Parameter | Type | Description |
| --- | --- | --- |
| colorPalette | IColorPalette | The color palette. |

**Returns:** The newly created and copied palette or null if null palette passed.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getArgb32Color(int) {#getargb32color}

Returns the 32-bit ARGB palette color by index.

```java
public int getArgb32Color(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The 32-bit ARGB palette color index. |

**Returns:** The color palette entry specified by the `index`.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | if color palette `index` specified is out of the palette entries range. |

### getArgb32Entries() {#getargb32entries}

Returns an array of 32-bit ARGB structures.

```java
public int[] getArgb32Entries()
```

**Returns:** The entries.
The array of 32-bit ARGB structure that make up this `com.aspose.cad.ColorPalette`.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getColor(int) {#getcolor}

Returns the palette color by index.

```java
public final int getColor(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The palette color index. |

**Returns:** The color palette entry specified by the `index`.

| Exception | Condition |
| --- | --- |
| ArgumentOutOfRangeException | if color palette `index` specified is out of the palette entries range. |

### getEntries() {#getentries}

Returns an array of `com.aspose.cad.Color` structures.

```java
public Color[] getEntries()
```

**Returns:** The entries.
The array of `com.aspose.cad.Color` structure that make up this `com.aspose.cad.ColorPalette`.

### getEntriesCount() {#getentriescount}

Returns the entries count.

```java
public int getEntriesCount()
```

**Returns:** The entries count.

### getNearestColorIndex(int) {#getnearestcolorindex}

Returns the index of the nearest color.

```java
public int getNearestColorIndex(int argb32Color)
```

| Parameter | Type | Description |
| --- | --- | --- |
| argb32Color | int | The 32-bit ARGB color. |

**Returns:** The index of the nearest color.

### getNearestColorIndex(Color) {#getnearestcolorindex_1}

Returns the index of the nearest color.

```java
public int getNearestColorIndex(Color color)
```

| Parameter | Type | Description |
| --- | --- | --- |
| color | Color | The color. |

**Returns:** The index of the nearest color.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isCompactPalette() {#iscompactpalette}

Returns a value indicating whether compact palette is used.

```java
public boolean isCompactPalette()
```

**Returns:** `true` if compact palette is used; otherwise, `false`.

Compact palette means that image will contain only the specified palette entries if possible or in other words the image will be more compact and occupy less space;
otherwise there will be 2^BitsPerPixel entries and image will reserve more space for all possible palette entries.
Setting this value to true and changing palette entries may cause performance penalty since data movement may occur so use it carefully.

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

* interface [IColorPalette](../icolorpalette/)
* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

