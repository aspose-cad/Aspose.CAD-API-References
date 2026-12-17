---
title: "WriteSettings Class"
linktitle: "WriteSettings"
articleTitle: "WriteSettings"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.WriteSettings class. Write settings and base class of `WriteContext`"
type: docs
weight: 640
url: "/java/com.aspose.cad.fileformats.glb/writesettings/"
keywords: "WriteSettings, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## WriteSettings class

Write settings and base class of `WriteContext`

```java
public class WriteSettings
```

## Constructors

| Name | Description |
| --- | --- |
| [WriteSettings](#constructor)() | Initializes a new instance of the WriteSettings class. |
| [WriteSettings](#constructor_1)(WriteSettings) | Initializes a new instance of the WriteSettings class. |

## Methods

| Name | Description |
| --- | --- |
| [copyTo](#copyto)(WriteSettings) |  |
| [equals](#equals)(Object) |  |
| [getBuffersMaxSize](#getbuffersmaxsize)() | Returns the size used to split all the resources into individual buffers. |
| [getClass](#getclass)() |  |
| [getImageWriting](#getimagewriting)() | Returns a value indicating how to write the images of the model. |
| [getJsonIndented](#getjsonindented)() | Returns a value indicating whether the JSON formatting will include indentation. |
| [getJsonPostprocessor](#getjsonpostprocessor)() | Returns the callback used to postprocess the json text before parsing it. |
| [getMergeBuffers](#getmergebuffers)() | Returns a value indicating whether to merge all the buffers in [`GlbImage`](../glbimage/) into a single buffer. |
| [getValidation](#getvalidation)() | Returns a value indicating the level of validation applied when loading a file. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setBuffersMaxSize](#setbuffersmaxsize)(int) | Sets the size used to split all the resources into individual buffers. |
| [setImageWriting](#setimagewriting)(ResourceWriteMode) | Sets a value indicating how to write the images of the model. |
| [setJsonIndented](#setjsonindented)(boolean) | Sets a value indicating whether the JSON formatting will include indentation. |
| [setJsonPostprocessor](#setjsonpostprocessor)(JsonFilterCallback) | Sets the callback used to postprocess the json text before parsing it. |
| [setMergeBuffers](#setmergebuffers)(boolean) | Sets a value indicating whether to merge all the buffers in [`GlbImage`](../glbimage/) into a single buffer. |
| [setValidation](#setvalidation)(ValidationMode) | Sets a value indicating the level of validation applied when loading a file. |
| [toString](#tostring)() |  |
| static [to_WriteSettings](#to_writesettings)(ValidationMode) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### WriteSettings() {#constructor}

Initializes a new instance of the WriteSettings class.

### WriteSettings(WriteSettings) {#constructor_1}

Initializes a new instance of the WriteSettings class.

| Parameter | Type | Description |
| --- | --- | --- |
| other | WriteSettings |  |

### copyTo(WriteSettings) {#copyto}

```java
public final void copyTo(WriteSettings other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | WriteSettings |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBuffersMaxSize() {#getbuffersmaxsize}

Returns the size used to split all the resources into individual buffers.

It only has an effect when these conditions are met:

```java
public final int getBuffersMaxSize()
```

**Returns:** the size used to split all the resources into individual buffers. It only has an effect when these conditions are met:

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getImageWriting() {#getimagewriting}

Returns a value indicating how to write the images of the model.

```java
public final ResourceWriteMode getImageWriting()
```

**Returns:** a value indicating how to write the images of the model.

### getJsonIndented() {#getjsonindented}

Returns a value indicating whether the JSON formatting will include indentation.

```java
public final boolean getJsonIndented()
```

**Returns:** a value indicating whether the JSON formatting will include indentation.

### getJsonPostprocessor() {#getjsonpostprocessor}

Returns the callback used to postprocess the json text before parsing it.

```java
public final JsonFilterCallback getJsonPostprocessor()
```

**Returns:** the callback used to postprocess the json text before parsing it.

### getMergeBuffers() {#getmergebuffers}

Returns a value indicating whether to merge all the buffers in [`GlbImage`](../glbimage/) into a single buffer.

```java
public final boolean getMergeBuffers()
```

**Returns:** a value indicating whether to merge all the buffers in [`GlbImage`](../glbimage/) into a single buffer.

### getValidation() {#getvalidation}

Returns a value indicating the level of validation applied when loading a file.

```java
public final ValidationMode getValidation()
```

**Returns:** a value indicating the level of validation applied when loading a file.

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

### setBuffersMaxSize(int) {#setbuffersmaxsize}

Sets the size used to split all the resources into individual buffers.

It only has an effect when these conditions are met:

```java
public final void setBuffersMaxSize(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the size used to split all the resources into individual buffers. It only has an effect when these conditions are met: |

### setImageWriting(ResourceWriteMode) {#setimagewriting}

Sets a value indicating how to write the images of the model.

```java
public final void setImageWriting(ResourceWriteMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ResourceWriteMode | a value indicating how to write the images of the model. |

### setJsonIndented(boolean) {#setjsonindented}

Sets a value indicating whether the JSON formatting will include indentation.

```java
public final void setJsonIndented(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether the JSON formatting will include indentation. |

### setJsonPostprocessor(JsonFilterCallback) {#setjsonpostprocessor}

Sets the callback used to postprocess the json text before parsing it.

```java
public final void setJsonPostprocessor(JsonFilterCallback value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | JsonFilterCallback | the callback used to postprocess the json text before parsing it. |

### setMergeBuffers(boolean) {#setmergebuffers}

Sets a value indicating whether to merge all the buffers in [`GlbImage`](../glbimage/) into a single buffer.

```java
public final void setMergeBuffers(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether to merge all the buffers in [`GlbImage`](../glbimage/) into a single buffer. |

### setValidation(ValidationMode) {#setvalidation}

Sets a value indicating the level of validation applied when loading a file.

```java
public final void setValidation(ValidationMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ValidationMode | a value indicating the level of validation applied when loading a file. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### to_WriteSettings(ValidationMode) {#to_writesettings}

```java
public static WriteSettings to_WriteSettings(ValidationMode vmode)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vmode | ValidationMode |  |

**Returns:** [WriteSettings](../../../com.aspose.cad.fileformats.glb/writesettings/)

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

* namespace [com.aspose.cad.fileformats.glb](../../com.aspose.cad.fileformats.glb/)
* assembly [Aspose.CAD](../../)

