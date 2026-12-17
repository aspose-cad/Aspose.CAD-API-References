---
title: "MultiPageOptions Class"
linktitle: "MultiPageOptions"
articleTitle: "MultiPageOptions"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.imageoptions.MultiPageOptions class. Base class for multiple pages supported formats"
type: docs
weight: 320
url: "/java/com.aspose.cad.imageoptions/multipageoptions/"
keywords: "MultiPageOptions, com.aspose.cad.imageoptions, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## MultiPageOptions class

Base class for multiple pages supported formats

```java
public class MultiPageOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [MultiPageOptions](#constructor)() | Initializes a new instance of the `MultiPageOptions` class. |
| [MultiPageOptions](#constructor_1)(Integer[]) | Initializes a new instance of the `MultiPageOptions` class. |
| [MultiPageOptions](#constructor_2)(Integer[], Rectangle) | Initializes a new instance of the `MultiPageOptions` class. |
| [MultiPageOptions](#constructor_3)(String[]) | Initializes a new instance of the `MultiPageOptions` class. |
| [MultiPageOptions](#constructor_4)(String[], Rectangle) | Initializes a new instance of the `MultiPageOptions` class. |
| [MultiPageOptions](#constructor_5)(IntRange[]) | Initializes a new instance of the `MultiPageOptions` class. |
| [MultiPageOptions](#constructor_6)(IntRange[], Rectangle) | Initializes a new instance of the `MultiPageOptions` class. |
| [MultiPageOptions](#constructor_7)(IntRange) | Initializes a new instance of the `MultiPageOptions` class. |
| [MultiPageOptions](#constructor_8)(IntRange, Rectangle) | Initializes a new instance of the `MultiPageOptions` class. |
| [MultiPageOptions](#constructor_9)(int) | Initializes a new instance of the `MultiPageOptions` class. |
| [MultiPageOptions](#constructor_10)(int, Rectangle) | Initializes a new instance of the `MultiPageOptions` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getExportArea](#getexportarea)() | Returns the export area. |
| [getMode](#getmode)() | Returns the mode. |
| [getOutputLayersNames](#getoutputlayersnames)() | Returns the output layers names(Works if export format supports layers naming, for example for Psd) |
| [getPageTitles](#getpagetitles)() | Returns the page titles. |
| [getPages](#getpages)() | Returns the pages. |
| [hashCode](#hashcode)() |  |
| [initPages](#initpages)(IntRange[]) | Initializes the pages from ranges array |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setExportArea](#setexportarea)(Rectangle) | Sets the export area. |
| [setMode](#setmode)(int) | Sets the mode. |
| [setOutputLayersNames](#setoutputlayersnames)(String[]) | Sets the output layers names(Works if export format supports layers naming, for example for Psd) |
| [setPageTitles](#setpagetitles)(String[]) | Sets the page titles. |
| [setPages](#setpages)(Integer[]) | Sets the pages. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### MultiPageOptions() {#constructor}

Initializes a new instance of the `MultiPageOptions` class.

### MultiPageOptions(Integer[]) {#constructor_1}

Initializes a new instance of the `MultiPageOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| pages | Integer[] | The pages. |

### MultiPageOptions(Integer[], Rectangle) {#constructor_2}

Initializes a new instance of the `MultiPageOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| pages | Integer[] | The array of pages. |
| exportArea | Rectangle | The export area. |

### MultiPageOptions(String[]) {#constructor_3}

Initializes a new instance of the `MultiPageOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| pageTitles | String[] | The page titles. |

### MultiPageOptions(String[], Rectangle) {#constructor_4}

Initializes a new instance of the `MultiPageOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| pageTitles | String[] | The page titles. |
| exportArea | Rectangle | The export area. |

### MultiPageOptions(IntRange[]) {#constructor_5}

Initializes a new instance of the `MultiPageOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| ranges | IntRange[] | The `IntRange`. |

### MultiPageOptions(IntRange[], Rectangle) {#constructor_6}

Initializes a new instance of the `MultiPageOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| ranges | IntRange[] | The `IntRange`. |
| exportArea | Rectangle | The export area. |

### MultiPageOptions(IntRange) {#constructor_7}

Initializes a new instance of the `MultiPageOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| range | IntRange | The `IntRange`. |

### MultiPageOptions(IntRange, Rectangle) {#constructor_8}

Initializes a new instance of the `MultiPageOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| range | IntRange | The `IntRange`. |
| exportArea | Rectangle | The export area. |

### MultiPageOptions(int) {#constructor_9}

Initializes a new instance of the `MultiPageOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| page | int | The page index. |

### MultiPageOptions(int, Rectangle) {#constructor_10}

Initializes a new instance of the `MultiPageOptions` class.

| Parameter | Type | Description |
| --- | --- | --- |
| page | int | The page index. |
| exportArea | Rectangle | The export area. |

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

### getExportArea() {#getexportarea}

Returns the export area.

The export area.

```java
public Rectangle getExportArea()
```

**Returns:** the export area.

### getMode() {#getmode}

Returns the mode.

The mode.

```java
public int getMode()
```

**Returns:** the mode.

### getOutputLayersNames() {#getoutputlayersnames}

Returns the output layers names(Works if export format supports layers naming, for example for Psd)

The output layers names.

```java
public String[] getOutputLayersNames()
```

**Returns:** the output layers names(Works if export format supports layers naming, for example for Psd) The output layers names.

### getPageTitles() {#getpagetitles}

Returns the page titles.

The page titles.

```java
public String[] getPageTitles()
```

**Returns:** the page titles.

### getPages() {#getpages}

Returns the pages.

The pages.

```java
public Integer[] getPages()
```

**Returns:** the pages.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### initPages(IntRange[]) {#initpages}

Initializes the pages from ranges array

```java
public void initPages(IntRange[] ranges)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ranges | IntRange[] | The ranges. |

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setExportArea(Rectangle) {#setexportarea}

Sets the export area.

The export area.

```java
public void setExportArea(Rectangle value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Rectangle | the export area. |

### setMode(int) {#setmode}

Sets the mode.

The mode.

```java
public void setMode(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the mode. |

### setOutputLayersNames(String[]) {#setoutputlayersnames}

Sets the output layers names(Works if export format supports layers naming, for example for Psd)

The output layers names.

```java
public void setOutputLayersNames(String[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String[] | the output layers names(Works if export format supports layers naming, for example for Psd) The output layers names. |

### setPageTitles(String[]) {#setpagetitles}

Sets the page titles.

The page titles.

```java
public void setPageTitles(String[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String[] | the page titles. |

### setPages(Integer[]) {#setpages}

Sets the pages.

The pages.

```java
public void setPages(Integer[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Integer[] | the pages. |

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

* namespace [com.aspose.cad.imageoptions](../../com.aspose.cad.imageoptions/)
* assembly [Aspose.CAD](../../)

