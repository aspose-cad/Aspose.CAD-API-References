---
title: "CadGroupCodeTypes Enum"
linktitle: "CadGroupCodeTypes"
articleTitle: "CadGroupCodeTypes"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadconsts.CadGroupCodeTypes enum. Cad group code value types"
type: docs
weight: 170
url: "/java/com.aspose.cad.fileformats.cad.cadconsts/cadgroupcodetypes/"
product_version: "26.10"
---
## CadGroupCodeTypes enumeration

Cad group code value types

```java
public enum CadGroupCodeTypes extends Enum<CadGroupCodeTypes>
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| Unknown |  | Unknown group |
| StringEx |  | String (with the introduction of extended symbol names in AutoCAD 2000, the 255-character limit has been increased to 2049 single-byte characters not including the newline at the end of the line) |
| String255 |  | String (255-character maximum; less for Unicode strings) |
| StringHexHandle |  | String representing hexadecimal (hex) handle value |
| ArbitraryText |  | Arbitrary text string |
| StringHexBinaryChunk |  | String representing hex value of binary chunk |
| String |  | String value |
| Comment |  | Comment (string) |
| StringHexIds |  | String representing hex object IDs |
| DoublePrecision3DPoint |  | Double precision 3D point value |
| DoublePrecisionFloat |  | Double precision floating-point value |
| DoublePrecisionScalarFloat |  | Double precision scalar floating-point value |
| Int16 |  | 16-bit integer value |
| Int32 |  | 32-bit integer value |
| Int64 |  | 64-bit integer value |
| Long |  | Long value (32 bit) |
| BooleanFlag |  | Boolean flag value |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| static [valueOf](#valueof)(String) | Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| static [values](#values)() | Returns an array containing the constants of this enum type, in the order they are declared. This method may be used to iterate over the constants as follows: |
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

### valueOf(String) {#valueof}

Returns the enum constant of this type with the specified name.
The string must match exactly an identifier used to declare an
enum constant in this type. (Extraneous whitespace characters are
not permitted.)

```java
public static CadGroupCodeTypes valueOf(String name)
```

| Parameter | Type | Description |
| --- | --- | --- |
| name | String | the name of the enum constant to be returned. |

**Returns:** the enum constant with the specified name

| Exception | Condition |
| --- | --- |
| [IllegalArgumentException](https://docs.oracle.com/javase/8/docs/api/java/lang/IllegalArgumentException.html) | if this enum type has no constant with the specified name |
| [NullPointerException](https://docs.oracle.com/javase/8/docs/api/java/lang/NullPointerException.html) | if the argument is null |

### values() {#values}

Returns an array containing the constants of this enum type, in
the order they are declared. This method may be used to iterate
over the constants as follows:

```java
public static CadGroupCodeTypes[] values()
```

**Returns:** an array containing the constants of this enum type, in the order they are declared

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

* namespace [com.aspose.cad.fileformats.cad.cadconsts](../../com.aspose.cad.fileformats.cad.cadconsts/)
* assembly [Aspose.CAD](../../)

