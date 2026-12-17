---
title: "TiffExifIfd Class"
linktitle: "TiffExifIfd"
articleTitle: "TiffExifIfd"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.tiff.TiffExifIfd class. The TIFF Exif image file directory class. Incapsulates a pointer to the Exif IFD. Interoperability, Exif I..."
type: docs
weight: 30
url: "/java/com.aspose.cad.fileformats.tiff/tiffexififd/"
keywords: "TiffExifIfd, com.aspose.cad.fileformats.tiff, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TiffExifIfd class

The TIFF Exif image file directory class.

Incapsulates a pointer to the Exif IFD. Interoperability, Exif IFD has the same structure as that of
the IFD specified in TIFF. ordinarily, however, it does not contain image data as in the case of TIFF.
See http://www.exiv2.org/tags.html and http://www.awaresystems.be/imaging/tiff/tifftags/exififd.html for more details.

```java
public class TiffExifIfd
```

## Constructors

| Name | Description |
| --- | --- |
| [TiffExifIfd](#constructor)() | Initializes a new instance of the `TiffExifIfd` class. |
| [TiffExifIfd](#constructor_1)(long) | Initializes a new instance of the `TiffExifIfd` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getOffset](#getoffset)() | Returns the pointer to EXIF IFD. |
| [hasValue](#hasvalue)() | Gets a value indicating whether this instance has value. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setOffset](#setoffset)(long) | Sets the pointer to EXIF IFD. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### TiffExifIfd() {#constructor}

Initializes a new instance of the `TiffExifIfd` class.

### TiffExifIfd(long) {#constructor_1}

Initializes a new instance of the `TiffExifIfd` class.

| Parameter | Type | Description |
| --- | --- | --- |
| ifdOffset | long | A pointer to the Exif IFD. |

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

### getOffset() {#getoffset}

Returns the pointer to EXIF IFD.

```java
public long getOffset()
```

**Returns:** The pointer to EXIF IFD.

| Exception | Condition |
| --- | --- |
| [TiffImageException](../../../com.aspose.cad.cadexceptions.imageformats/tiffimageexception/) | There is no pointer to EXIF IFD. |

### hasValue() {#hasvalue}

Gets a value indicating whether this instance has value.

```java
public boolean hasValue()
```

**Returns:** `true` if this instance has value; otherwise, `false`.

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

### setOffset(long) {#setoffset}

Sets the pointer to EXIF IFD.

```java
public void setOffset(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | The pointer to EXIF IFD. |

| Exception | Condition |
| --- | --- |
| [TiffImageException](../../../com.aspose.cad.cadexceptions.imageformats/tiffimageexception/) | There is no pointer to EXIF IFD. |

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

* namespace [com.aspose.cad.fileformats.tiff](../../com.aspose.cad.fileformats.tiff/)
* assembly [Aspose.CAD](../../)

