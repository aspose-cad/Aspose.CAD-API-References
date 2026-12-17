---
title: "MemoryImage Class"
linktitle: "MemoryImage"
articleTitle: "MemoryImage"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.memory.MemoryImage class. Represents an image file stored as an in-memory byte array"
type: docs
weight: 100
url: "/java/com.aspose.cad.fileformats.glb.memory/memoryimage/"
keywords: "MemoryImage, com.aspose.cad.fileformats.glb.memory, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## MemoryImage class

Represents an image file stored as an in-memory byte array

```java
public final class MemoryImage extends com.aspose.ms.lang.Struct<MemoryImage> implements com.aspose.ms.System.IEquatable<MemoryImage>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [MemoryImage](#constructor)() | Initializes a new instance of the MemoryImage class. |
| [MemoryImage](#constructor_1)(ArraySegment&lt;Byte&gt;) | Initializes a new instance of the MemoryImage class. |
| [MemoryImage](#constructor_2)(byte[]) | Initializes a new instance of the MemoryImage class. |
| [MemoryImage](#constructor_3)(ArraySegment&lt;Byte&gt;&gt;) | Initializes a new instance of the MemoryImage class. |
| [MemoryImage](#constructor_4)(String) | Initializes a new instance of the MemoryImage class. |
| [MemoryImage](#constructor_5)(MemoryImage, String) | Initializes a new instance of the MemoryImage class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(MemoryImage) |  |
| static [areEqual](#areequal)(MemoryImage, MemoryImage) |  |
| [clone](#clone)() |  |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(MemoryImage) |  |
| [getClass](#getclass)() |  |
| [getContent](#getcontent)() | Returns the file bytes of the image. |
| static [getEmpty](#getempty)() |  |
| [getFileExtension](#getfileextension)() | Returns the most appropriate extension string for this image. |
| [getMimeType](#getmimetype)() | Returns the most appropriate Mime type string for this image. |
| [getSourcePath](#getsourcepath)() | Returns the source path of this image, or `**null**`. |
| [hashCode](#hashcode)() |  |
| [isDds](#isdds)() | Returns a value indicating whether this object represents a valid DDS image. |
| [isEmpty](#isempty)() |  |
| [isExtendedFormat](#isextendedformat)() | Returns a value indicating whether this object represents an image backed by a glTF extension. |
| [isImageOfType](#isimageoftype)(String) | identifies an image of a specific type. |
| [isJpg](#isjpg)() | Returns a value indicating whether this object represents a valid JPG image. |
| [isKtx2](#isktx2)() | Returns a value indicating whether this object represents a valid KTX2 image. |
| [isPng](#ispng)() | Returns a value indicating whether this object represents a valid PNG image. |
| [isValid](#isvalid)() | Returns a value indicating whether this object represents a valid image. |
| [isWebp](#iswebp)() | Returns a value indicating whether this object represents a valid WEBP image. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](#op_equality)(MemoryImage, MemoryImage) |  |
| static [op_Inequality](#op_inequality)(MemoryImage, MemoryImage) |  |
| [open](#open)() | Opens the image file for reading its contents |
| [saveToFile](#savetofile)(String) | Saves the image stored in this `MemoryImage` to a file. |
| [toDebuggerDisplay](#todebuggerdisplay)() |  |
| [toString](#tostring)() |  |
| static [to_MemoryImage](#to_memoryimage)(ArraySegment&lt;Byte&gt;) |  |
| static [to_MemoryImage](#to_memoryimage_1)(byte[]) |  |
| static [to_MemoryImage](#to_memoryimage_2)(String) |  |
| static [tryParseMime64](#tryparsemime64)(String, MemoryImage[]) | Tries to parse a Mime64 string to `MemoryImage` |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### MemoryImage() {#constructor}

Initializes a new instance of the MemoryImage class.

### MemoryImage(ArraySegment&lt;Byte&gt;) {#constructor_1}

Initializes a new instance of the MemoryImage class.

| Parameter | Type | Description |
| --- | --- | --- |
| image | ArraySegment<Byte> |  |

### MemoryImage(byte[]) {#constructor_2}

Initializes a new instance of the MemoryImage class.

| Parameter | Type | Description |
| --- | --- | --- |
| image | byte[] |  |

### MemoryImage(ArraySegment&lt;Byte&gt;&gt;) {#constructor_3}

Initializes a new instance of the MemoryImage class.

| Parameter | Type | Description |
| --- | --- | --- |
| factory | ArraySegment<Byte>> |  |

### MemoryImage(String) {#constructor_4}

Initializes a new instance of the MemoryImage class.

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String |  |

### MemoryImage(MemoryImage, String) {#constructor_5}

Initializes a new instance of the MemoryImage class.

| Parameter | Type | Description |
| --- | --- | --- |
| image | MemoryImage |  |
| filePath | String |  |

### Clone() {#clone}

```java
public MemoryImage Clone()
```

**Returns:** [MemoryImage](../../../com.aspose.cad.fileformats.glb.memory/memoryimage/)

### CloneTo(MemoryImage) {#cloneto}

```java
public void CloneTo(MemoryImage that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | MemoryImage |  |

### areEqual(MemoryImage, MemoryImage) {#areequal}

```java
public static boolean areEqual(MemoryImage a, MemoryImage b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | MemoryImage |  |
| b | MemoryImage |  |

**Returns:** boolean

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### equals(MemoryImage) {#equals_1}

```java
public final boolean equals(MemoryImage other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | MemoryImage |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getContent() {#getcontent}

Returns the file bytes of the image.

```java
public final byte[] getContent()
```

**Returns:** the file bytes of the image.

### getEmpty() {#getempty}

```java
public static MemoryImage getEmpty()
```

**Returns:** [MemoryImage](../../../com.aspose.cad.fileformats.glb.memory/memoryimage/)

### getFileExtension() {#getfileextension}

Returns the most appropriate extension string for this image.

```java
public final String getFileExtension()
```

**Returns:** the most appropriate extension string for this image.

### getMimeType() {#getmimetype}

Returns the most appropriate Mime type string for this image.

```java
public final String getMimeType()
```

**Returns:** the most appropriate Mime type string for this image.

### getSourcePath() {#getsourcepath}

Returns the source path of this image, or `**null**`.

`**⚠️ DO NOT USE AS AN OBJECT ID ⚠️**` see remarks.

Not all images are expected to have a source path.`
`
Specifically images embedded in a GLB file or encoded with BASE64
will not have any source path at all.`
`
So if your code depends on images having a path, it might crash
on gltf files with embedded images.

```java
public final String getSourcePath()
```

**Returns:** the source path of this image, or `null `. `⚠️ DO NOT USE AS AN OBJECT ID ⚠️ ` see remarks. Not all images are expected to have a source path. Specifically images embedded in a GLB file or encoded with BASE64 will not have any source path at all. So if your code depends on images having a path, it might crash on gltf files with embedded images.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isDds() {#isdds}

Returns a value indicating whether this object represents a valid DDS image.

```java
public final boolean isDds()
```

**Returns:** a value indicating whether this object represents a valid DDS image.

### isEmpty() {#isempty}

```java
public final boolean isEmpty()
```

**Returns:** boolean

### isExtendedFormat() {#isextendedformat}

Returns a value indicating whether this object represents an image backed by a glTF extension.

```java
public final boolean isExtendedFormat()
```

**Returns:** a value indicating whether this object represents an image backed by a glTF extension.

### isImageOfType(String) {#isimageoftype}

identifies an image of a specific type.

```java
public final boolean isImageOfType(String format)
```

| Parameter | Type | Description |
| --- | --- | --- |
| format | String | A string representing the format: png, jpg, dds... |

**Returns:** `true` if this image is of the given type.

### isJpg() {#isjpg}

Returns a value indicating whether this object represents a valid JPG image.

```java
public final boolean isJpg()
```

**Returns:** a value indicating whether this object represents a valid JPG image.

### isKtx2() {#isktx2}

Returns a value indicating whether this object represents a valid KTX2 image.

```java
public final boolean isKtx2()
```

**Returns:** a value indicating whether this object represents a valid KTX2 image.

### isPng() {#ispng}

Returns a value indicating whether this object represents a valid PNG image.

```java
public final boolean isPng()
```

**Returns:** a value indicating whether this object represents a valid PNG image.

### isValid() {#isvalid}

Returns a value indicating whether this object represents a valid image.

```java
public final boolean isValid()
```

**Returns:** a value indicating whether this object represents a valid image.

### isWebp() {#iswebp}

Returns a value indicating whether this object represents a valid WEBP image.

```java
public final boolean isWebp()
```

**Returns:** a value indicating whether this object represents a valid WEBP image.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### op_Equality(MemoryImage, MemoryImage) {#op_equality}

```java
public static boolean op_Equality(MemoryImage left, MemoryImage right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | MemoryImage |  |
| right | MemoryImage |  |

**Returns:** boolean

### op_Inequality(MemoryImage, MemoryImage) {#op_inequality}

```java
public static boolean op_Inequality(MemoryImage left, MemoryImage right)
```

| Parameter | Type | Description |
| --- | --- | --- |
| left | MemoryImage |  |
| right | MemoryImage |  |

**Returns:** boolean

### open() {#open}

Opens the image file for reading its contents

```java
public final InputStream open()
```

**Returns:** A read only [InputStream](http://docs.oracle.com/javase/7/docs/api/java/io/InputStream.html?is-external=true).

### saveToFile(String) {#savetofile}

Saves the image stored in this [`MemoryImage`](../memoryimage/) to a file.

```java
public final void saveToFile(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String | A destination file path, with an extension matching `FileExtension`([`MemoryImage.getFileExtension()`](./getfileextension/)) |

### toDebuggerDisplay() {#todebuggerdisplay}

```java
public final String toDebuggerDisplay()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### to_MemoryImage(ArraySegment&lt;Byte&gt;) {#to_memoryimage}

```java
public static MemoryImage to_MemoryImage(com.aspose.ms.System.ArraySegment<Byte> image)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image | ArraySegment<Byte> |  |

**Returns:** [MemoryImage](../../../com.aspose.cad.fileformats.glb.memory/memoryimage/)

### to_MemoryImage(byte[]) {#to_memoryimage_1}

```java
public static MemoryImage to_MemoryImage(byte[] image)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image | byte[] |  |

**Returns:** [MemoryImage](../../../com.aspose.cad.fileformats.glb.memory/memoryimage/)

### to_MemoryImage(String) {#to_memoryimage_2}

```java
public static MemoryImage to_MemoryImage(String filePath)
```

| Parameter | Type | Description |
| --- | --- | --- |
| filePath | String |  |

**Returns:** [MemoryImage](../../../com.aspose.cad.fileformats.glb.memory/memoryimage/)

### tryParseMime64(String, MemoryImage[]) {#tryparsemime64}

Tries to parse a Mime64 string to [`MemoryImage`](../memoryimage/)

```java
public static boolean tryParseMime64(String mime64content, MemoryImage[] image)
```

| Parameter | Type | Description |
| --- | --- | --- |
| mime64content | String | The Mime64 string source. |
| image | MemoryImage[] | if decoding succeeds, it will contain the image file. |

**Returns:** true if decoding succeeded.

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

* namespace [com.aspose.cad.fileformats.glb.memory](../../com.aspose.cad.fileformats.glb.memory/)
* assembly [Aspose.CAD](../../)

