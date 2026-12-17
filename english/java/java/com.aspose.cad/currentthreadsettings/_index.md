---
title: "CurrentThreadSettings Class"
linktitle: "CurrentThreadSettings"
articleTitle: "CurrentThreadSettings"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.CurrentThreadSettings class. Auxiliary class that allows to define default Locale for current thread"
type: docs
weight: 200
url: "/java/com.aspose.cad/currentthreadsettings/"
keywords: "CurrentThreadSettings, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CurrentThreadSettings class

Auxiliary class that allows to define default Locale for current thread

```java
public final class CurrentThreadSettings
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| static [getDefaultEncoding](#getdefaultencoding)() |  |
| static [getLocale](#getlocale)() | Returns default Locale for current thread. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [setDefaultEncoding](#setdefaultencoding)(String) |  |
| static [setLocale](#setlocale)(String) | Sets default Locale for current thread. |
| static [setLocale](#setlocale_1)(Locale) | Sets default Locale for current thread. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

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

### getDefaultEncoding() {#getdefaultencoding}

```java
public static Charset getDefaultEncoding()
```

**Returns:** Charset

### getLocale() {#getlocale}

Returns default Locale for current thread.

```java
public static Locale getLocale()
```

**Returns:** the default Locale for current thread.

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

### setDefaultEncoding(String) {#setdefaultencoding}

```java
public static void setDefaultEncoding(String enc)
```

| Parameter | Type | Description |
| --- | --- | --- |
| enc | String |  |

### setLocale(String) {#setlocale}

Sets default Locale for current thread.

```java
public static void setLocale(String localeName)
```

| Parameter | Type | Description |
| --- | --- | --- |
| localeName | String | the default Locale for current thread. |

| Exception | Condition |
| --- | --- |
| [FrameworkException](../../../com.aspose.cad.cadexceptions/frameworkexception/) | if locale with name `localeName` does not supported. |

### setLocale(Locale) {#setlocale_1}

Sets default Locale for current thread.

```java
public static void setLocale(Locale locale)
```

| Parameter | Type | Description |
| --- | --- | --- |
| locale | Locale | the default Locale for current thread. |

| Exception | Condition |
| --- | --- |
| [FrameworkException](../../../com.aspose.cad.cadexceptions/frameworkexception/) | if `locale` does not supported. |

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

