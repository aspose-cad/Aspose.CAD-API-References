---
title: "JavaDictionary Class"
linktitle: "JavaDictionary"
articleTitle: "JavaDictionary"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadobjects.JavaDictionary class. Created by Yevgeniy on 05.12.2016."
type: docs
weight: 1510
url: "/java/com.aspose.cad.fileformats.cad.cadobjects/javadictionary/"
keywords: "JavaDictionary, com.aspose.cad.fileformats.cad.cadobjects, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## JavaDictionary class

Created by Yevgeniy on 05.12.2016.

```java
public class JavaDictionary<TKey,TValue> implements com.aspose.ms.System.Collections.Generic.IGenericDictionary<TKey,TValue>
```

## Constructors

| Name | Description |
| --- | --- |
| [JavaDictionary](#constructor)() | Initializes a new instance of the JavaDictionary class. |
| [JavaDictionary](#constructor_1)(HashMap&lt;TKey,TValue&gt;) | Initializes a new instance of the JavaDictionary class. |
| [JavaDictionary](#constructor_2)(Map&lt;TKey,TValue&gt;) | Initializes a new instance of the JavaDictionary class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(TKey, TValue) |  |
| [addItem](#additem)(KeyValuePair&lt;TKey,TValue&gt;) |  |
| [addItem](#additem_1)(TKey, TValue) |  |
| [clear](#clear)() |  |
| [containsItem](#containsitem)(KeyValuePair&lt;TKey,TValue&gt;) |  |
| [containsKey](#containskey)(TKey) |  |
| [copyToTArray](#copytotarray)(KeyValuePair&lt;TKey,TValue&gt;[], int) |  |
| [equals](#equals)(Object) |  |
| [get](#get)() |  |
| [get](#get_1)(TKey) |  |
| [getClass](#getclass)() |  |
| [getKeys](#getkeys)() |  |
| [getValues](#getvalues)() |  |
| [get_Item](#get_item)(TKey) |  |
| [hashCode](#hashcode)() |  |
| [isReadOnly](#isreadonly)() |  |
| [iterator](#iterator)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [removeItem](#removeitem)(KeyValuePair&lt;TKey,TValue&gt;) |  |
| [removeItemByKey](#removeitembykey)(TKey) |  |
| [set](#set)(TKey, TValue) |  |
| [set_Item](#set_item)(TKey, TValue) |  |
| [size](#size)() |  |
| [toString](#tostring)() |  |
| [tryGetValue](#trygetvalue)(TKey, Object[]) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### JavaDictionary() {#constructor}

Initializes a new instance of the JavaDictionary class.

### JavaDictionary(HashMap&lt;TKey,TValue&gt;) {#constructor_1}

Initializes a new instance of the JavaDictionary class.

| Parameter | Type | Description |
| --- | --- | --- |
| list | HashMap<TKey,TValue> |  |

### JavaDictionary(Map&lt;TKey,TValue&gt;) {#constructor_2}

Initializes a new instance of the JavaDictionary class.

| Parameter | Type | Description |
| --- | --- | --- |
| _map | Map<TKey,TValue> |  |

### add(TKey, TValue) {#add}

```java
public void add(TKey tKey, TValue tValue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tKey | TKey |  |
| tValue | TValue |  |

### addItem(KeyValuePair&lt;TKey,TValue&gt;) {#additem}

```java
public void addItem(com.aspose.ms.System.Collections.Generic.KeyValuePair<TKey,TValue> item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | KeyValuePair<TKey,TValue> |  |

### addItem(TKey, TValue) {#additem_1}

```java
public void addItem(TKey tKey, TValue tValue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tKey | TKey |  |
| tValue | TValue |  |

### clear() {#clear}

```java
public void clear()
```

### containsItem(KeyValuePair&lt;TKey,TValue&gt;) {#containsitem}

```java
public boolean containsItem(com.aspose.ms.System.Collections.Generic.KeyValuePair<TKey,TValue> item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | KeyValuePair<TKey,TValue> |  |

**Returns:** boolean

### containsKey(TKey) {#containskey}

```java
public boolean containsKey(TKey tKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tKey | TKey |  |

**Returns:** boolean

### copyToTArray(KeyValuePair&lt;TKey,TValue&gt;[], int) {#copytotarray}

```java
public void copyToTArray(com.aspose.ms.System.Collections.Generic.KeyValuePair<TKey,TValue>[] array, int arrayIndex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| array | KeyValuePair<TKey,TValue>[] |  |
| arrayIndex | int |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### get() {#get}

```java
public HashMap<TKey,TValue> get()
```

**Returns:** [HashMap](https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html)<TKey, TValue>

### get(TKey) {#get_1}

```java
public TValue get(TKey tKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tKey | TKey |  |

**Returns:** TValue

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getKeys() {#getkeys}

```java
public com.aspose.ms.System.Collections.Generic.IGenericCollection<TKey> getKeys()
```

**Returns:** IGenericCollection<TKey>

### getValues() {#getvalues}

```java
public com.aspose.ms.System.Collections.Generic.IGenericCollection<TValue> getValues()
```

**Returns:** IGenericCollection<TValue>

### get_Item(TKey) {#get_item}

```java
public TValue get_Item(TKey tKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tKey | TKey |  |

**Returns:** TValue

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isReadOnly() {#isreadonly}

```java
public boolean isReadOnly()
```

**Returns:** boolean

### iterator() {#iterator}

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerator<com.aspose.ms.System.Collections.Generic.KeyValuePair<TKey,TValue>> iterator()
```

**Returns:** IGenericEnumerator<KeyValuePair<TKey, TValue>>

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### removeItem(KeyValuePair&lt;TKey,TValue&gt;) {#removeitem}

```java
public boolean removeItem(com.aspose.ms.System.Collections.Generic.KeyValuePair<TKey,TValue> item)
```

| Parameter | Type | Description |
| --- | --- | --- |
| item | KeyValuePair<TKey,TValue> |  |

**Returns:** boolean

### removeItemByKey(TKey) {#removeitembykey}

```java
public boolean removeItemByKey(TKey tKey)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tKey | TKey |  |

**Returns:** boolean

### set(TKey, TValue) {#set}

```java
public void set(TKey tKey, TValue tValue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tKey | TKey |  |
| tValue | TValue |  |

### set_Item(TKey, TValue) {#set_item}

```java
public void set_Item(TKey tKey, TValue tValue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tKey | TKey |  |
| tValue | TValue |  |

### size() {#size}

```java
public int size()
```

**Returns:** int

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### tryGetValue(TKey, Object[]) {#trygetvalue}

```java
public boolean tryGetValue(TKey tKey, Object[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| tKey | TKey |  |
| value | Object[] |  |

**Returns:** boolean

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

* namespace [com.aspose.cad.fileformats.cad.cadobjects](../../com.aspose.cad.fileformats.cad.cadobjects/)
* assembly [Aspose.CAD](../../)

