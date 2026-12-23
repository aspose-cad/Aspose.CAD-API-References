---
title: "DwfLoadOptions Class"
linktitle: "DwfLoadOptions"
articleTitle: "DwfLoadOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.DwfLoadOptions class. Represents the loading options for DWF image."
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.dwf/dwfloadoptions/"
keywords: "DwfLoadOptions, com.aspose.cad.fileformats.dwf, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DwfLoadOptions class

Represents the loading options for DWF image.

```java
public class DwfLoadOptions extends LoadOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [DwfLoadOptions](#constructor)() | Initializes a new instance of the DwfLoadOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getApplyCameraFieldsClip](#getapplycamerafieldsclip)() | Returns a value indicating whether the view should be clipped along the border of the minimum visible rectangle around the target point. |
| [getClass](#getclass)() |  |
| [getCustomFontFolderOptions](../../com.aspose.cad/loadoptions/#getcustomfontfolderoptions)() | Options to control behaviour of custom font folder. |
| [getCustomFontFolders](../../com.aspose.cad/loadoptions/#getcustomfontfolders)() | Sets the custom font folders. Pass null to reset to default folders. |
| [getDataBackgroundColor](../../com.aspose.cad/loadoptions/#getdatabackgroundcolor)() | Returns the `Image` background `Color`. |
| [getErrors](../../com.aspose.cad/loadoptions/#geterrors)() | Returns non-fatal errors collected while loading with this options instance. |
| [getIgnoreErrors](../../com.aspose.cad/loadoptions/#getignoreerrors)() | Whether to ignore load errors. |
| [getInterruptionToken](../../com.aspose.cad/loadoptions/#getinterruptiontoken)() | Token that can be used to interrupt export operation |
| [getRecoverMalformedCifMif](../../com.aspose.cad/loadoptions/#getrecovermalformedcifmif)() | Whether to recover non-escaped CIF (U+XXXX) and MIF (M+nXXXX) character notations |
| [getSpecifiedEncoding](../../com.aspose.cad/loadoptions/#getspecifiedencoding)() | Returns the specified encoding. |
| [getSpecifiedMifEncoding](../../com.aspose.cad/loadoptions/#getspecifiedmifencoding)() | Returns encoding for MIF characters. |
| [getUnloadOnDispose](../../com.aspose.cad/loadoptions/#getunloadondispose)() | Whether to unload all data and free memory when Dispose is called |
| [getVectorizationOptions](../../com.aspose.cad/loadoptions/#getvectorizationoptions)() | Returns the Vectorization options. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setApplyCameraFieldsClip](#setapplycamerafieldsclip)(boolean) | Sets a value indicating whether the view should be clipped along the border of the minimum visible rectangle around the target point. |
| [setCustomFontFolderOptions](../../com.aspose.cad/loadoptions/#setcustomfontfolderoptions)(CustomFontFolderOptions) | Options to control behaviour of custom font folder. |
| [setCustomFontFolders](../../com.aspose.cad/loadoptions/#setcustomfontfolders)(String[]) | Sets the custom font folders. Pass null to reset to default folders. |
| [setDataBackgroundColor](../../com.aspose.cad/loadoptions/#setdatabackgroundcolor)(Color) | Sets the `Image` background `Color`. |
| [setIgnoreErrors](../../com.aspose.cad/loadoptions/#setignoreerrors)(boolean) | Whether to ignore load errors. |
| [setInterruptionToken](../../com.aspose.cad/loadoptions/#setinterruptiontoken)(InterruptionToken) | Token that can be used to interrupt export operation |
| [setRecoverMalformedCifMif](../../com.aspose.cad/loadoptions/#setrecovermalformedcifmif)(boolean) | Whether to recover non-escaped CIF (U+XXXX) and MIF (M+nXXXX) character notations |
| [setSpecifiedEncoding](../../com.aspose.cad/loadoptions/#setspecifiedencoding)(CodePages) | Sets the specified encoding. |
| [setSpecifiedMifEncoding](../../com.aspose.cad/loadoptions/#setspecifiedmifencoding)(int) | Sets encoding for MIF characters |
| [setUnloadOnDispose](../../com.aspose.cad/loadoptions/#setunloadondispose)(boolean) | Whether to unload all data and free memory when Dispose is called |
| [setVectorizationOptions](../../com.aspose.cad/loadoptions/#setvectorizationoptions)(VectorizationOptions) | Sets the Vectorization options. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DwfLoadOptions() {#constructor}

Initializes a new instance of the DwfLoadOptions class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getApplyCameraFieldsClip() {#getapplycamerafieldsclip}

Returns a value indicating whether the view should be clipped along the border of the minimum visible rectangle around the target point.

```java
public final boolean getApplyCameraFieldsClip()
```

**Returns:** a value indicating whether the view should be clipped along the border of the minimum visible rectangle around the target point.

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

### setApplyCameraFieldsClip(boolean) {#setapplycamerafieldsclip}

Sets a value indicating whether the view should be clipped along the border of the minimum visible rectangle around the target point.

```java
public final void setApplyCameraFieldsClip(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether the view should be clipped along the border of the minimum visible rectangle around the target point. |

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

* class [LoadOptions](../../com.aspose.cad/loadoptions/)
* namespace [com.aspose.cad.fileformats.dwf](../../com.aspose.cad.fileformats.dwf/)
* assembly [Aspose.CAD](../../)

