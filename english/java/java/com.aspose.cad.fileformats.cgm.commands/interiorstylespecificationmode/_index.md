---
title: "InteriorStyleSpecificationMode Class"
linktitle: "InteriorStyleSpecificationMode"
articleTitle: "InteriorStyleSpecificationMode"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.InteriorStyleSpecificationMode class. Class=2, Element=16"
type: docs
weight: 1230
url: "/java/com.aspose.cad.fileformats.cgm.commands/interiorstylespecificationmode/"
keywords: "InteriorStyleSpecificationMode, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## InteriorStyleSpecificationMode class

Class=2, Element=16

```java
public class InteriorStyleSpecificationMode extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [InteriorStyleSpecificationMode](#constructor)(CgmFile) | Initializes a new instance of the InteriorStyleSpecificationMode class. |
| [InteriorStyleSpecificationMode](#constructor_1)(CgmFile, SpecificationMode) | Initializes a new instance of the InteriorStyleSpecificationMode class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getMode](#getmode)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setMode](#setmode)(SpecificationMode) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### InteriorStyleSpecificationMode(CgmFile) {#constructor}

Initializes a new instance of the InteriorStyleSpecificationMode class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### InteriorStyleSpecificationMode(CgmFile, SpecificationMode) {#constructor_1}

Initializes a new instance of the InteriorStyleSpecificationMode class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| mode | SpecificationMode |  |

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

### getMode() {#getmode}

```java
public final SpecificationMode getMode()
```

**Returns:** [SpecificationMode](../../../com.aspose.cad.fileformats.cgm.enums/specificationmode/)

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

### setMode(SpecificationMode) {#setmode}

```java
public final void setMode(SpecificationMode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | SpecificationMode |  |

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

