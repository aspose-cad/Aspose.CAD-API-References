---
title: "CadBinaryCodeValue Class"
linktitle: "CadBinaryCodeValue"
articleTitle: "CadBinaryCodeValue"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.CadBinaryCodeValue class. Cad binary Code Value class"
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.cad/cadbinarycodevalue/"
keywords: "CadBinaryCodeValue, com.aspose.cad.fileformats.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadBinaryCodeValue class

Cad binary Code Value class

```java
public final class CadBinaryCodeValue extends CadCodeValue
```

## Constructors

| Name | Description |
| --- | --- |
| [CadBinaryCodeValue](#constructor)(int, byte[], int) | Initializes a new instance of the `CadBinaryCodeValue` class. |
| [CadBinaryCodeValue](#constructor_1)(int, String) | Initializes a new instance of the `CadBinaryCodeValue` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(CadCodeValue) | Determines whether the specified [`CadCodeValue`](../cadcodevalue/), is equal to this instance. |
| [getAttribute](../../com.aspose.cad.fileformats.cad/cadcodevalue/#getattribute)() | Returns the attribute. |
| [getBinaryData](#getbinarydata)() | Returns the binary data. |
| [getBoolValue](#getboolvalue)() | Returns the boolean value. |
| [getClass](#getclass)() |  |
| [getCode](../../com.aspose.cad.fileformats.cad/cadcodevalue/#getcode)() | Returns the code. |
| [getData](#getdata)() | Returns the value. |
| [getDoubleValue](#getdoublevalue)() | The get double value. |
| [getIntValue](#getintvalue)() | The get integer value. |
| [getLongValue](#getlongvalue)() | The get long value. |
| [getShortValue](#getshortvalue)() | The get short value. |
| [getStringValue](../../com.aspose.cad.fileformats.cad/cadcodevalue/#getstringvalue)() | Returns the string value. |
| [getValue](../../com.aspose.cad.fileformats.cad/cadcodevalue/#getvalue)() | Returns the value. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setCode](../../com.aspose.cad.fileformats.cad/cadcodevalue/#setcode)(int) | Sets the code. |
| [setData](#setdata)(byte[]) | Sets the value. |
| [setValue](../../com.aspose.cad.fileformats.cad/cadcodevalue/#setvalue)(String) | Sets the value. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadBinaryCodeValue(int, byte[], int) {#constructor}

Initializes a new instance of the [`CadBinaryCodeValue`](../cadbinarycodevalue/) class.

| Parameter | Type | Description |
| --- | --- | --- |
| code | int | The code of the parameter. |
| data | byte[] | The value of the parameter. |
| dataCount | int |  |

### CadBinaryCodeValue(int, String) {#constructor_1}

Initializes a new instance of the `CadBinaryCodeValue` class.

| Parameter | Type | Description |
| --- | --- | --- |
| code | int | The code of the parameter. |
| value | String | The value of the parameter. |

### equals(CadCodeValue) {#equals}

Determines whether the specified [`CadCodeValue`](../cadcodevalue/), is equal to this instance.

```java
public boolean equals(CadCodeValue obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | CadCodeValue | The [`CadCodeValue`](../cadcodevalue/) to compare with this instance. |

**Returns:** `true` if the specified [`CadCodeValue`](../cadcodevalue/) is equal to this instance; otherwise, `false`.

### getBinaryData() {#getbinarydata}

Returns the binary data.

```java
public byte[] getBinaryData()
```

**Returns:** Byte array from hexadecimal data.

### getBoolValue() {#getboolvalue}

Returns the boolean value.

```java
public boolean getBoolValue()
```

**Returns:** The `boolean` value.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getData() {#getdata}

Returns the value.

```java
public byte[] getData()
```

**Returns:** The value.

### getDoubleValue() {#getdoublevalue}

The get double value.

```java
public double getDoubleValue()
```

**Returns:** The `double`.

### getIntValue() {#getintvalue}

The get integer value.

```java
public int getIntValue()
```

**Returns:** The `int`.

### getLongValue() {#getlongvalue}

The get long value.

```java
public long getLongValue()
```

**Returns:** The `long`.

### getShortValue() {#getshortvalue}

The get short value.

```java
public short getShortValue()
```

**Returns:** The `short`.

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

### setData(byte[]) {#setdata}

Sets the value.

```java
public void setData(byte[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | byte[] | The value. |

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

* class [CadCodeValue](../cadcodevalue/)
* namespace [com.aspose.cad.fileformats.cad](../../com.aspose.cad.fileformats.cad/)
* assembly [Aspose.CAD](../../)

