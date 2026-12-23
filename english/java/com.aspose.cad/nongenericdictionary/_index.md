---
title: "NonGenericDictionary Class"
linktitle: "NonGenericDictionary"
articleTitle: "NonGenericDictionary"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.NonGenericDictionary class. Represents a non generic dictionary."
type: docs
weight: 680
url: "/java/com.aspose.cad/nongenericdictionary/"
keywords: "NonGenericDictionary, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## NonGenericDictionary class

Represents a non generic dictionary.

```java
public class NonGenericDictionary<K,V> extends com.aspose.ms.System.Collections.Generic.Dictionary<K,V>
```

## Constructors

| Name | Description |
| --- | --- |
| [NonGenericDictionary](#constructor)(IGenericEqualityComparer&lt;K&gt;) | Initializes a new instance of the `NonGenericDictionary` class. |
| [NonGenericDictionary](#constructor_1)() | Initializes a new instance of the NonGenericDictionary class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getKeysTyped](#getkeystyped)() | Returns the strongly typed collection of keys. |
| [getValuesTyped](#getvaluestyped)() | Returns the strongly typed values collection. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### NonGenericDictionary(IGenericEqualityComparer&lt;K&gt;) {#constructor}

Initializes a new instance of the `NonGenericDictionary` class.

| Parameter | Type | Description |
| --- | --- | --- |
| comparer | IGenericEqualityComparer<K> | The dictionary to use. |

### NonGenericDictionary() {#constructor_1}

Initializes a new instance of the NonGenericDictionary class.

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

### getKeysTyped() {#getkeystyped}

Returns the strongly typed collection of keys.

```java
public com.aspose.ms.System.Collections.Generic.IGenericCollection<K> getKeysTyped()
```

**Returns:** The strongly typed keys collection.

### getValuesTyped() {#getvaluestyped}

Returns the strongly typed values collection.

```java
public com.aspose.ms.System.Collections.Generic.IGenericCollection<V> getValuesTyped()
```

**Returns:** The strongly typed values collection.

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

