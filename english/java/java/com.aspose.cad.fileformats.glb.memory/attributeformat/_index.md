---
title: "AttributeFormat Class"
linktitle: "AttributeFormat"
articleTitle: "AttributeFormat"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.memory.AttributeFormat class. Defines the formatting in which a byte sequence can be encoded/decoded to attribute elements."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.glb.memory/attributeformat/"
keywords: "AttributeFormat, com.aspose.cad.fileformats.glb.memory, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## AttributeFormat class

Defines the formatting in which a byte sequence can be encoded/decoded to attribute elements.

```java
public final class AttributeFormat extends com.aspose.ms.lang.Struct<AttributeFormat> implements com.aspose.ms.System.IEquatable<AttributeFormat>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [AttributeFormat](#constructor)() | Initializes a new instance of the AttributeFormat class. |
| [AttributeFormat](#constructor_1)(EncodingType) | Initializes a new instance of the AttributeFormat class. |
| [AttributeFormat](#constructor_2)(DimensionType) | Initializes a new instance of the AttributeFormat class. |
| [AttributeFormat](#constructor_3)(DimensionType, EncodingType) | Initializes a new instance of the AttributeFormat class. |
| [AttributeFormat](#constructor_4)(DimensionType, EncodingType, boolean) | Initializes a new instance of the AttributeFormat class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(AttributeFormat) |  |
| static [areEqual](#areequal)(AttributeFormat, AttributeFormat) |  |
| [clone](#clone)() |  |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(AttributeFormat) |  |
| [getByteSizePadded](#getbytesizepadded)() |  |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [op_Equality](#op_equality)(AttributeFormat, AttributeFormat) |  |
| static [op_Inequality](#op_inequality)(AttributeFormat, AttributeFormat) |  |
| [toString](#tostring)() |  |
| static [to_AttributeFormat](#to_attributeformat)(EncodingType) |  |
| static [to_AttributeFormat](#to_attributeformat_1)(DimensionType) |  |
| static [to_AttributeFormat](#to_attributeformat_2)(AttributeFormatTuple) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| ByteSize |  |
| Dimensions |  |
| Encoding |  |
| Normalized |  |

### AttributeFormat() {#constructor}

Initializes a new instance of the AttributeFormat class.

### AttributeFormat(EncodingType) {#constructor_1}

Initializes a new instance of the AttributeFormat class.

| Parameter | Type | Description |
| --- | --- | --- |
| enc | EncodingType |  |

### AttributeFormat(DimensionType) {#constructor_2}

Initializes a new instance of the AttributeFormat class.

| Parameter | Type | Description |
| --- | --- | --- |
| dim | DimensionType |  |

### AttributeFormat(DimensionType, EncodingType) {#constructor_3}

Initializes a new instance of the AttributeFormat class.

| Parameter | Type | Description |
| --- | --- | --- |
| dim | DimensionType |  |
| enc | EncodingType |  |

### AttributeFormat(DimensionType, EncodingType, boolean) {#constructor_4}

Initializes a new instance of the AttributeFormat class.

| Parameter | Type | Description |
| --- | --- | --- |
| dim | DimensionType |  |
| enc | EncodingType |  |
| nrm | boolean |  |

### Clone() {#clone}

```java
public AttributeFormat Clone()
```

**Returns:** [AttributeFormat](../../../com.aspose.cad.fileformats.glb.memory/attributeformat/)

### CloneTo(AttributeFormat) {#cloneto}

```java
public void CloneTo(AttributeFormat that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | AttributeFormat |  |

### areEqual(AttributeFormat, AttributeFormat) {#areequal}

```java
public static boolean areEqual(AttributeFormat a, AttributeFormat b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | AttributeFormat |  |
| b | AttributeFormat |  |

**Returns:** boolean

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### equals(AttributeFormat) {#equals_1}

```java
public final boolean equals(AttributeFormat other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | AttributeFormat |  |

**Returns:** boolean

### getByteSizePadded() {#getbytesizepadded}

```java
public final int getByteSizePadded()
```

**Returns:** int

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

### op_Equality(AttributeFormat, AttributeFormat) {#op_equality}

```java
public static boolean op_Equality(AttributeFormat a, AttributeFormat b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | AttributeFormat |  |
| b | AttributeFormat |  |

**Returns:** boolean

### op_Inequality(AttributeFormat, AttributeFormat) {#op_inequality}

```java
public static boolean op_Inequality(AttributeFormat a, AttributeFormat b)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | AttributeFormat |  |
| b | AttributeFormat |  |

**Returns:** boolean

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### to_AttributeFormat(EncodingType) {#to_attributeformat}

```java
public static AttributeFormat to_AttributeFormat(EncodingType enc)
```

| Parameter | Type | Description |
| --- | --- | --- |
| enc | EncodingType |  |

**Returns:** [AttributeFormat](../../../com.aspose.cad.fileformats.glb.memory/attributeformat/)

### to_AttributeFormat(DimensionType) {#to_attributeformat_1}

```java
public static AttributeFormat to_AttributeFormat(DimensionType dim)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dim | DimensionType |  |

**Returns:** [AttributeFormat](../../../com.aspose.cad.fileformats.glb.memory/attributeformat/)

### to_AttributeFormat(AttributeFormatTuple) {#to_attributeformat_2}

```java
public static AttributeFormat to_AttributeFormat(AttributeFormatTuple fmt)
```

| Parameter | Type | Description |
| --- | --- | --- |
| fmt | AttributeFormatTuple |  |

**Returns:** [AttributeFormat](../../../com.aspose.cad.fileformats.glb.memory/attributeformat/)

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

* namespace [com.aspose.cad.fileformats.glb.memory](../../com.aspose.cad.fileformats.glb.memory/)
* assembly [Aspose.CAD](../../)

