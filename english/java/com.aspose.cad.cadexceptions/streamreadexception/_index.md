---
title: "StreamReadException Class"
linktitle: "StreamReadException"
articleTitle: "StreamReadException"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.cadexceptions.StreamReadException class. The stream reading exception. Caused when stream reading failed due to incorrect offset and bytes cou..."
type: docs
weight: 140
url: "/java/com.aspose.cad.cadexceptions/streamreadexception/"
keywords: "StreamReadException, com.aspose.cad.cadexceptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StreamReadException class

The stream reading exception. Caused when stream reading failed due to incorrect offset and bytes count request.

```java
public class StreamReadException extends FrameworkException
```

## Constructors

| Name | Description |
| --- | --- |
| [StreamReadException](#constructor)(String) | Initializes a new instance of the `StreamReadException` class. |
| [StreamReadException](#constructor_1)(String, Throwable) | Initializes a new instance of the `StreamReadException` class. |
| [StreamReadException](#constructor_2)(String, Throwable, int, int) | Initializes a new instance of the `StreamReadException` class. |
| [StreamReadException](#constructor_3)(String, int, int) | Initializes a new instance of the `StreamReadException` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getActualReadCount](#getactualreadcount)() | Returns the actual read bytes count. |
| [getClass](#getclass)() |  |
| [getExpectedReadCount](#getexpectedreadcount)() | Returns the expected read bytes count. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### StreamReadException(String) {#constructor}

Initializes a new instance of the `StreamReadException` class.

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | The message. |

### StreamReadException(String, Throwable) {#constructor_1}

Initializes a new instance of the `StreamReadException` class.

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | The message. |
| innerException | Throwable | The inner exception. |

### StreamReadException(String, Throwable, int, int) {#constructor_2}

Initializes a new instance of the `StreamReadException` class.

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | The message. |
| innerException | Throwable | The inner exception. |
| expectedReadCount | int | The expected read count. |
| actualReadCount | int | The actual read count. |

### StreamReadException(String, int, int) {#constructor_3}

Initializes a new instance of the `StreamReadException` class.

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | The message. |
| expectedReadCount | int | The expected read count. |
| actualReadCount | int | The actual read count. |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getActualReadCount() {#getactualreadcount}

Returns the actual read bytes count.

```java
public int getActualReadCount()
```

**Returns:** The actual read bytes count.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getExpectedReadCount() {#getexpectedreadcount}

Returns the expected read bytes count.

```java
public int getExpectedReadCount()
```

**Returns:** The expected read bytes count.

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

* class [FrameworkException](../frameworkexception/)
* namespace [com.aspose.cad.cadexceptions](../../com.aspose.cad.cadexceptions/)
* assembly [Aspose.CAD](../../)

