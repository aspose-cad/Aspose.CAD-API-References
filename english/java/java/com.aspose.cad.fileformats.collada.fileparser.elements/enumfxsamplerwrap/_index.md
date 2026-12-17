---
title: "EnumFxSamplerWrap Class"
linktitle: "EnumFxSamplerWrap"
articleTitle: "EnumFxSamplerWrap"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.EnumFxSamplerWrap class. The enumeration FX sampler wrap."
type: docs
weight: 360
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/enumfxsamplerwrap/"
keywords: "EnumFxSamplerWrap, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## EnumFxSamplerWrap class

The enumeration FX sampler wrap.

```java
public final class EnumFxSamplerWrap
```

## Constructors

| Name | Description |
| --- | --- |
| [EnumFxSamplerWrap](#constructor)() | Initializes a new instance of the EnumFxSamplerWrap class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static BORDER | The border. Much like clamp except texture coordinates outside the range [0.0, 1.0] are set to the border color. |
| static CLAMP | The clamp. Same as CLAMP_TO_EDGE. Texture coordinates reaching or exceeding the range [0.0, 1.0] are set just within 0.0 or 1.0 so that the boarder is not sampled. |
| static MIRROR | The mirror. Texture is flipped at every integer junction. For u values between 0 and 1, for example, the texture is addressed normally; between 1 and 2, the texture is flipped (mirrored); between 2 and 3, the texture is normal again; and so on. |
| static MIRROR_ONCE | The mirror once. Takes the absolute value of the texture coordinate (thus, mirroring around 0), and then clamps to the maximum value. |
| static WRAP | The wrap. Tile the texture at every integer junction. For example, for u values between 0 and 3, the texture is repeated three times; no mirroring is performed. |

### EnumFxSamplerWrap() {#constructor}

Initializes a new instance of the EnumFxSamplerWrap class.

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

* namespace [com.aspose.cad.fileformats.collada.fileparser.elements](../../com.aspose.cad.fileformats.collada.fileparser.elements/)
* assembly [Aspose.CAD](../../)

