---
title: "TimeProviderArtificial Class"
linktitle: "TimeProviderArtificial"
articleTitle: "TimeProviderArtificial"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.timeprovision.TimeProviderArtificial class. Time provider that provides preset time"
type: docs
weight: 40
url: "/java/com.aspose.cad.timeprovision/timeproviderartificial/"
keywords: "TimeProviderArtificial, com.aspose.cad.timeprovision, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## TimeProviderArtificial class

Time provider that provides preset time

```java
public class TimeProviderArtificial implements ITimeProvider
```

## Constructors

| Name | Description |
| --- | --- |
| [TimeProviderArtificial](#constructor)(Date, TimeProvisionType) | Creates preset time provider |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getTime](#gettime)() | A preset DateTime |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### TimeProviderArtificial(Date, TimeProvisionType) {#constructor}

Creates preset time provider

| Parameter | Type | Description |
| --- | --- | --- |
| time | Date | java.util.Date |
| type | TimeProvisionType | Whether time should be adjusted for each time call |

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

### getTime() {#gettime}

A preset DateTime

```java
public final com.aspose.ms.System.DateTime getTime()
```

**Returns:** a preset DateTime.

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

* interface [ITimeProvider](../itimeprovider/)
* namespace [com.aspose.cad.timeprovision](../../com.aspose.cad.timeprovision/)
* assembly [Aspose.CAD](../../)

