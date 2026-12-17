---
title: "PolygonSet Class"
linktitle: "PolygonSet"
articleTitle: "PolygonSet"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.PolygonSet class. Class=4, ElementId=8"
type: docs
weight: 1720
url: "/java/com.aspose.cad.fileformats.cgm.commands/polygonset/"
keywords: "PolygonSet, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## PolygonSet class

Class=4, ElementId=8

```java
public class PolygonSet extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [PolygonSet](#constructor)(CgmFile) | Initializes a new instance of the PolygonSet class. |
| [PolygonSet](#constructor_1)(CgmFile, EdgeFlag,CgmPoint&gt;&gt;) | Initializes a new instance of the PolygonSet class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getSet](#getset)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setSet](#setset)(EdgeFlag,CgmPoint&gt;&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

## Other Members

| Name | Description |
| --- | --- |
| enum [EdgeFlag](../../com.aspose.cad.fileformats.cgm.commands/polygonset.edgeflag) |  |

### PolygonSet(CgmFile) {#constructor}

Initializes a new instance of the PolygonSet class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### PolygonSet(CgmFile, EdgeFlag,CgmPoint&gt;&gt;) {#constructor_1}

Initializes a new instance of the PolygonSet class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| values | EdgeFlag,CgmPoint>> |  |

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

### getSet() {#getset}

```java
public final List<Tuple<PolygonSet.EdgeFlag,CgmPoint>> getSet()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Tuple](../../../com.aspose.cad/tuple/)<EdgeFlag, [CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)>>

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

### setSet(EdgeFlag,CgmPoint&gt;&gt;) {#setset}

```java
public final void setSet(List<Tuple<PolygonSet.EdgeFlag,CgmPoint>> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | EdgeFlag,CgmPoint>> |  |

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

