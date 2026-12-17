---
title: "CadLineTypesDictionary Class"
linktitle: "CadLineTypesDictionary"
articleTitle: "CadLineTypesDictionary"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.CadLineTypesDictionary class. Represents dictionary with types of lines."
type: docs
weight: 150
url: "/java/com.aspose.cad.fileformats.cad/cadlinetypesdictionary/"
keywords: "CadLineTypesDictionary, com.aspose.cad.fileformats.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadLineTypesDictionary class

Represents dictionary with types of lines.

```java
public class CadLineTypesDictionary extends NonGenericDictionary<String,CadLineTypeTableObject> implements com.aspose.ms.System.ICloneable, com.aspose.cad_internal.dxf.core.fileformats.cad.ICadSymbolTableGroupCodes
```

## Constructors

| Name | Description |
| --- | --- |
| [CadLineTypesDictionary](#constructor)() | Initializes a new instance of the `CadLineTypesDictionary` class. |

## Methods

| Name | Description |
| --- | --- |
| [add](#add)(String, CadLineTypeTableObject) | Adds a `CadLineTypeTableObject` to the dictionary. |
| [deepClone](#deepclone)() | Clones the dictionary. |
| [equals](#equals)(Object) |  |
| [getCadSymbolTableGroupCodes](#getcadsymboltablegroupcodes)() | Returns the cad symbol table group codes. |
| [getClass](#getclass)() |  |
| [getKeysTyped](../../com.aspose.cad/nongenericdictionary/#getkeystyped)() | Returns the strongly typed collection of keys. |
| [getValuesTyped](../../com.aspose.cad/nongenericdictionary/#getvaluestyped)() | Returns the strongly typed values collection. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [remove](#remove)(String) | Removes the [`CadLineTypeTableObject`](../../com.aspose.cad.fileformats.cad.cadtables/cadlinetypetableobject/) with the specified key. |
| [setCadSymbolTableGroupCodes](#setcadsymboltablegroupcodes)(CadSymbolTableGroupCodes) | Sets the cad symbol table group codes. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadLineTypesDictionary() {#constructor}

Initializes a new instance of the [`CadLineTypesDictionary`](../cadlinetypesdictionary/) class.

### add(String, CadLineTypeTableObject) {#add}

Adds a `CadLineTypeTableObject` to the dictionary.

```java
public void add(String key, CadLineTypeTableObject value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | String | The `CadLineTypeTableObject` key. |
| value | CadLineTypeTableObject | The `CadLineTypeTableObject` to add. |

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

### getCadSymbolTableGroupCodes() {#getcadsymboltablegroupcodes}

Returns the cad symbol table group codes.

```java
public final CadSymbolTableGroupCodes getCadSymbolTableGroupCodes()
```

**Returns:** The cad symbol table group codes.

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

Removes the [`CadLineTypeTableObject`](../../com.aspose.cad.fileformats.cad.cadtables/cadlinetypetableobject/) with the specified key.

```java
public boolean remove(String key)
```

| Parameter | Type | Description |
| --- | --- | --- |
| key | String | The [`CadLineTypeTableObject`](../../com.aspose.cad.fileformats.cad.cadtables/cadlinetypetableobject/) key to remove. |

**Returns:** `true` if the element is successfully removed; otherwise, false. This method also returns false if was not found in the dictionary.

### setCadSymbolTableGroupCodes(CadSymbolTableGroupCodes) {#setcadsymboltablegroupcodes}

Sets the cad symbol table group codes.

```java
public final void setCadSymbolTableGroupCodes(CadSymbolTableGroupCodes value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | CadSymbolTableGroupCodes | The cad symbol table group codes. |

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

