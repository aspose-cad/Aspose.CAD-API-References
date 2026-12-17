---
title: "StringTrimming Enum"
linktitle: "StringTrimming"
articleTitle: "StringTrimming"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.StringTrimming enum. Specifies how to trim characters from a string that does not completely fit into a layout shape."
type: docs
weight: 930
url: "/java/com.aspose.cad/stringtrimming/"
product_version: "26.10"
---
## StringTrimming enumeration

Specifies how to trim characters from a string that does not completely fit into a layout shape.

```java
public enum StringTrimming extends Enum<StringTrimming>
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| None |  | Specifies no trimming. |
| Character |  | Specifies that the text is trimmed to the nearest character. |
| Word |  | Specifies that text is trimmed to the nearest word. |
| EllipsisCharacter |  | Specifies that the text is trimmed to the nearest character, and an ellipsis is inserted at the end of a trimmed line. |
| EllipsisWord |  | Specifies that text is trimmed to the nearest word, and an ellipsis is inserted at the end of a trimmed line. |
| EllipsisPath |  | The center is removed from trimmed lines and replaced by an ellipsis. The algorithm keeps as much of the last slash-delimited segment of the line as possible. |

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
public static StringTrimming valueOf(String name)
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
public static StringTrimming[] values()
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

* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

