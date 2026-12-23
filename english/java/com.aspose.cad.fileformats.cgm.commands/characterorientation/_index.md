---
title: "CharacterOrientation Class"
linktitle: "CharacterOrientation"
articleTitle: "CharacterOrientation"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cgm.commands.CharacterOrientation class."
type: docs
weight: 350
url: "/java/com.aspose.cad.fileformats.cgm.commands/characterorientation/"
keywords: "CharacterOrientation, com.aspose.cad.fileformats.cgm.commands, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CharacterOrientation class



```java
public class CharacterOrientation extends Command
```

## Constructors

| Name | Description |
| --- | --- |
| [CharacterOrientation](#constructor)(CgmFile) | Initializes a new instance of the CharacterOrientation class. |
| [CharacterOrientation](#constructor_1)(CgmFile, double, double, double, double) | Initializes a new instance of the CharacterOrientation class. |

## Methods

| Name | Description |
| --- | --- |
| static [assert_](../../com.aspose.cad.fileformats.cgm.commands/command/#assert_)(boolean, String) |  |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getElementClass](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementclass)() |  |
| [getElementId](../../com.aspose.cad.fileformats.cgm.commands/command/#getelementid)() |  |
| [getXbase](#getxbase)() |  |
| [getXup](#getxup)() |  |
| [getYbase](#getybase)() |  |
| [getyup](#getyup)() |  |
| [hashCode](#hashcode)() |  |
| [isDownToUp](#isdowntoup)() |  |
| [isLeftToRight](#islefttoright)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [readFromBinary](#readfrombinary)(IBinaryReader) | Reads the binary data from the reader |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [writeAsBinary](#writeasbinary)(IBinaryWriter) | Writes/exports the command as binary mode |
| [writeAsClearText](#writeascleartext)(IClearTextWriter) | Writes/exports the command as clear text mode |

### CharacterOrientation(CgmFile) {#constructor}

Initializes a new instance of the CharacterOrientation class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |

### CharacterOrientation(CgmFile, double, double, double, double) {#constructor_1}

Initializes a new instance of the CharacterOrientation class.

| Parameter | Type | Description |
| --- | --- | --- |
| container | CgmFile |  |
| xUp | double |  |
| yUp | double |  |
| xBase | double |  |
| yBase | double |  |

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

### getXbase() {#getxbase}

```java
public final double getXbase()
```

**Returns:** double

### getXup() {#getxup}

```java
public final double getXup()
```

**Returns:** double

### getYbase() {#getybase}

```java
public final double getYbase()
```

**Returns:** double

### getyup() {#getyup}

```java
public final double getyup()
```

**Returns:** double

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isDownToUp() {#isdowntoup}

```java
public final boolean isDownToUp()
```

**Returns:** boolean

### isLeftToRight() {#islefttoright}

```java
public final boolean isLeftToRight()
```

**Returns:** boolean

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

