---
title: "DelimiterElement Enum"
linktitle: "DelimiterElement"
articleTitle: "DelimiterElement"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.elements.DelimiterElement enum. Delimiter Elements"
type: docs
weight: 80
url: "/java/com.aspose.cad.fileformats.cgm.elements/delimiterelement/"
product_version: "26.10"
---
## DelimiterElement enumeration

Delimiter Elements

```java
public enum DelimiterElement extends Enum<DelimiterElement>
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| NO_OP |  |  |
| BEGIN_METAFILE |  |  |
| END_METAFILE |  |  |
| BEGIN_PICTURE |  |  |
| BEGIN_PICTURE_BODY |  |  |
| END_PICTURE |  |  |
| BEGIN_SEGMENT |  |  |
| END_SEGMENT |  |  |
| BEGIN_FIGURE |  |  |
| END_FIGURE |  |  |
| UNUSED_10 |  |  |
| UNUSED_11 |  |  |
| UNUSED_12 |  |  |
| BEGIN_PROTECTION_REGION |  |  |
| END_PROTECTION_REGION |  |  |
| BEGIN_COMPOUND_LINE |  |  |
| END_COMPOUND_LINE |  |  |
| BEGIN_COMPOUND_TEXT_PATH |  |  |
| END_COMPOUND_TEXT_PATH |  |  |
| BEGIN_TILE_ARRAY |  |  |
| END_TILE_ARRAY |  |  |
| BEGIN_APPLICATION_STRUCTURE |  |  |
| BEGIN_APPLICATION_STRUCTURE_BODY |  |  |
| END_APPLICATION_STRUCTURE |  |  |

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
public static DelimiterElement valueOf(String name)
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
public static DelimiterElement[] values()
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

* namespace [com.aspose.cad.fileformats.cgm.elements](../../com.aspose.cad.fileformats.cgm.elements/)
* assembly [Aspose.CAD](../../)

