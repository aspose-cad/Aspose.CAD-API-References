---
title: "DefaultBinaryWriter Class"
linktitle: "DefaultBinaryWriter"
articleTitle: "DefaultBinaryWriter"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.export.DefaultBinaryWriter class."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.cgm.export/defaultbinarywriter/"
keywords: "DefaultBinaryWriter, com.aspose.cad.fileformats.cgm.export, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## DefaultBinaryWriter class



```java
public class DefaultBinaryWriter implements IBinaryWriter, com.aspose.ms.System.IDisposable
```

## Constructors

| Name | Description |
| --- | --- |
| [DefaultBinaryWriter](#constructor)(InputStream, CgmFile) | Initializes a new instance of the DefaultBinaryWriter class. |

## Methods

| Name | Description |
| --- | --- |
| static [checkBitSet](#checkbitset)(byte, int) |  |
| [dispose](#dispose)() |  |
| [equals](#equals)(Object) |  |
| [fillToWord](#filltoword)() |  |
| [getClass](#getclass)() |  |
| [getMessages](#getmessages)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [setBit](#setbit)(byte, int) |  |
| [toString](#tostring)() |  |
| [unsupported](#unsupported)(String) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeBool](#writebool)(boolean) |  |
| [writeByte](#writebyte)(byte) |  |
| [writeColor](#writecolor)(CgmColor) |  |
| [writeColor](#writecolor_1)(CgmColor, int) |  |
| [writeColorIndex](#writecolorindex)(int) |  |
| [writeColorIndex](#writecolorindex_1)(int, int) |  |
| [writeCommand](#writecommand)(Command) |  |
| [writeDirectColor](#writedirectcolor)(Color) |  |
| [writeEmbeddedCommand](#writeembeddedcommand)(Command) |  |
| [writeEnum](#writeenum)(int) |  |
| [writeFixedString](#writefixedstring)(String) |  |
| [writeFloatingPoint](#writefloatingpoint)(double) |  |
| [writeFloatingPoint32](#writefloatingpoint32)(double) |  |
| [writeHeader](#writeheader)(Command) |  |
| [writeIndex](#writeindex)(int) |  |
| [writeInt](#writeint)(int) |  |
| [writeName](#writename)(int) |  |
| [writePoint](#writepoint)(CgmPoint) |  |
| [writeReal](#writereal)(double) |  |
| [writeSDR](#writesdr)(StructuredDataRecord) |  |
| [writeSizeSpecification](#writesizespecification)(double, SpecificationMode) |  |
| [writeString](#writestring)(String) | Writes the parameter length and the value |
| [writeUInt](#writeuint)(int, int) |  |
| [writeVdc](#writevdc)(double) |  |
| [writeViewportPoint](#writeviewportpoint)(ViewportPoint) |  |

### DefaultBinaryWriter(InputStream, CgmFile) {#constructor}

Initializes a new instance of the DefaultBinaryWriter class.

| Parameter | Type | Description |
| --- | --- | --- |
| stream | InputStream |  |
| cgm | CgmFile |  |

### checkBitSet(byte, int) {#checkbitset}

```java
public static int checkBitSet(byte b, int bitNumber)
```

| Parameter | Type | Description |
| --- | --- | --- |
| b | byte |  |
| bitNumber | int |  |

**Returns:** int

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

### fillToWord() {#filltoword}

```java
public final void fillToWord()
```

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getMessages() {#getmessages}

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<Message> getMessages()
```

**Returns:** IGenericEnumerable<[Message](../../../com.aspose.cad.fileformats.cgm/message/)>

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

### setBit(byte, int) {#setbit}

```java
public static byte setBit(byte b, int bitNumber)
```

| Parameter | Type | Description |
| --- | --- | --- |
| b | byte |  |
| bitNumber | int |  |

**Returns:** byte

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

### writeBool(boolean) {#writebool}

```java
public final void writeBool(boolean data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | boolean |  |

### writeByte(byte) {#writebyte}

```java
public final void writeByte(byte data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | byte |  |

### writeColor(CgmColor) {#writecolor}

```java
public final void writeColor(CgmColor color)
```

| Parameter | Type | Description |
| --- | --- | --- |
| color | CgmColor |  |

### writeColor(CgmColor, int) {#writecolor_1}

```java
public final void writeColor(CgmColor color, int localColorPrecision)
```

| Parameter | Type | Description |
| --- | --- | --- |
| color | CgmColor |  |
| localColorPrecision | int |  |

### writeColorIndex(int) {#writecolorindex}

```java
public final void writeColorIndex(int index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |

### writeColorIndex(int, int) {#writecolorindex_1}

```java
public final void writeColorIndex(int index, int localColorPrecision)
```

| Parameter | Type | Description |
| --- | --- | --- |
| index | int |  |
| localColorPrecision | int |  |

### writeCommand(Command) {#writecommand}

```java
public final void writeCommand(Command command)
```

| Parameter | Type | Description |
| --- | --- | --- |
| command | Command |  |

### writeDirectColor(Color) {#writedirectcolor}

```java
public final void writeDirectColor(Color color)
```

| Parameter | Type | Description |
| --- | --- | --- |
| color | Color |  |

### writeEmbeddedCommand(Command) {#writeembeddedcommand}

```java
public final void writeEmbeddedCommand(Command command)
```

| Parameter | Type | Description |
| --- | --- | --- |
| command | Command |  |

### writeEnum(int) {#writeenum}

```java
public final void writeEnum(int data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | int |  |

### writeFixedString(String) {#writefixedstring}

```java
public final void writeFixedString(String data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | String |  |

### writeFloatingPoint(double) {#writefloatingpoint}

```java
public final void writeFloatingPoint(double data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | double |  |

### writeFloatingPoint32(double) {#writefloatingpoint32}

```java
public final void writeFloatingPoint32(double data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | double |  |

### writeHeader(Command) {#writeheader}

```java
public final void writeHeader(Command command)
```

| Parameter | Type | Description |
| --- | --- | --- |
| command | Command |  |

### writeIndex(int) {#writeindex}

```java
public final void writeIndex(int data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | int |  |

### writeInt(int) {#writeint}

```java
public final void writeInt(int data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | int |  |

### writeName(int) {#writename}

```java
public final void writeName(int data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | int |  |

### writePoint(CgmPoint) {#writepoint}

```java
public final void writePoint(CgmPoint point)
```

| Parameter | Type | Description |
| --- | --- | --- |
| point | CgmPoint |  |

### writeReal(double) {#writereal}

```java
public final void writeReal(double data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | double |  |

### writeSDR(StructuredDataRecord) {#writesdr}

```java
public final void writeSDR(StructuredDataRecord data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | StructuredDataRecord |  |

### writeSizeSpecification(double, SpecificationMode) {#writesizespecification}

```java
public final void writeSizeSpecification(double data, SpecificationMode specificationMode)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | double |  |
| specificationMode | SpecificationMode |  |

### writeString(String) {#writestring}

Writes the parameter length and the value

```java
public final void writeString(String data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | String | The string value |

### writeUInt(int, int) {#writeuint}

```java
public final void writeUInt(int data, int precision)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | int |  |
| precision | int |  |

### writeVdc(double) {#writevdc}

```java
public final void writeVdc(double data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | double |  |

### writeViewportPoint(ViewportPoint) {#writeviewportpoint}

```java
public final void writeViewportPoint(ViewportPoint data)
```

| Parameter | Type | Description |
| --- | --- | --- |
| data | ViewportPoint |  |

### See Also

* interface [IBinaryWriter](../../com.aspose.cad.fileformats.cgm/ibinarywriter/)
* namespace [com.aspose.cad.fileformats.cgm.export](../../com.aspose.cad.fileformats.cgm.export/)
* assembly [Aspose.CAD](../../)

