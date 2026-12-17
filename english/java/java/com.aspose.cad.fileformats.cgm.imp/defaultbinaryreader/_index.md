---
title: "DefaultBinaryReader Class"
linktitle: "DefaultBinaryReader"
articleTitle: "DefaultBinaryReader"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.imp.DefaultBinaryReader class."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.cgm.imp/defaultbinaryreader/"
keywords: "DefaultBinaryReader, com.aspose.cad.fileformats.cgm.imp, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DefaultBinaryReader class



```java
public class DefaultBinaryReader implements IBinaryReader, com.aspose.ms.System.IDisposable
```

## Constructors

| Name | Description |
| --- | --- |
| [DefaultBinaryReader](#constructor)(Stream, CgmFile, ICommandFactory) | Initializes a new instance of the DefaultBinaryReader class. |

## Methods

| Name | Description |
| --- | --- |
| [alignOnWord](#alignonword)() | Align on a word boundary |
| [dispose](#dispose)() |  |
| [equals](#equals)(Object) |  |
| [getArguments](#getarguments)() |  |
| [getArgumentsCount](#getargumentscount)() |  |
| [getClass](#getclass)() |  |
| [getCurrentArg](#getcurrentarg)() |  |
| [getMessages](#getmessages)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readArgumentEnd](#readargumentend)() |  |
| [readBool](#readbool)() |  |
| [readByte](#readbyte)() |  |
| [readColor](#readcolor)() |  |
| [readColor](#readcolor_1)(int) |  |
| [readColorIndex](#readcolorindex)() |  |
| [readColorIndex](#readcolorindex_1)(int) |  |
| [readCommands](#readcommands)() |  |
| [readDirectColor](#readdirectcolor)() |  |
| [readEmbeddedCommand](#readembeddedcommand)() |  |
| [readEnum](#readenum)() |  |
| [readFixedString](#readfixedstring)() |  |
| [readFixedStringWithFallback](#readfixedstringwithfallback)(int) |  |
| [readFloatingPoint](#readfloatingpoint)() |  |
| [readFloatingPoint32](#readfloatingpoint32)() |  |
| [readIndex](#readindex)() |  |
| [readInt](#readint)() |  |
| [readName](#readname)() |  |
| [readPoint](#readpoint)() |  |
| [readReal](#readreal)() |  |
| [readSDR](#readsdr)() |  |
| [readSizeSpecification](#readsizespecification)(SpecificationMode) |  |
| [readString](#readstring)() |  |
| [readUInt](#readuint)(int) |  |
| [readVdc](#readvdc)() |  |
| [readViewportPoint](#readviewportpoint)() |  |
| [sizeOfDirectColor](#sizeofdirectcolor)() |  |
| [sizeOfEnum](#sizeofenum)() |  |
| [sizeOfInt](#sizeofint)() |  |
| [sizeOfPoint](#sizeofpoint)() |  |
| [toString](#tostring)() |  |
| [unsupported](#unsupported)(String) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### DefaultBinaryReader(Stream, CgmFile, ICommandFactory) {#constructor}

Initializes a new instance of the DefaultBinaryReader class.

| Parameter | Type | Description |
| --- | --- | --- |
| stream | Stream |  |
| cgm | CgmFile |  |
| commandFactory | ICommandFactory |  |

### alignOnWord() {#alignonword}

Align on a word boundary

```java
public final void alignOnWord()
```

### dispose() {#dispose}

```java
public final void dispose()
```

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getArguments() {#getarguments}

```java
public byte[] getArguments()
```

**Returns:** byte[]

### getArgumentsCount() {#getargumentscount}

```java
public int getArgumentsCount()
```

**Returns:** int

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getCurrentArg() {#getcurrentarg}

```java
public final int getCurrentArg()
```

**Returns:** int

### getMessages() {#getmessages}

```java
public com.aspose.ms.System.Collections.IEnumerable<Message> getMessages()
```

**Returns:** [IEnumerable](https://learn.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1)<[Message](../../../com.aspose.cad.fileformats.cgm/message/)>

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

### readArgumentEnd() {#readargumentend}

```java
public final int readArgumentEnd()
```

**Returns:** int

### readBool() {#readbool}

```java
public final boolean readBool()
```

**Returns:** boolean

### readByte() {#readbyte}

```java
public final byte readByte()
```

**Returns:** byte

### readColor() {#readcolor}

```java
public final CgmColor readColor()
```

**Returns:** [CgmColor](../../../com.aspose.cad.fileformats.cgm.classes/cgmcolor/)

### readColor(int) {#readcolor_1}

```java
public final CgmColor readColor(int localColorPrecision)
```

| Parameter | Type | Description |
| --- | --- | --- |
| localColorPrecision | int |  |

**Returns:** [CgmColor](../../../com.aspose.cad.fileformats.cgm.classes/cgmcolor/)

### readColorIndex() {#readcolorindex}

```java
public final int readColorIndex()
```

**Returns:** int

### readColorIndex(int) {#readcolorindex_1}

```java
public final int readColorIndex(int localColorPrecision)
```

| Parameter | Type | Description |
| --- | --- | --- |
| localColorPrecision | int |  |

**Returns:** int

### readCommands() {#readcommands}

```java
public final void readCommands()
```

### readDirectColor() {#readdirectcolor}

```java
public final Color readDirectColor()
```

**Returns:** [Color](../../../com.aspose.cad/color/)

### readEmbeddedCommand() {#readembeddedcommand}

```java
public final Command readEmbeddedCommand()
```

**Returns:** [Command](../../../com.aspose.cad.fileformats.cgm.commands/command/)

### readEnum() {#readenum}

```java
public final int readEnum()
```

**Returns:** int

### readFixedString() {#readfixedstring}

```java
public final String readFixedString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### readFixedStringWithFallback(int) {#readfixedstringwithfallback}

```java
public final String readFixedStringWithFallback(int length)
```

| Parameter | Type | Description |
| --- | --- | --- |
| length | int |  |

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### readFloatingPoint() {#readfloatingpoint}

```java
public final double readFloatingPoint()
```

**Returns:** double

### readFloatingPoint32() {#readfloatingpoint32}

```java
public final double readFloatingPoint32()
```

**Returns:** double

### readIndex() {#readindex}

```java
public final int readIndex()
```

**Returns:** int

### readInt() {#readint}

```java
public final int readInt()
```

**Returns:** int

### readName() {#readname}

```java
public final int readName()
```

**Returns:** int

### readPoint() {#readpoint}

```java
public final CgmPoint readPoint()
```

**Returns:** [CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)

### readReal() {#readreal}

```java
public final double readReal()
```

**Returns:** double

### readSDR() {#readsdr}

```java
public final StructuredDataRecord readSDR()
```

**Returns:** [StructuredDataRecord](../../../com.aspose.cad.fileformats.cgm.classes/structureddatarecord/)

### readSizeSpecification(SpecificationMode) {#readsizespecification}

```java
public final double readSizeSpecification(SpecificationMode edgeWidthSpecificationMode)
```

| Parameter | Type | Description |
| --- | --- | --- |
| edgeWidthSpecificationMode | SpecificationMode |  |

**Returns:** double

### readString() {#readstring}

```java
public final String readString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### readUInt(int) {#readuint}

```java
public final int readUInt(int precision)
```

| Parameter | Type | Description |
| --- | --- | --- |
| precision | int |  |

**Returns:** int

### readVdc() {#readvdc}

```java
public final double readVdc()
```

**Returns:** double

### readViewportPoint() {#readviewportpoint}

```java
public final ViewportPoint readViewportPoint()
```

**Returns:** [ViewportPoint](../../../com.aspose.cad.fileformats.cgm.classes/viewportpoint/)

### sizeOfDirectColor() {#sizeofdirectcolor}

```java
public final int sizeOfDirectColor()
```

**Returns:** int

### sizeOfEnum() {#sizeofenum}

```java
public final int sizeOfEnum()
```

**Returns:** int

### sizeOfInt() {#sizeofint}

```java
public final int sizeOfInt()
```

**Returns:** int

### sizeOfPoint() {#sizeofpoint}

```java
public final int sizeOfPoint()
```

**Returns:** int

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### unsupported(String) {#unsupported}

```java
public final void unsupported(String message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| message | String |  |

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

* interface [IBinaryReader](../../com.aspose.cad.fileformats.cgm/ibinaryreader/)
* namespace [com.aspose.cad.fileformats.cgm.imp](../../com.aspose.cad.fileformats.cgm.imp/)
* assembly [Aspose.CAD](../../)

