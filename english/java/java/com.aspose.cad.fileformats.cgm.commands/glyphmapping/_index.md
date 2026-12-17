---
title: "GlyphMapping Class"
linktitle: "GlyphMapping"
articleTitle: "GlyphMapping"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.GlyphMapping class. Class=1, Element=22"
type: docs
weight: 1100
url: "/java/com.aspose.cad.fileformats.cgm.commands/glyphmapping/"
keywords: "GlyphMapping, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## GlyphMapping class

Class=1, Element=22

```java
public class GlyphMapping extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [GlyphMapping](#constructor)(CgmFile) | Initializes a new instance of the GlyphMapping class. |
| [GlyphMapping](#constructor_1)(CgmFile, int, int, String, int, int, StructuredDataRecord) | Initializes a new instance of the GlyphMapping class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getCharacterSetIndex](#getcharactersetindex)() |  |
| [getClass](#getclass)() |  |
| [getCodeAssocs](#getcodeassocs)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getGlyphSource](#getglyphsource)() |  |
| [getOctetsPerCode](#getoctetspercode)() |  |
| [getSequenceTail](#getsequencetail)() |  |
| [getType](#gettype)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setCharacterSetIndex](#setcharactersetindex)(int) |  |
| [setCodeAssocs](#setcodeassocs)(StructuredDataRecord) |  |
| [setGlyphSource](#setglyphsource)(int) |  |
| [setOctetsPerCode](#setoctetspercode)(int) |  |
| [setSequenceTail](#setsequencetail)(String) |  |
| [setType](#settype)(int) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### GlyphMapping(CgmFile) {#constructor}

Initializes a new instance of the GlyphMapping class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### GlyphMapping(CgmFile, int, int, String, int, int, StructuredDataRecord) {#constructor_1}

Initializes a new instance of the GlyphMapping class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| characterSetIndex | int |  |
| type | int |  |
| sequenceTail | String |  |
| octetsPerCode | int |  |
| glyphSource | int |  |
| codeAssocs | StructuredDataRecord |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getCharacterSetIndex() {#getcharactersetindex}

```java
public final int getCharacterSetIndex()
```

**Returns:** int

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCodeAssocs() {#getcodeassocs}

```java
public final StructuredDataRecord getCodeAssocs()
```

**Returns:** [StructuredDataRecord](../../../com.aspose.cad.fileformats.cgm.classes/structureddatarecord/)

### getGlyphSource() {#getglyphsource}

```java
public final int getGlyphSource()
```

**Returns:** int

### getOctetsPerCode() {#getoctetspercode}

```java
public final int getOctetsPerCode()
```

**Returns:** int

### getSequenceTail() {#getsequencetail}

```java
public final String getSequenceTail()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getType() {#gettype}

```java
public final int getType()
```

**Returns:** int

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

### setCharacterSetIndex(int) {#setcharactersetindex}

```java
public final void setCharacterSetIndex(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setCodeAssocs(StructuredDataRecord) {#setcodeassocs}

```java
public final void setCodeAssocs(StructuredDataRecord value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | StructuredDataRecord |  |

### setGlyphSource(int) {#setglyphsource}

```java
public final void setGlyphSource(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setOctetsPerCode(int) {#setoctetspercode}

```java
public final void setOctetsPerCode(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setSequenceTail(String) {#setsequencetail}

```java
public final void setSequenceTail(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

### setType(int) {#settype}

```java
public final void setType(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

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

