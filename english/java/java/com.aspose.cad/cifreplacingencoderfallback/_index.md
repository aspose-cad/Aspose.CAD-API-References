---
title: "CifReplacingEncoderFallback Class"
linktitle: "CifReplacingEncoderFallback"
articleTitle: "CifReplacingEncoderFallback"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.CifReplacingEncoderFallback class. Encoder fallback that replaces out of codepage characters with CIF sequence"
type: docs
weight: 60
url: "/java/com.aspose.cad/cifreplacingencoderfallback/"
keywords: "CifReplacingEncoderFallback, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CifReplacingEncoderFallback class

Encoder fallback that replaces out of codepage characters with CIF sequence

```java
public class CifReplacingEncoderFallback extends com.aspose.ms.System.Text.EncoderFallback
```

## Constructors

| Name | Description |
| --- | --- |
| [CifReplacingEncoderFallback](#constructor)() | Initializes a new instance of the CifReplacingEncoderFallback class. |

## Methods

| Name | Description |
| --- | --- |
| [createFallbackBuffer](#createfallbackbuffer)() | Creates the actual fallback buffer |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getMaxCharCount](#getmaxcharcount)() | For surrogate pair of two UTF-16 characters that are encoded as two consequent CIF entries in AutoCAD format (slash-escaped) it is 14, so we return 14 |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CifReplacingEncoderFallback() {#constructor}

Initializes a new instance of the CifReplacingEncoderFallback class.

### createFallbackBuffer() {#createfallbackbuffer}

Creates the actual fallback buffer

```java
public com.aspose.ms.System.Text.EncoderFallbackBuffer createFallbackBuffer()
```

**Returns:** Fallback buffer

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

### getMaxCharCount() {#getmaxcharcount}

For surrogate pair of two UTF-16 characters that are encoded as two consequent CIF entries in AutoCAD format (slash-escaped) it is 14, so we return 14

```java
public int getMaxCharCount()
```

**Returns:** for surrogate pair of two UTF-16 characters that are encoded as two consequent CIF entries in AutoCAD format (slash-escaped) it is 14, so we return 14.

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

