---
title: "RestrictedText Class"
linktitle: "RestrictedText"
articleTitle: "RestrictedText"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.RestrictedText class. Class=4, ElementId=5"
type: docs
weight: 1810
url: "/java/com.aspose.cad.fileformats.cgm.commands/restrictedtext/"
keywords: "RestrictedText, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## RestrictedText class

Class=4, ElementId=5

```java
public class RestrictedText extends TextCommand
```

## Constructors

| Name | Description |
| --- | --- |
| [RestrictedText](#constructor)(CgmFile) | Initializes a new instance of the RestrictedText class. |
| [RestrictedText](#constructor_1)(CgmFile, String, CgmPoint, double, double, boolean) | Initializes a new instance of the RestrictedText class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getDeltaHeight](#getdeltaheight)() |  |
| [getDeltaWidth](#getdeltawidth)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getFinal](#getfinal)() |  |
| [getPosition](../../com.aspose.cad.fileformats.cgm.commands/textcommand/#getposition)() | The position at which the string should be displayed. |
| [getText](../../com.aspose.cad.fileformats.cgm.commands/textcommand/#gettext)() | The string to display. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setDeltaHeight](#setdeltaheight)(double) |  |
| [setDeltaWidth](#setdeltawidth)(double) |  |
| [setFinal](#setfinal)(boolean) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### RestrictedText(CgmFile) {#constructor}

Initializes a new instance of the RestrictedText class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### RestrictedText(CgmFile, String, CgmPoint, double, double, boolean) {#constructor_1}

Initializes a new instance of the RestrictedText class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| data | String |  |
| position | CgmPoint |  |
| deltaWidth | double |  |
| deltaHeight | double |  |
| final_ | boolean |  |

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

### getDeltaHeight() {#getdeltaheight}

```java
public final double getDeltaHeight()
```

**Returns:** double

### getDeltaWidth() {#getdeltawidth}

```java
public final double getDeltaWidth()
```

**Returns:** double

### getFinal() {#getfinal}

```java
public final boolean getFinal()
```

**Returns:** boolean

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

### readFromBinary(IBinaryReader) {#readfrombinary}

Reads the binary data from the reader

```java
public void readFromBinary(IBinaryReader reader)
```

| Parameter | Type | Description |
| --- | --- | --- |
| reader | IBinaryReader |  |

### setDeltaHeight(double) {#setdeltaheight}

```java
public final void setDeltaHeight(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setDeltaWidth(double) {#setdeltawidth}

```java
public final void setDeltaWidth(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setFinal(boolean) {#setfinal}

```java
public final void setFinal(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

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

### writeAsBinary(IBinaryWriter) {#writeasbinary}

Writes/exports the command as binary mode

```java
public void writeAsBinary(IBinaryWriter writer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| writer | IBinaryWriter | The writer to write the binary content to. |

### writeAsClearText(IClearTextWriter) {#writeascleartext}

Writes/exports the command as clear text mode

```java
public void writeAsClearText(IClearTextWriter writer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| writer | IClearTextWriter | The text writer to write the clear text to. |

### See Also

* class [TextCommand](../textcommand/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

