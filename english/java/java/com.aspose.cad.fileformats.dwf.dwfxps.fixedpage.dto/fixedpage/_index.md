---
title: "FixedPage Class"
linktitle: "FixedPage"
articleTitle: "FixedPage"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto.FixedPage class. The fixed page. The FixedPage element contains the contents of a page and is the root el..."
type: docs
weight: 90
url: "/java/com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/fixedpage/"
keywords: "FixedPage, com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## FixedPage class

The fixed page.
The FixedPage element contains the contents of a page and is the root element of a FixedPage part.
The fixed page contains the elements that together form the basis for all markings rendered on the page: Paths, [Glyphs](../glyphs/),
and the optional [Canvas](../canvas/) grouping element.

```java
public class FixedPage
```

## Constructors

| Name | Description |
| --- | --- |
| [FixedPage](#constructor)() | Initializes a new instance of the FixedPage class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBleedBox](#getbleedbox)() | Returns the bleed box. Specifies the union of the ContentBox and the bounding box of all graphical content intended to appear on the final printed and trimmed page. Contains a list of four coordinate values (BleedOriginX, BleedOriginY, BleedWidth, BleedHeight), expressed as comma-separated real numbers.If omitted, the default value is (0,0, Width, Height). |
| [getClass](#getclass)() |  |
| [getContentBox](#getcontentbox)() | Returns the content box. Specifies the area of the page containing image content that is to be fit within the image area when printing or viewing.Contains a list of four coordinate values(ContentOriginX, ContentOriginY, ContentWidth, ContentHeight), expressed as comma-separated real numbers.Specifying a value is RECOMMENDED. If omitted, the default value is (0,0,Width,Height). |
| [getFixedPageResources](#getfixedpageresources)() | Returns the fixed page resources. Fixed page markup supports the use of resources. A resource is a reusable property value that is expressed in markup, identified by a key, and stored in a resource dictionary. In general, any property value that can be expressed using property element syntax can be held in a resource dictionary. |
| [getHeight](#getheight)() | Returns the height. Height of the page, expressed as a real number in units of the effective coordinate space. |
| [getItems](#getitems)() | Returns the elements array. The fixed page contains the elements that together form the basis for all markings rendered on the page: Paths, Glyphs, and the optional Canvas grouping element. |
| [getLanguage](#getlanguage)() | Returns the language. Specifies the default language used for the current element and for any child or descendant elements. The language is specified according to RFC 3066. |
| [getName](#getname)() | Returns the name. Contains a string value that identifies the current element as a named, addressable point in the document for the purpose of hyperlinking. |
| [getWidth](#getwidth)() | Returns the width. Width of the page, expressed as a real number in units of the effective coordinate space. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setBleedBox](#setbleedbox)(String) | Sets the bleed box. Specifies the union of the ContentBox and the bounding box of all graphical content intended to appear on the final printed and trimmed page. Contains a list of four coordinate values (BleedOriginX, BleedOriginY, BleedWidth, BleedHeight), expressed as comma-separated real numbers.If omitted, the default value is (0,0, Width, Height). |
| [setContentBox](#setcontentbox)(String) | Sets the content box. Specifies the area of the page containing image content that is to be fit within the image area when printing or viewing.Contains a list of four coordinate values(ContentOriginX, ContentOriginY, ContentWidth, ContentHeight), expressed as comma-separated real numbers.Specifying a value is RECOMMENDED. If omitted, the default value is (0,0,Width,Height). |
| [setFixedPageResources](#setfixedpageresources)(Resources) | Sets the fixed page resources. Fixed page markup supports the use of resources. A resource is a reusable property value that is expressed in markup, identified by a key, and stored in a resource dictionary. In general, any property value that can be expressed using property element syntax can be held in a resource dictionary. |
| [setHeight](#setheight)(double) | Sets the height. Height of the page, expressed as a real number in units of the effective coordinate space. |
| [setItems](#setitems)(Object[]) | Sets the elements array. The fixed page contains the elements that together form the basis for all markings rendered on the page: Paths, Glyphs, and the optional Canvas grouping element. |
| [setLanguage](#setlanguage)(String) | Sets the language. Specifies the default language used for the current element and for any child or descendant elements. The language is specified according to RFC 3066. |
| [setName](#setname)(String) | Sets the name. Contains a string value that identifies the current element as a named, addressable point in the document for the purpose of hyperlinking. |
| [setWidth](#setwidth)(double) | Sets the width. Width of the page, expressed as a real number in units of the effective coordinate space. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### FixedPage() {#constructor}

Initializes a new instance of the FixedPage class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBleedBox() {#getbleedbox}

Returns the bleed box.
Specifies the union of the ContentBox and the bounding box of all graphical content intended to appear on the final printed
and trimmed page. Contains a list of four coordinate values (BleedOriginX, BleedOriginY, BleedWidth, BleedHeight),
expressed as comma-separated real numbers.If omitted, the default value is (0,0, Width, Height).

```java
public final String getBleedBox()
```

**Returns:** the bleed box. Specifies the union of the ContentBox and the bounding box of all graphical content intended to appear on the final printed and trimmed page. Contains a list of four coordinate values (BleedOriginX, BleedOriginY, BleedWidth, BleedHeight), expressed as comma-separated real numbers.If omitted, the default value is (0,0, Width, Height).

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getContentBox() {#getcontentbox}

Returns the content box.
Specifies the area of the page containing image content that is to be fit within the image area
when printing or viewing.Contains a list of four coordinate values(ContentOriginX, ContentOriginY, ContentWidth, ContentHeight),
expressed as comma-separated real numbers.Specifying a value is RECOMMENDED. If omitted, the default value is (0,0,Width,Height).

```java
public final String getContentBox()
```

**Returns:** the content box. Specifies the area of the page containing image content that is to be fit within the image area when printing or viewing.Contains a list of four coordinate values(ContentOriginX, ContentOriginY, ContentWidth, ContentHeight), expressed as comma-separated real numbers.Specifying a value is RECOMMENDED. If omitted, the default value is (0,0,Width,Height).

### getFixedPageResources() {#getfixedpageresources}

Returns the fixed page resources.
Fixed page markup supports the use of resources.
A resource is a reusable property value that is expressed in markup, identified by a key, and stored in a resource dictionary.
In general, any property value that can be expressed using property element syntax can be held in a resource dictionary.

```java
public final Resources getFixedPageResources()
```

**Returns:** the fixed page resources. Fixed page markup supports the use of resources. A resource is a reusable property value that is expressed in markup, identified by a key, and stored in a resource dictionary. In general, any property value that can be expressed using property element syntax can be held in a resource dictionary.

### getHeight() {#getheight}

Returns the height.
Height of the page, expressed as a real number
in units of the effective coordinate space.

```java
public final double getHeight()
```

**Returns:** the height. Height of the page, expressed as a real number in units of the effective coordinate space.

### getItems() {#getitems}

Returns the elements array.
The fixed page contains the elements that together form the basis for all markings rendered on the page: Paths, Glyphs,
and the optional Canvas grouping element.

```java
public final Object[] getItems()
```

**Returns:** the elements array. The fixed page contains the elements that together form the basis for all markings rendered on the page: Paths, Glyphs, and the optional Canvas grouping element.

### getLanguage() {#getlanguage}

Returns the language.
Specifies the default language used for the current element and for any child or descendant elements.
The language is specified according to RFC 3066.

```java
public final String getLanguage()
```

**Returns:** the language. Specifies the default language used for the current element and for any child or descendant elements. The language is specified according to RFC 3066.

### getName() {#getname}

Returns the name.
Contains a string value that identifies the current element as a named,
addressable point in the document for the purpose of hyperlinking.

```java
public final String getName()
```

**Returns:** the name. Contains a string value that identifies the current element as a named, addressable point in the document for the purpose of hyperlinking.

### getWidth() {#getwidth}

Returns the width.
Width of the page, expressed as a real number
in units of the effective coordinate space.

```java
public final double getWidth()
```

**Returns:** the width. Width of the page, expressed as a real number in units of the effective coordinate space.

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

### setBleedBox(String) {#setbleedbox}

Sets the bleed box.
Specifies the union of the ContentBox and the bounding box of all graphical content intended to appear on the final printed
and trimmed page. Contains a list of four coordinate values (BleedOriginX, BleedOriginY, BleedWidth, BleedHeight),
expressed as comma-separated real numbers.If omitted, the default value is (0,0, Width, Height).

```java
public final void setBleedBox(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the bleed box. Specifies the union of the ContentBox and the bounding box of all graphical content intended to appear on the final printed and trimmed page. Contains a list of four coordinate values (BleedOriginX, BleedOriginY, BleedWidth, BleedHeight), expressed as comma-separated real numbers.If omitted, the default value is (0,0, Width, Height). |

### setContentBox(String) {#setcontentbox}

Sets the content box.
Specifies the area of the page containing image content that is to be fit within the image area
when printing or viewing.Contains a list of four coordinate values(ContentOriginX, ContentOriginY, ContentWidth, ContentHeight),
expressed as comma-separated real numbers.Specifying a value is RECOMMENDED. If omitted, the default value is (0,0,Width,Height).

```java
public final void setContentBox(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the content box. Specifies the area of the page containing image content that is to be fit within the image area when printing or viewing.Contains a list of four coordinate values(ContentOriginX, ContentOriginY, ContentWidth, ContentHeight), expressed as comma-separated real numbers.Specifying a value is RECOMMENDED. If omitted, the default value is (0,0,Width,Height). |

### setFixedPageResources(Resources) {#setfixedpageresources}

Sets the fixed page resources.
Fixed page markup supports the use of resources.
A resource is a reusable property value that is expressed in markup, identified by a key, and stored in a resource dictionary.
In general, any property value that can be expressed using property element syntax can be held in a resource dictionary.

```java
public final void setFixedPageResources(Resources value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Resources | the fixed page resources. Fixed page markup supports the use of resources. A resource is a reusable property value that is expressed in markup, identified by a key, and stored in a resource dictionary. In general, any property value that can be expressed using property element syntax can be held in a resource dictionary. |

### setHeight(double) {#setheight}

Sets the height.
Height of the page, expressed as a real number
in units of the effective coordinate space.

```java
public final void setHeight(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the height. Height of the page, expressed as a real number in units of the effective coordinate space. |

### setItems(Object[]) {#setitems}

Sets the elements array.
The fixed page contains the elements that together form the basis for all markings rendered on the page: Paths, Glyphs,
and the optional Canvas grouping element.

```java
public final void setItems(Object[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object[] | the elements array. The fixed page contains the elements that together form the basis for all markings rendered on the page: Paths, Glyphs, and the optional Canvas grouping element. |

### setLanguage(String) {#setlanguage}

Sets the language.
Specifies the default language used for the current element and for any child or descendant elements.
The language is specified according to RFC 3066.

```java
public final void setLanguage(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the language. Specifies the default language used for the current element and for any child or descendant elements. The language is specified according to RFC 3066. |

### setName(String) {#setname}

Sets the name.
Contains a string value that identifies the current element as a named,
addressable point in the document for the purpose of hyperlinking.

```java
public final void setName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the name. Contains a string value that identifies the current element as a named, addressable point in the document for the purpose of hyperlinking. |

### setWidth(double) {#setwidth}

Sets the width.
Width of the page, expressed as a real number
in units of the effective coordinate space.

```java
public final void setWidth(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the width. Width of the page, expressed as a real number in units of the effective coordinate space. |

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

