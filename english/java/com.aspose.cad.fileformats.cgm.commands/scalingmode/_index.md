---
title: "ScalingMode Class"
linktitle: "ScalingMode"
articleTitle: "ScalingMode"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.ScalingMode class. Class=2, Element=1"
type: docs
weight: 1850
url: "/java/com.aspose.cad.fileformats.cgm.commands/scalingmode/"
keywords: "ScalingMode, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ScalingMode class

Class=2, Element=1

```java
public class ScalingMode extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [ScalingMode](#constructor)(CgmFile) | Initializes a new instance of the ScalingMode class. |
| [ScalingMode](#constructor_1)(CgmFile, Mode, double) | Initializes a new instance of the ScalingMode class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getMetricScalingFactor](#getmetricscalingfactor)() |  |
| [getValue](#getvalue)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setMetricScalingFactor](#setmetricscalingfactor)(double) |  |
| [setValue](#setvalue)(Mode) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

## Other Members

| Name | Description |
| --- | --- |
| enum [Mode](../../com.aspose.cad.fileformats.cgm.commands/scalingmode.mode) |  |

### ScalingMode(CgmFile) {#constructor}

Initializes a new instance of the ScalingMode class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### ScalingMode(CgmFile, Mode, double) {#constructor_1}

Initializes a new instance of the ScalingMode class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| mode | Mode |  |
| factor | double |  |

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

### getMetricScalingFactor() {#getmetricscalingfactor}

```java
public final double getMetricScalingFactor()
```

**Returns:** double

### getValue() {#getvalue}

```java
public final ScalingMode.Mode getValue()
```

**Returns:** Mode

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

### setMetricScalingFactor(double) {#setmetricscalingfactor}

```java
public final void setMetricScalingFactor(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setValue(Mode) {#setvalue}

```java
public final void setValue(ScalingMode.Mode value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Mode |  |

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

