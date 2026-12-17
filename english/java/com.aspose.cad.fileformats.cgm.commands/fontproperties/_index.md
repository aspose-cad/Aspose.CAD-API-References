---
title: "FontProperties Class"
linktitle: "FontProperties"
articleTitle: "FontProperties"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.FontProperties class. Class=1, Element=21"
type: docs
weight: 1030
url: "/java/com.aspose.cad.fileformats.cgm.commands/fontproperties/"
keywords: "FontProperties, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## FontProperties class

Class=1, Element=21

```java
public class FontProperties extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [FontProperties](#constructor)(CgmFile) | Initializes a new instance of the FontProperties class. |
| [FontProperties](#constructor_1)(CgmFile, FontInfo[]) | Initializes a new instance of the FontProperties class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getInfos](#getinfos)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setInfos](#setinfos)(FontInfo&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

## Other Members

| Name | Description |
| --- | --- |
| class [FontInfo](../../com.aspose.cad.fileformats.cgm.commands/fontproperties.fontinfo) |  |

### FontProperties(CgmFile) {#constructor}

Initializes a new instance of the FontProperties class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### FontProperties(CgmFile, FontInfo[]) {#constructor_1}

Initializes a new instance of the FontProperties class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| infos | FontInfo[] |  |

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

### getInfos() {#getinfos}

```java
public final List<FontProperties.FontInfo> getInfos()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<FontInfo>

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

### setInfos(FontInfo&gt;) {#setinfos}

```java
public final void setInfos(List<FontProperties.FontInfo> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | FontInfo> |  |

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

* class [Command](../command/)
* namespace [com.aspose.cad.fileformats.cgm.commands](../../com.aspose.cad.fileformats.cgm.commands/)
* assembly [Aspose.CAD](../../)

