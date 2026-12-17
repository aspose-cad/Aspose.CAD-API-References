---
title: "TimeProvider Class"
linktitle: "TimeProvider"
articleTitle: "TimeProvider"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.timeprovision.TimeProvider class. Class that provides time to internal facilities, controlled via TimeProviderContext"
type: docs
weight: 30
url: "/java/com.aspose.cad.timeprovision/timeprovider/"
keywords: "TimeProvider, com.aspose.cad.timeprovision, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TimeProvider class

Class that provides time to internal facilities, controlled via TimeProviderContext

```java
public final class TimeProvider
```

## Constructors

| Name | Description |
| --- | --- |
| [TimeProvider](#constructor)() | Initializes a new instance of the TimeProvider class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| static [getDateTime](#getdatetime)() | Returns requested DateTime to internal faciliites |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [reset](#reset)() | Resets to default provider. |
| static [setProvider](#setprovider)(ITimeProvider) | Sets the actual time provider servide |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### TimeProvider() {#constructor}

Initializes a new instance of the TimeProvider class.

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

### getDateTime() {#getdatetime}

Returns requested DateTime to internal faciliites

```java
public static com.aspose.ms.System.DateTime getDateTime()
```

**Returns:** the date and time supplied by the active provider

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

### reset() {#reset}

Resets to default provider.

```java
public static void reset()
```

### setProvider(ITimeProvider) {#setprovider}

Sets the actual time provider servide

```java
public static void setProvider(ITimeProvider prov)
```

| Parameter | Type | Description |
| --- | --- | --- |
| prov | ITimeProvider | Provider |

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

* namespace [com.aspose.cad.timeprovision](../../com.aspose.cad.timeprovision/)
* assembly [Aspose.CAD](../../)

