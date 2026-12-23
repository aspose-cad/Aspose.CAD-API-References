---
title: "UnitType Enum"
linktitle: "UnitType"
articleTitle: "UnitType"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.UnitType enum. Represents unit types."
type: docs
weight: 560
url: "/java/com.aspose.cad.imageoptions/unittype/"
product_version: "26.10"
---
## UnitType enumeration

Represents unit types.

```java
public enum UnitType extends Enum<UnitType>
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| Kilometer |  | Kilometer unit |
| Meter |  | Meter unit |
| Centimenter |  | Centimeter unit |
| Millimeter |  | Millimeter unit |
| Micrometer |  | Micrometer unit, the same as micron |
| Nanometer |  | Nanometer unit |
| Angstrom |  | Angstrom unit |
| Decimeter |  | Decimeter unit |
| Decameter |  | Decameter unit |
| Hectometer |  | Hectometer unit |
| Gigameter |  | Gigameter unit |
| AstronomicalUnit |  | Astronomical unit |
| LightYear |  | Light year unit |
| Parsec |  | Parsec unit |
| Mile |  | Mile unit value. |
| Yard |  | Yard unit value. |
| Foot |  | Foot unit value. |
| Inch |  | Inch unit value. |
| Mil |  | Mil unit (thousandth of an inch). |
| MicroInch |  | MicroInch unit |
| Custom |  | Custom unit. |
| Unitless |  | Unitless unit. |
| Pixel |  | Pixel unit - 1/96 of an inch by default |
| Point |  | Typographic point unit - 1/72 of an inch by default |
| WmfUnit |  | Default unit of WMF format if 1/1440th of an inch |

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
public static UnitType valueOf(String name)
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
public static UnitType[] values()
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

* namespace [com.aspose.cad.imageoptions](../../com.aspose.cad.imageoptions/)
* assembly [Aspose.CAD](../../)

