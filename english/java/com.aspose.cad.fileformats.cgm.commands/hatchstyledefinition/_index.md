---
title: "HatchStyleDefinition Class"
linktitle: "HatchStyleDefinition"
articleTitle: "HatchStyleDefinition"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.HatchStyleDefinition class. Class=2, Element=18"
type: docs
weight: 1130
url: "/java/com.aspose.cad.fileformats.cgm.commands/hatchstyledefinition/"
keywords: "HatchStyleDefinition, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## HatchStyleDefinition class

Class=2, Element=18

```java
public class HatchStyleDefinition extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [HatchStyleDefinition](#constructor)(CgmFile) | Initializes a new instance of the HatchStyleDefinition class. |
| [HatchStyleDefinition](#constructor_1)(CgmFile, int, HatchStyle, double, double, double, double, double, int[], int[]) | Initializes a new instance of the HatchStyleDefinition class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getCycleLength](#getcyclelength)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getFirstDirX](#getfirstdirx)() |  |
| [getFirstDirY](#getfirstdiry)() |  |
| [getGapWidths](#getgapwidths)() |  |
| [getIndex](#getindex)() |  |
| [getLineTypes](#getlinetypes)() |  |
| [getSecondDirX](#getseconddirx)() |  |
| [getSecondDirY](#getseconddiry)() |  |
| [getStyle](#getstyle)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setCycleLength](#setcyclelength)(double) |  |
| [setFirstDirX](#setfirstdirx)(double) |  |
| [setFirstDirY](#setfirstdiry)(double) |  |
| [setGapWidths](#setgapwidths)(List&lt;Integer&gt;) |  |
| [setIndex](#setindex)(int) |  |
| [setLineTypes](#setlinetypes)(List&lt;Integer&gt;) |  |
| [setSecondDirX](#setseconddirx)(double) |  |
| [setSecondDirY](#setseconddiry)(double) |  |
| [setStyle](#setstyle)(HatchStyle) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

## Other Members

| Name | Description |
| --- | --- |
| enum [HatchStyle](../../com.aspose.cad.fileformats.cgm.commands/hatchstyledefinition.hatchstyle) |  |

### HatchStyleDefinition(CgmFile) {#constructor}

Initializes a new instance of the HatchStyleDefinition class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### HatchStyleDefinition(CgmFile, int, HatchStyle, double, double, double, double, double, int[], int[]) {#constructor_1}

Initializes a new instance of the HatchStyleDefinition class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| index | int |  |
| style | HatchStyle |  |
| firstX | double |  |
| firstY | double |  |
| secondX | double |  |
| secondY | double |  |
| cycleLength | double |  |
| gapWidths | int[] |  |
| lineTypes | int[] |  |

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

### getCycleLength() {#getcyclelength}

```java
public final double getCycleLength()
```

**Returns:** double

### getFirstDirX() {#getfirstdirx}

```java
public final double getFirstDirX()
```

**Returns:** double

### getFirstDirY() {#getfirstdiry}

```java
public final double getFirstDirY()
```

**Returns:** double

### getGapWidths() {#getgapwidths}

```java
public final List<Integer> getGapWidths()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Integer](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html)>

### getIndex() {#getindex}

```java
public final int getIndex()
```

**Returns:** int

### getLineTypes() {#getlinetypes}

```java
public final List<Integer> getLineTypes()
```

**Returns:** [List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Integer](https://docs.oracle.com/javase/8/docs/api/java/lang/Integer.html)>

### getSecondDirX() {#getseconddirx}

```java
public final double getSecondDirX()
```

**Returns:** double

### getSecondDirY() {#getseconddiry}

```java
public final double getSecondDirY()
```

**Returns:** double

### getStyle() {#getstyle}

```java
public final HatchStyleDefinition.HatchStyle getStyle()
```

**Returns:** HatchStyle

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

### setCycleLength(double) {#setcyclelength}

```java
public final void setCycleLength(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setFirstDirX(double) {#setfirstdirx}

```java
public final void setFirstDirX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setFirstDirY(double) {#setfirstdiry}

```java
public final void setFirstDirY(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setGapWidths(List&lt;Integer&gt;) {#setgapwidths}

```java
public final void setGapWidths(List<Integer> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Integer> |  |

### setIndex(int) {#setindex}

```java
public final void setIndex(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setLineTypes(List&lt;Integer&gt;) {#setlinetypes}

```java
public final void setLineTypes(List<Integer> value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | List<Integer> |  |

### setSecondDirX(double) {#setseconddirx}

```java
public final void setSecondDirX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setSecondDirY(double) {#setseconddiry}

```java
public final void setSecondDirY(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setStyle(HatchStyle) {#setstyle}

```java
public final void setStyle(HatchStyleDefinition.HatchStyle value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | HatchStyle |  |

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

