---
title: "ColorTranslator Class"
linktitle: "ColorTranslator"
articleTitle: "ColorTranslator"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.ColorTranslator class. Translates colors to and from GDI+ Color structures. This class cannot be inherited."
type: docs
weight: 180
url: "/java/com.aspose.cad/colortranslator/"
keywords: "ColorTranslator, com.aspose.cad, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ColorTranslator class

Translates colors to and from GDI+ [Color](../color/) structures. This class cannot be inherited.

```java
public final class ColorTranslator
```

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| static [fromHtml](#fromhtml)(String) | Takes color from the HTML color. |
| static [fromOle](#fromole)(int) | Takes color from the OLE color. |
| static [fromWin32](#fromwin32)(int) | Takes color from the HTML color. |
| [getClass](#getclass)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| static [toHtml](#tohtml)(Color) | Creates HTML color from the color. |
| static [toOle](#toole)(Color) | Translates OLE color to color. |
| [toString](#tostring)() |  |
| static [toWin32](#towin32)(Color) | Translates the color to win32 color. |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### fromHtml(String) {#fromhtml}

Takes color from the HTML color.

```java
public static Color fromHtml(String htmlColor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| htmlColor | String | HTML color. |

**Returns:** The color.

### fromOle(int) {#fromole}

Takes color from the OLE color.

```java
public static Color fromOle(int oleColor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| oleColor | int | OLE color. |

**Returns:** The color.

### fromWin32(int) {#fromwin32}

Takes color from the HTML color.

```java
public static Color fromWin32(int win32Color)
```

| Parameter | Type | Description |
| --- | --- | --- |
| win32Color | int | Win32 color. |

**Returns:** The color.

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

### toHtml(Color) {#tohtml}

Creates HTML color from the color.

```java
public static String toHtml(Color c)
```

| Parameter | Type | Description |
| --- | --- | --- |
| c | Color | The color class. |

**Returns:** The html string color.

### toOle(Color) {#toole}

Translates OLE color to color.

```java
public static int toOle(Color c)
```

| Parameter | Type | Description |
| --- | --- | --- |
| c | Color | The color. |

**Returns:** The OLE color.

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toWin32(Color) {#towin32}

Translates the color to win32 color.

```java
public static int toWin32(Color c)
```

| Parameter | Type | Description |
| --- | --- | --- |
| c | Color | The color. |

**Returns:** The win32 color.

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

* namespace [com.aspose.cad](../../com.aspose.cad/)
* assembly [Aspose.CAD](../../)

