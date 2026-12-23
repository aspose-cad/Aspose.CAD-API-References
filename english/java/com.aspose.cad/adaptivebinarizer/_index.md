---
title: "AdaptiveBinarizer Class"
linktitle: "AdaptiveBinarizer"
articleTitle: "AdaptiveBinarizer"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.AdaptiveBinarizer class. Performs the adaptive image binarization."
type: docs
weight: 20
url: "/java/com.aspose.cad/adaptivebinarizer/"
keywords: "AdaptiveBinarizer, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## AdaptiveBinarizer class

Performs the adaptive image binarization.

```java
public class AdaptiveBinarizer implements IImagePreprocessor
```

## Constructors

| Name | Description |
| --- | --- |
| [AdaptiveBinarizer](#constructor)() | Initializes a new instance of the AdaptiveBinarizer class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getOffset](#getoffset)() | Returns the value to subtract from mean of the window to define the binarization threshold. |
| [getWindowSize](#getwindowsize)() | Returns window size. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [preprocess](#preprocess)(byte[], int, int) | Processes the image bytes representing as array in B, G, R order. |
| [setOffset](#setoffset)(int) | Sets the value to subtract from mean of the window to define the binarization threshold. |
| [setWindowSize](#setwindowsize)(int) | Sets window size. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### AdaptiveBinarizer() {#constructor}

Initializes a new instance of the AdaptiveBinarizer class.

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

Returns the value to subtract from mean of the window to define the binarization threshold.

```java
public final int getOffset()
```

**Returns:** the value to subtract from mean of the window to define the binarization threshold.

### getWindowSize() {#getwindowsize}

Returns window size.

```java
public final int getWindowSize()
```

**Returns:** window size.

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

### preprocess(byte[], int, int) {#preprocess}

Processes the image bytes representing as array in B, G, R order.

```java
public final byte[] preprocess(byte[] image, int width, int height)
```

| Parameter | Type | Description |
| --- | --- | --- |
| image | byte[] | Image data. |
| width | int | Width of the image. |
| height | int | Height of the image. |

**Returns:** Processed array with bytes.

### setOffset(int) {#setoffset}

Sets the value to subtract from mean of the window to define the binarization threshold.

```java
public final void setOffset(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

### setWindowSize(int) {#setwindowsize}

Sets window size.

```java
public final void setWindowSize(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | The value to set. |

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

* interface [IImagePreprocessor](../iimagepreprocessor/)
* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

