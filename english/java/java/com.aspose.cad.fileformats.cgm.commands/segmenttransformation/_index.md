---
title: "SegmentTransformation Class"
linktitle: "SegmentTransformation"
articleTitle: "SegmentTransformation"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.SegmentTransformation class. Class=8, ElementId=4"
type: docs
weight: 1920
url: "/java/com.aspose.cad.fileformats.cgm.commands/segmenttransformation/"
keywords: "SegmentTransformation, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## SegmentTransformation class

Class=8, ElementId=4

```java
public class SegmentTransformation extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [SegmentTransformation](#constructor)(CgmFile) | Initializes a new instance of the SegmentTransformation class. |
| [SegmentTransformation](#constructor_1)(CgmFile, int, double, double, double, double, double, double) | Initializes a new instance of the SegmentTransformation class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getIdentifier](#getidentifier)() |  |
| [getRotationX](#getrotationx)() |  |
| [getRotationY](#getrotationy)() |  |
| [getScaleX](#getscalex)() |  |
| [getScaleY](#getscaley)() |  |
| [getTranslationX](#gettranslationx)() |  |
| [getTranslationY](#gettranslationy)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [setIdentifier](#setidentifier)(int) |  |
| [setRotationX](#setrotationx)(double) |  |
| [setRotationY](#setrotationy)(double) |  |
| [setScaleX](#setscalex)(double) |  |
| [setScaleY](#setscaley)(double) |  |
| [setTranslationX](#settranslationx)(double) |  |
| [setTranslationY](#settranslationy)(double) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### SegmentTransformation(CgmFile) {#constructor}

Initializes a new instance of the SegmentTransformation class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### SegmentTransformation(CgmFile, int, double, double, double, double, double, double) {#constructor_1}

Initializes a new instance of the SegmentTransformation class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| id | int |  |
| scaleX | double |  |
| rotationX | double |  |
| rotationY | double |  |
| scaleY | double |  |
| translationX | double |  |
| translationY | double |  |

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

### getIdentifier() {#getidentifier}

```java
public final int getIdentifier()
```

**Returns:** int

### getRotationX() {#getrotationx}

```java
public final double getRotationX()
```

**Returns:** double

### getRotationY() {#getrotationy}

```java
public final double getRotationY()
```

**Returns:** double

### getScaleX() {#getscalex}

```java
public final double getScaleX()
```

**Returns:** double

### getScaleY() {#getscaley}

```java
public final double getScaleY()
```

**Returns:** double

### getTranslationX() {#gettranslationx}

```java
public final double getTranslationX()
```

**Returns:** double

### getTranslationY() {#gettranslationy}

```java
public final double getTranslationY()
```

**Returns:** double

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

### setIdentifier(int) {#setidentifier}

```java
public final void setIdentifier(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

### setRotationX(double) {#setrotationx}

```java
public final void setRotationX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setRotationY(double) {#setrotationy}

```java
public final void setRotationY(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setScaleX(double) {#setscalex}

```java
public final void setScaleX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setScaleY(double) {#setscaley}

```java
public final void setScaleY(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setTranslationX(double) {#settranslationx}

```java
public final void setTranslationX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

### setTranslationY(double) {#settranslationy}

```java
public final void setTranslationY(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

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

