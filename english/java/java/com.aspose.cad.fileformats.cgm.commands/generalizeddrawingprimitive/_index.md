---
title: "GeneralizedDrawingPrimitive Class"
linktitle: "GeneralizedDrawingPrimitive"
articleTitle: "GeneralizedDrawingPrimitive"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.GeneralizedDrawingPrimitive class. Class=4, ElementId=10"
type: docs
weight: 1050
url: "/java/com.aspose.cad.fileformats.cgm.commands/generalizeddrawingprimitive/"
keywords: "GeneralizedDrawingPrimitive, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## GeneralizedDrawingPrimitive class

Class=4, ElementId=10

```java
public class GeneralizedDrawingPrimitive extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [GeneralizedDrawingPrimitive](#constructor)(CgmFile) | Initializes a new instance of the GeneralizedDrawingPrimitive class. |
| [GeneralizedDrawingPrimitive](#constructor_1)(CgmFile, int, CgmPoint[], String) | Initializes a new instance of the GeneralizedDrawingPrimitive class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getDataRecord](#getdatarecord)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getIdentifier](#getidentifier)() |  |
| [getPoints](#getpoints)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setDataRecord](#setdatarecord)(String) |  |
| [setIdentifier](#setidentifier)(int) |  |
| [setPoints](#setpoints)(List&lt;CgmPoint&gt;) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### GeneralizedDrawingPrimitive(CgmFile) {#constructor}

Initializes a new instance of the GeneralizedDrawingPrimitive class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### GeneralizedDrawingPrimitive(CgmFile, int, CgmPoint[], String) {#constructor_1}

Initializes a new instance of the GeneralizedDrawingPrimitive class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| id | int |  |
| points | CgmPoint[] |  |
| data | String |  |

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

### getDataRecord() {#getdatarecord}

```java
public final String getDataRecord()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getIdentifier() {#getidentifier}

```java
public final int getIdentifier()
```

**Returns:** int

### getPoints() {#getpoints}

```java
public final List<CgmPoint> getPoints()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[CgmPoint](../../../com.aspose.cad.fileformats.cgm.classes/cgmpoint/)>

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

### setDataRecord(String) {#setdatarecord}

```java
public final void setDataRecord(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

### setIdentifier(int) {#setidentifier}

```java
public final void setIdentifier(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setPoints(List&lt;CgmPoint&gt;) {#setpoints}

```java
public final void setPoints(List<CgmPoint> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<CgmPoint> |  |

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

