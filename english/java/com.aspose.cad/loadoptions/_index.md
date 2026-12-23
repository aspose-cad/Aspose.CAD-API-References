---
title: "LoadOptions Class"
linktitle: "LoadOptions"
articleTitle: "LoadOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.LoadOptions class. Controls how the `Image` `load(...)` factory methods read a drawing. The options cover character encoding, recovery of malf..."
type: docs
weight: 620
url: "/java/com.aspose.cad/loadoptions/"
keywords: "LoadOptions, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## LoadOptions class

Controls how the [`Image`](../image/) `load(...)` factory methods read a drawing.

The options cover character encoding, recovery of malformed CIF/MIF text,
custom font folders, raster-to-vector conversion and error handling. A single instance
may also be inspected after loading to obtain non-fatal errors reported by the reader.

Defaults are chosen for tolerant loading: malformed CIF/MIF sequences are recovered,
load errors are ignored and collected, and resources are released when the image is closed.

```java
public class LoadOptions
```

## Examples

```java
LoadOptions options = new LoadOptions();
options.setSpecifiedEncoding(CodePages.Cyrillic);
options.setIgnoreErrors(true);

try (Image drawing = Image.load("drawing.dxf", options)) {
    // Inspect or export the drawing.
}
for (RenderResult error : options.getErrors()) {
    System.err.println(error.getMessage());
}
```

## Constructors

