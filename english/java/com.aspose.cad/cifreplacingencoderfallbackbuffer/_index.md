---
title: "CifReplacingEncoderFallbackBuffer Class"
linktitle: "CifReplacingEncoderFallbackBuffer"
articleTitle: "CifReplacingEncoderFallbackBuffer"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.CifReplacingEncoderFallbackBuffer class. The replacing encoder fallback buffer that actually does the replacement work"
type: docs
weight: 70
url: "/java/com.aspose.cad/cifreplacingencoderfallbackbuffer/"
keywords: "CifReplacingEncoderFallbackBuffer, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CifReplacingEncoderFallbackBuffer class

The replacing encoder fallback buffer that actually does the replacement work

```java
public class CifReplacingEncoderFallbackBuffer extends com.aspose.ms.System.Text.EncoderFallbackBuffer
```

## Constructors

| Name | Description |
| --- | --- |
| [CifReplacingEncoderFallbackBuffer](#constructor)() | Initializes a new instance of the CifReplacingEncoderFallbackBuffer class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [fallback](#fallback)(char, int) | Called when a single-char character out of output codepage is encountered. |
| [fallback](#fallback_1)(char, char, int) | Called when a surrogate pair of characters out of output codepage is encountered |
| [getClass](#getclass)() |  |
| [getNextChar](#getnextchar)() | Returns next replacement char |
| [getRemaining](#getremaining)() | Count of remaining characters in replacement buffer. |
| [hashCode](#hashcode)() |  |
| [movePrevious](#moveprevious)() | Rewinds position in the replacement buffer by one |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CifReplacingEncoderFallbackBuffer() {#constructor}

Initializes a new instance of the CifReplacingEncoderFallbackBuffer class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### fallback(char, int) {#fallback}

Called when a single-char character out of output codepage is encountered.

```java
public boolean fallback(char charUnknown, int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| charUnknown | char | Out of codepage character. |
| index | int | Index of character in the input string. |

**Returns:** `true` if we do replace, false if not.

### fallback(char, char, int) {#fallback_1}

Called when a surrogate pair of characters out of output codepage is encountered

```java
public boolean fallback(char charUnknownHigh, char charUnknownLow, int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| charUnknownHigh | char | Out of codepage character - high surrogate |
| charUnknownLow | char | Out of codepage character - low surrogate |
| index | int | Index of character in the input string |

**Returns:** `true` if we do replace, false if not

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getNextChar() {#getnextchar}

Returns next replacement char

```java
public char getNextChar()
```

**Returns:** Replacement char

### getRemaining() {#getremaining}

Count of remaining characters in replacement buffer.

```java
public int getRemaining()
```

**Returns:** count of remaining characters in replacement buffer.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### movePrevious() {#moveprevious}

Rewinds position in the replacement buffer by one

```java
public boolean movePrevious()
```

**Returns:** `true` if successful, false if cannot rewind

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

