---
title: "BeginApplicationStructure Class"
linktitle: "BeginApplicationStructure"
articleTitle: "BeginApplicationStructure"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.BeginApplicationStructure class. Class=0, ElementId=21"
type: docs
weight: 160
url: "/java/com.aspose.cad.fileformats.cgm.commands/beginapplicationstructure/"
keywords: "BeginApplicationStructure, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## BeginApplicationStructure class

Class=0, ElementId=21

```java
public class BeginApplicationStructure extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [BeginApplicationStructure](#constructor)(CgmFile) | Initializes a new instance of the BeginApplicationStructure class. |
| [BeginApplicationStructure](#constructor_1)(CgmFile, String, String, InheritanceFlag) | Initializes a new instance of the BeginApplicationStructure class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getFlag](#getflag)() |  |
| [getId](#getid)() |  |
| [getType](#gettype)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

## Other Members

| Name | Description |
| --- | --- |
| enum [InheritanceFlag](../../com.aspose.cad.fileformats.cgm.commands/beginapplicationstructure.inheritanceflag) |  |

### BeginApplicationStructure(CgmFile) {#constructor}

Initializes a new instance of the BeginApplicationStructure class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### BeginApplicationStructure(CgmFile, String, String, InheritanceFlag) {#constructor_1}

Initializes a new instance of the BeginApplicationStructure class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| id | String |  |
| type | String |  |
| flag | InheritanceFlag |  |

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

### getFlag() {#getflag}

```java
public final BeginApplicationStructure.InheritanceFlag getFlag()
```

**Returns:** InheritanceFlag

### getId() {#getid}

```java
public final String getId()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getType() {#gettype}

```java
public final String getType()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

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