| Name | Description |
| --- | --- |
| [LoadOptions](#constructor)() | Initializes a new instance of the LoadOptions class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getCustomFontFolderOptions](#getcustomfontfolderoptions)() | Options to control behaviour of custom font folder. |
| [getCustomFontFolders](#getcustomfontfolders)() | Sets the custom font folders. Pass null to reset to default folders. |
| [getDataBackgroundColor](#getdatabackgroundcolor)() | Returns the `Image` background `Color`. |
| [getErrors](#geterrors)() | Returns non-fatal errors collected while loading with this options instance. |
| [getIgnoreErrors](#getignoreerrors)() | Whether to ignore load errors. |
| [getInterruptionToken](#getinterruptiontoken)() | Token that can be used to interrupt export operation |
| [getRecoverMalformedCifMif](#getrecovermalformedcifmif)() | Whether to recover non-escaped CIF (U+XXXX) and MIF (M+nXXXX) character notations |
| [getSpecifiedEncoding](#getspecifiedencoding)() | Returns the specified encoding. |
| [getSpecifiedMifEncoding](#getspecifiedmifencoding)() | Returns encoding for MIF characters. |
| [getUnloadOnDispose](#getunloadondispose)() | Whether to unload all data and free memory when Dispose is called |
| [getVectorizationOptions](#getvectorizationoptions)() | Returns the Vectorization options. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCustomFontFolderOptions](#setcustomfontfolderoptions)(CustomFontFolderOptions) | Options to control behaviour of custom font folder. |
| [setCustomFontFolders](#setcustomfontfolders)(String[]) | Sets the custom font folders. Pass null to reset to default folders. |
| [setDataBackgroundColor](#setdatabackgroundcolor)(Color) | Sets the `Image` background `Color`. |
| [setIgnoreErrors](#setignoreerrors)(boolean) | Whether to ignore load errors. |
| [setInterruptionToken](#setinterruptiontoken)(InterruptionToken) | Token that can be used to interrupt export operation |
| [setRecoverMalformedCifMif](#setrecovermalformedcifmif)(boolean) | Whether to recover non-escaped CIF (U+XXXX) and MIF (M+nXXXX) character notations |
| [setSpecifiedEncoding](#setspecifiedencoding)(CodePages) | Sets the specified encoding. |
| [setSpecifiedMifEncoding](#setspecifiedmifencoding)(int) | Sets encoding for MIF characters |
| [setUnloadOnDispose](#setunloadondispose)(boolean) | Whether to unload all data and free memory when Dispose is called |
| [setVectorizationOptions](#setvectorizationoptions)(VectorizationOptions) | Sets the Vectorization options. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### LoadOptions() {#constructor}

Initializes a new instance of the LoadOptions class.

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

### getCustomFontFolderOptions() {#getcustomfontfolderoptions}

Options to control behaviour of custom font folder.

```java
public final CustomFontFolderOptions getCustomFontFolderOptions()
```

**Returns:** options to control behaviour of custom font folder.

### getCustomFontFolders() {#getcustomfontfolders}

Sets the custom font folders. Pass null to reset to default folders.

```java
public final String[] getCustomFontFolders()
```

**Returns:** the custom font folders. Pass null to reset to default folders.

### getDataBackgroundColor() {#getdatabackgroundcolor}

Returns the `Image` background `Color`.

Typically the background color is set whenever pixel value cannot be recovered due to data corruption.

```java
public Color getDataBackgroundColor()
```

**Returns:** The background color.

### getErrors() {#geterrors}

Returns non-fatal errors collected while loading with this options instance.

```java
public final List<RenderResult> getErrors()
```

**Returns:** the loading errors; an empty list means that no recoverable errors were reported

### getIgnoreErrors() {#getignoreerrors}

Whether to ignore load errors.

```java
public final boolean getIgnoreErrors()
```

**Returns:** whether to ignore load errors.

### getInterruptionToken() {#getinterruptiontoken}

Token that can be used to interrupt export operation

```java
public final InterruptionToken getInterruptionToken()
```

**Returns:** token that can be used to interrupt export operation.

### getRecoverMalformedCifMif() {#getrecovermalformedcifmif}

Whether to recover non-escaped CIF (U+XXXX) and MIF (M+nXXXX) character notations

```java
public final boolean getRecoverMalformedCifMif()
```

**Returns:** whether to recover non-escaped CIF (U+XXXX) and MIF (M+nXXXX) character notations.

### getSpecifiedEncoding() {#getspecifiedencoding}

Returns the specified encoding.

```java
public CodePages getSpecifiedEncoding()
```

**Returns:** The specified encoding.

### getSpecifiedMifEncoding() {#getspecifiedmifencoding}

Returns encoding for MIF characters.

```java
public final int getSpecifiedMifEncoding()
```

**Returns:** Specified MIF character encoding.

### getUnloadOnDispose() {#getunloadondispose}

Whether to unload all data and free memory when Dispose is called

```java
public final boolean getUnloadOnDispose()
```

**Returns:** whether to unload all data and free memory when Dispose is called.

### getVectorizationOptions() {#getvectorizationoptions}

Returns the Vectorization options.

```java
public final VectorizationOptions getVectorizationOptions()
```

**Returns:** The Vectorization options.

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

### setCustomFontFolderOptions(CustomFontFolderOptions) {#setcustomfontfolderoptions}

Options to control behaviour of custom font folder.

```java
public final void setCustomFontFolderOptions(CustomFontFolderOptions value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CustomFontFolderOptions | The value to set. |

### setCustomFontFolders(String[]) {#setcustomfontfolders}

Sets the custom font folders. Pass null to reset to default folders.

```java
public final void setCustomFontFolders(String[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String[] | The value to set. |

### setDataBackgroundColor(Color) {#setdatabackgroundcolor}

Sets the `Image` background `Color`.

Typically the background color is set whenever pixel value cannot be recovered due to data corruption.

```java
public void setDataBackgroundColor(Color value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Color | The background color. |

### setIgnoreErrors(boolean) {#setignoreerrors}

Whether to ignore load errors.

```java
public final void setIgnoreErrors(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | whether to ignore load errors. |

### setInterruptionToken(InterruptionToken) {#setinterruptiontoken}

Token that can be used to interrupt export operation

```java
public final void setInterruptionToken(InterruptionToken value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | InterruptionToken | token that can be used to interrupt export operation. |

### setRecoverMalformedCifMif(boolean) {#setrecovermalformedcifmif}

Whether to recover non-escaped CIF (U+XXXX) and MIF (M+nXXXX) character notations

```java
public final void setRecoverMalformedCifMif(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setSpecifiedEncoding(CodePages) {#setspecifiedencoding}

Sets the specified encoding.

```java
public void setSpecifiedEncoding(CodePages value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CodePages | The specified encoding. |

### setSpecifiedMifEncoding(int) {#setspecifiedmifencoding}

Sets encoding for MIF characters

```java
public final void setSpecifiedMifEncoding(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | Specified MIF character encoding |

### setUnloadOnDispose(boolean) {#setunloadondispose}

Whether to unload all data and free memory when Dispose is called

```java
public final void setUnloadOnDispose(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | The value to set. |

### setVectorizationOptions(VectorizationOptions) {#setvectorizationoptions}

Sets the Vectorization options.

```java
public final void setVectorizationOptions(VectorizationOptions value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | VectorizationOptions | The Vectorization options. |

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

