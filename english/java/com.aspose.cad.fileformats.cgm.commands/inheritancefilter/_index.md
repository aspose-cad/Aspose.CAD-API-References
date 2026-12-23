---
title: "InheritanceFilter Class"
linktitle: "InheritanceFilter"
articleTitle: "InheritanceFilter"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.InheritanceFilter class. Class=8, ElementId=2"
type: docs
weight: 1180
url: "/java/com.aspose.cad.fileformats.cgm.commands/inheritancefilter/"
keywords: "InheritanceFilter, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## InheritanceFilter class

Class=8, ElementId=2

```java
public class InheritanceFilter extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [InheritanceFilter](#constructor)(CgmFile) | Initializes a new instance of the InheritanceFilter class. |
| [InheritanceFilter](#constructor_1)(CgmFile, Filter[], int) | Initializes a new instance of the InheritanceFilter class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getSetting](#getsetting)() |  |
| [getValues](#getvalues)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setSetting](#setsetting)(int) |  |
| [setValues](#setvalues)(Filter[]) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

## Other Members

| Name | Description |
| --- | --- |
| enum [Filter](../../com.aspose.cad.fileformats.cgm.commands/inheritancefilter.filter) |  |

### InheritanceFilter(CgmFile) {#constructor}

Initializes a new instance of the InheritanceFilter class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### InheritanceFilter(CgmFile, Filter[], int) {#constructor_1}

Initializes a new instance of the InheritanceFilter class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| values | Filter[] |  |
| setting | int |  |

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

### getSetting() {#getsetting}

```java
public final int getSetting()
```

**Returns:** int

### getValues() {#getvalues}

```java
public final InheritanceFilter.Filter[] getValues()
```

**Returns:** Filter[]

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

### setSetting(int) {#setsetting}

```java
public final void setSetting(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setValues(Filter[]) {#setvalues}

```java
public final void setValues(InheritanceFilter.Filter[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Filter[] |  |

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

