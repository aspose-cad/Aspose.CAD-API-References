---
title: "CadLayoutDictionary Class"
linktitle: "CadLayoutDictionary"
articleTitle: "CadLayoutDictionary"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.CadLayoutDictionary class. Represents the named layouts stored in a CAD drawing. The dictionary contains model-space and paper..."
type: docs
weight: 140
url: "/java/com.aspose.cad.fileformats.cad/cadlayoutdictionary/"
keywords: "CadLayoutDictionary, com.aspose.cad.fileformats.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadLayoutDictionary class

Represents the named layouts stored in a CAD drawing.

The dictionary contains model-space and paper-space layouts and provides
strongly typed access to [`CadLayout`](../../com.aspose.cad.fileformats.cad.cadobjects/cadlayout/) values. The inherited no-argument
constructor creates an empty dictionary.

```java
public class CadLayoutDictionary extends NonGenericDictionary<String,CadLayout> implements com.aspose.ms.System.ICloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [CadLayoutDictionary](#constructor)() | Initializes a new instance of the CadLayoutDictionary class. |

## Methods

| Name | Description |
| --- | --- |
| [deepClone](#deepclone)() | Clones the dictionary. |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getKeysTyped](../../com.aspose.cad/nongenericdictionary/#getkeystyped)() | Returns the strongly typed collection of keys. |
| [getValuesTyped](../../com.aspose.cad/nongenericdictionary/#getvaluestyped)() | Returns the strongly typed values collection. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static MODEL_SPACE_NAME | Mode layout |

### CadLayoutDictionary() {#constructor}

Initializes a new instance of the CadLayoutDictionary class.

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

