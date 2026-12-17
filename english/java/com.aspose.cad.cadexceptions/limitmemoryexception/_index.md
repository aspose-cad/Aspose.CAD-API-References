---
title: "LimitMemoryException Class"
linktitle: "LimitMemoryException"
articleTitle: "LimitMemoryException"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.cadexceptions.LimitMemoryException class. The limit memory exception. Occurs when memory usage should be reduced."
type: docs
weight: 110
url: "/java/com.aspose.cad.cadexceptions/limitmemoryexception/"
keywords: "LimitMemoryException, com.aspose.cad.cadexceptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## LimitMemoryException class

The limit memory exception. Occurs when memory usage should be reduced.

```java
public class LimitMemoryException extends com.aspose.ms.System.OutOfMemoryException
```

## Constructors

| Name | Description |
| --- | --- |
| [LimitMemoryException](#constructor)(String) | Initializes a new instance of the `LimitMemoryException` class. |
| [LimitMemoryException](#constructor_1)(String, Throwable) | Initializes a new instance of the `LimitMemoryException` class. |
| [LimitMemoryException](#constructor_2)(String, long) | Initializes a new instance of the `LimitMemoryException` class. |
| [LimitMemoryException](#constructor_3)(String, Throwable, int) | Initializes a new instance of the `LimitMemoryException` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getReduceMemoryFactor](#getreducememoryfactor)() | Returns the reduce memory factor. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setReduceMemoryFactor](#setreducememoryfactor)(long) | Sets the reduce memory factor. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### LimitMemoryException(String) {#constructor}

Initializes a new instance of the `LimitMemoryException` class.

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | The exception message. |

### LimitMemoryException(String, Throwable) {#constructor_1}

Initializes a new instance of the `LimitMemoryException` class.

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | The exception message. |
| innerException | Throwable | The inner exception. |

### LimitMemoryException(String, long) {#constructor_2}

Initializes a new instance of the `LimitMemoryException` class.

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | The exception message. |
| reduceMemoryFactor | long | The reduce memory factor. |

### LimitMemoryException(String, Throwable, int) {#constructor_3}

Initializes a new instance of the `LimitMemoryException` class.

| Parameter | Type | Description |
| --- | --- | --- |
| message | String | The exception message. |
| innerException | Throwable | The inner exception. |
| reduceMemoryFactor | int | The reduce memory factor. |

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

### getReduceMemoryFactor() {#getreducememoryfactor}

Returns the reduce memory factor.

The reduce memory factor.

```java
public long getReduceMemoryFactor()
```

**Returns:** the reduce memory factor.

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

### setReduceMemoryFactor(long) {#setreducememoryfactor}

Sets the reduce memory factor.

The reduce memory factor.

```java
public void setReduceMemoryFactor(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | the reduce memory factor. |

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

* namespace [com.aspose.cad.cadexceptions](../../com.aspose.cad.cadexceptions/)
* assembly [Aspose.CAD](../../)

