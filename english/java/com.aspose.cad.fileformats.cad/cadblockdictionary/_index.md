---
title: "CadBlockDictionary Class"
linktitle: "CadBlockDictionary"
articleTitle: "CadBlockDictionary"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.CadBlockDictionary class. CAD blocks collection"
type: docs
weight: 50
url: "/java/com.aspose.cad.fileformats.cad/cadblockdictionary/"
keywords: "CadBlockDictionary, com.aspose.cad.fileformats.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadBlockDictionary class

CAD blocks collection

```java
public class CadBlockDictionary extends NonGenericDictionary<String,CadBlockEntity> implements com.aspose.ms.System.ICloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [CadBlockDictionary](#constructor)() | Initializes a new instance of the `CadBlockDictionary` class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(String, CadBlockEntity) | Adds a `CadBlockEntity` to the dictionary. |
| [deepClone](#deepclone)() | Clones the dictionary. |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getKeysTyped](../../com.aspose.cad/nongenericdictionary/#getkeystyped)() | Returns the strongly typed collection of keys. |
| [getValuesTyped](../../com.aspose.cad/nongenericdictionary/#getvaluestyped)() | Returns the strongly typed values collection. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [remove](#remove)(String) | Removes the [`CadBlockEntity`](../../com.aspose.cad.fileformats.cad.cadobjects/cadblockentity/) with the specified key. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadBlockDictionary() {#constructor}

Initializes a new instance of the [`CadBlockDictionary`](../cadblockdictionary/) class.

### add(String, CadBlockEntity) {#add}

Adds a `CadBlockEntity` to the dictionary.

```java
public void add(String key, CadBlockEntity value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | String | The `CadBlockEntity` key. |
| value | CadBlockEntity | The `CadBlockEntity` to add. |

### deepClone() {#deepclone}

Clones the dictionary.

```java
public Object deepClone()
```

**Returns:** A new object that is a shallow copy of this instance.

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

### remove(String) {#remove}

Removes the [`CadBlockEntity`](../../com.aspose.cad.fileformats.cad.cadobjects/cadblockentity/) with the specified key.

```java
public boolean remove(String key)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | String | The [`CadBlockEntity`](../../com.aspose.cad.fileformats.cad.cadobjects/cadblockentity/) key to remove. |

**Returns:** `true` if the element is successfully removed; otherwise, false. This method also returns false if was not found in the dictionary.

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

* class [NonGenericDictionary](../../com.aspose.cad/nongenericdictionary/)
* namespace [com.aspose.cad.fileformats.cad](../../com.aspose.cad.fileformats.cad/)
* assembly [Aspose.CAD](../../)

