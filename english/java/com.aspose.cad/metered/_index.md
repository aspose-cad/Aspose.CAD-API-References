---
title: "Metered Class"
linktitle: "Metered"
articleTitle: "Metered"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.Metered class."
type: docs
weight: 650
url: "/java/com.aspose.cad/metered/"
keywords: "Metered, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Metered class



```java
public final class Metered
```

## Constructors

| Name | Description |
| --- | --- |
| [Metered](#constructor)() | Initializes a new instance of this class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| static [getProductName](#getproductname)() | Returns product name |
| [hashCode](#hashcode)() |  |
| static [isMeteredLicensed](#ismeteredlicensed)() | Check whether metered is licensed |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setMeteredKey](#setmeteredkey)(String, String) | Sets metered public and private key |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Metered() {#constructor}

Initializes a new instance of this class.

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

### getProductName() {#getproductname}

Returns product name

```java
public static String getProductName()
```

**Returns:** Return product name

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isMeteredLicensed() {#ismeteredlicensed}

Check whether metered is licensed

```java
public static boolean isMeteredLicensed()
```

**Returns:** `true` or false

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setMeteredKey(String, String) {#setmeteredkey}

Sets metered public and private key

```java
public void setMeteredKey(String publicKey, String privateKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| publicKey | String | public key |
| privateKey | String | private key |

| Exception | Condition |
| --- | --- |
| ArgumentNullException | if publicKey is null or privateKey is null or publicKey is empty or privateKey is empty |
| InvalidOperationException | Authentication failed. |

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

