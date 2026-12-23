---
title: "SvgImageType Enum"
linktitle: "SvgImageType"
articleTitle: "SvgImageType"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.svgoptionsparameters.SvgImageType enum. Identifies the encoded raster-image format passed to an SVG resource callback."
type: docs
weight: 70
url: "/java/com.aspose.cad.imageoptions.svgoptionsparameters/svgimagetype/"
product_version: "26.10"
---
## SvgImageType enumeration

Identifies the encoded raster-image format passed to an SVG resource callback.

```java
public enum SvgImageType extends Enum<SvgImageType>
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| Jpeg |  | JPEG/JFIF image data. |
| Png |  | Portable Network Graphics (PNG) image data. |
| Bmp |  | Windows Bitmap (BMP) image data. |
| Gif |  | Graphics Interchange Format (GIF) image data. |
| Tiff |  | Tagged Image File Format (TIFF) image data. |
| Unknown |  | An image format that could not be identified. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| static [valueOf](#valueof)(String) | Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| static [values](#values)() | Returns an array containing the constants of this enum type, in the order they are declared. This method may be used to iterate over the constants as follows: |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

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

### valueOf(String) {#valueof}

Returns the enum constant of this type with the specified name.
The string must match exactly an identifier used to declare an
enum constant in this type. (Extraneous whitespace characters are
not permitted.)

```java
public static SvgImageType valueOf(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | the name of the enum constant to be returned. |

**Returns:** the enum constant with the specified name

| Exception | Condition |
| --- | --- |
| [IllegalArgumentException](https://docs.oracle.com/javase/8/docs/api/java/lang/IllegalArgumentException.html) | if this enum type has no constant with the specified name |
| [NullPointerException](https://docs.oracle.com/javase/8/docs/api/java/lang/NullPointerException.html) | if the argument is null |

### values() {#values}

Returns an array containing the constants of this enum type, in
the order they are declared. This method may be used to iterate
over the constants as follows:

```java
public static SvgImageType[] values()
```

**Returns:** an array containing the constants of this enum type, in the order they are declared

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

* namespace [com.aspose.cad.imageoptions.svgoptionsparameters](../../com.aspose.cad.imageoptions.svgoptionsparameters/)
* assembly [Aspose.CAD](../../)

