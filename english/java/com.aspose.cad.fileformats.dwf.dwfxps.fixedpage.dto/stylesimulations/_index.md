---
title: "StyleSimulations Class"
linktitle: "StyleSimulations"
articleTitle: "StyleSimulations"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto.StyleSimulations class. The style simulations. Synthetic style simulations can be applied to the shape of..."
type: docs
weight: 310
url: "/java/com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/stylesimulations/"
keywords: "StyleSimulations, com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## StyleSimulations class

The style simulations.
Synthetic style simulations can be applied to the shape of the glyphs
by using the StyleSimulations attribute.
Style simulations can be applied in addition to the designed style of a font.
The default value for the StyleSimulations attribute is None,
in which case the shapes of glyphs are not modified from their original design.

```java
public class StyleSimulations
```

## Constructors

| Name | Description |
| --- | --- |
| [StyleSimulations](#constructor)() | Initializes a new instance of the StyleSimulations class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

## Fields

| Name | Description |
| --- | --- |
| static BOLD_ITALIC_SIMULATION | The bold italic simulation. Both BoldSimulation and ItalicSimulation are applied. |
| static BOLD_SIMULATION | The bold simulation. Synthetic emboldening is applied by geometrically widening the strokes of glyphs by 1% of the EM size for each of the two boundaries of the stroke, so that the centers of strokes remain at the same position relative to the character coordinate system. |
| static ITALIC_SIMULATION | The italic simulation. Synthetic italicizing is applied to glyphs with an IsSideways value of false by skewing the top edge of the alignment box of the character by 20° to the right, relative to the baseline of the character. |
| static NONE | The none. The shapes of glyphs are not modified from their original design. |

### StyleSimulations() {#constructor}

Initializes a new instance of the StyleSimulations class.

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

### See Also

* namespace [com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto](../../com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/)
* assembly [Aspose.CAD](../../)

