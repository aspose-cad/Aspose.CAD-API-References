---
title: "CodePages Enum"
linktitle: "CodePages"
articleTitle: "CodePages"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.CodePages enum. Available codepages"
type: docs
weight: 90
url: "/java/com.aspose.cad/codepages/"
product_version: "26.10"
---
## CodePages enumeration

Available codepages

```java
public enum CodePages extends Enum<CodePages>
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| Default |  | The default code page - undefined, use system encoding |
| Thai |  | Thai language - Windows 874 |
| Japanese |  | Japanese language - Windows 932 |
| SimpChinese |  | Simple chinese language - Windows 936 |
| Korean |  | Korean language - Windows 949 |
| TradChinese |  | Traditional chinese language - Windows 950 |
| CentralEurope |  | Central europe language - Windows 1250 |
| Cyrillic |  | Cyrillic language - Windows 1251 |
| English |  | English language - Windows 1252 |
| Greek |  | Greek language - Windows 1253 |
| Turkish |  | Turkish language - Windows 1254 |
| Hebrew |  | Hebrew language - Windows 1255 |
| Arabic |  | Arabic language - Windows 1256 |
| Baltic |  | Baltic language - Windows 1257 |
| Vietnam |  | Vietnam language - Windows 1258 |
| WesternEuropeanIso |  | Western Europe - ISO 8859-1 - Latin-1 |
| CentralEuropeanIso |  | Central Europe - ISO 8859-2 - Latin-2 |
| Latin3Iso |  | ISO Latin 3 - ISO 8859-3 |
| BalticIso |  | Baltic ISO - ISO 8859-4 |
| CyrillicIso |  | Cyrillic ISO - ISO 8859-5 - Latin/Cyrillic |
| ArabicIso |  | Arabic ISO - ISO 8859-6 - Latin/Arabic |
| GreekIso |  | Greek ISO - ISO 8859-7 |
| HebrewIso |  | Hebrew ISO - ISO 8859-8 |
| Latin5Iso |  | Latin 5 - ISO 8859-9 |
| UsAscii |  | US-ASCII |
| OemUs |  | IBM CP 437 - OEM US |
| WesternEuropeanDos |  | IBM CP 850 - Wester European DOS |
| CentralEuropeanDos |  | IBM CP 852 - Central European DOS |
| CyrillicDos |  | IBM CP 855 - Cyrillic DOS |
| TurkishDos |  | IBM CP 857 - Turkish DOS |
| PortugeseDos |  | IBM CP 860 - Portugese DOS |
| IcelandicDos |  | IBM CP 861 - Icelandic DOS |
| FrenchCanadaDos |  | IBM CP 863 - French Canadian DOS |
| ArabicDos |  | IBM CP 864 - Arabic DOS |
| NordicDos |  | IBM CP 865 - Nordic DOS |
| GreekModernDos |  | IBM CP 869 - Greek Modern (2) DOS |
| JapaneseDos |  | IBM CP 932 - Japanese - JIS X 0201:1976 + JIS X 0208:1983 |
| MacintoshRoman |  | Apple Standard Roman (=Windows 10000) |
| TradChineseBig5 |  | Original Big5 |
| KoreanKsc5601 |  | Korean KS C 5601-1987 |
| KoreanJohab |  | Korean Johab |
| CyrillicDos866 |  | IBM CP 866 - Cyrillic DOS |
| SimpChineseOtherGb2312 |  | Simplified Chinese GB2312 |
| KoreanJohabWin |  | Korean Johab Windows (=Windows 1361) |
| Utf16 |  | Unicode UTF-16 (=Windows 1200) |
| Utf8 |  | Unicode UTF-8 (=Windows 65001) |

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
public static CodePages valueOf(String name)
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
public static CodePages[] values()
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

