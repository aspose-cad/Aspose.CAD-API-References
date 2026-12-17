---
title: "ReadSettings Class"
linktitle: "ReadSettings"
articleTitle: "ReadSettings"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.ReadSettings class. Read settings and base class of `ReadContext`"
type: docs
weight: 450
url: "/java/com.aspose.cad.fileformats.glb/readsettings/"
keywords: "ReadSettings, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ReadSettings class

Read settings and base class of `ReadContext`

```java
public class ReadSettings
```

## Constructors

| Name | Description |
| --- | --- |
| [ReadSettings](#constructor)() | Initializes a new instance of the ReadSettings class. |
| [ReadSettings](#constructor_1)(ReadSettings) | Initializes a new instance of the ReadSettings class. |

## Methods

| Name | Description |
| --- | --- |
| [copyTo](#copyto)(ReadSettings) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getImageDecoder](#getimagedecoder)() | Returns the callback used to decode the textures as they're loaded. |
| [getJsonPreprocessor](#getjsonpreprocessor)() | Returns the callback used to preprocess the json text before parsing it. |
| [getValidation](#getvalidation)() | Returns a value indicating the level of validation applied when loading a file. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setImageDecoder](#setimagedecoder)(ImageDecodeCallback) | Sets the callback used to decode the textures as they're loaded. |
| [setJsonPreprocessor](#setjsonpreprocessor)(JsonFilterCallback) | Sets the callback used to preprocess the json text before parsing it. |
| [setValidation](#setvalidation)(ValidationMode) | Sets a value indicating the level of validation applied when loading a file. |
| [toString](#tostring)() |  |
| static [to_ReadSettings](#to_readsettings)(ValidationMode) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### ReadSettings() {#constructor}

Initializes a new instance of the ReadSettings class.

### ReadSettings(ReadSettings) {#constructor_1}

Initializes a new instance of the ReadSettings class.

| Parameter | Type | Description |
| --- | --- | --- |
| other | ReadSettings |  |

### copyTo(ReadSettings) {#copyto}

```java
public final void copyTo(ReadSettings other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | ReadSettings |  |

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

### getImageDecoder() {#getimagedecoder}

Returns the callback used to decode the textures as they're loaded.

```java
public final ImageDecodeCallback getImageDecoder()
```

**Returns:** the callback used to decode the textures as they're loaded.

### getJsonPreprocessor() {#getjsonpreprocessor}

Returns the callback used to preprocess the json text before parsing it.

```java
public final JsonFilterCallback getJsonPreprocessor()
```

**Returns:** the callback used to preprocess the json text before parsing it.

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

### setImageDecoder(ImageDecodeCallback) {#setimagedecoder}

Sets the callback used to decode the textures as they're loaded.

```java
public final void setImageDecoder(ImageDecodeCallback value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ImageDecodeCallback | the callback used to decode the textures as they're loaded. |

### setJsonPreprocessor(JsonFilterCallback) {#setjsonpreprocessor}

Sets the callback used to preprocess the json text before parsing it.

```java
public final void setJsonPreprocessor(JsonFilterCallback value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | JsonFilterCallback | the callback used to preprocess the json text before parsing it. |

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

### to_ReadSettings(ValidationMode) {#to_readsettings}

```java
public static ReadSettings to_ReadSettings(ValidationMode vmode)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vmode | ValidationMode |  |

**Returns:** [ReadSettings](../../../com.aspose.cad.fileformats.glb/readsettings/)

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

