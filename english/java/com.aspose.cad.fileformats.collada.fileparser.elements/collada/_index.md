---
title: "Collada Class"
linktitle: "Collada"
articleTitle: "Collada"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Collada class. The COLLADA element declares the root of the document that comprises some of the conten..."
type: docs
weight: 170
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/collada/"
keywords: "Collada, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Collada class

The COLLADA element declares the root of the document that comprises some of the content in the COLLADA schema.

```java
public class Collada extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Collada](#constructor)() | Initializes a new instance of the `Collada` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getAsset](#getasset)() | Returns the asset element. |
| [getBase](#getbase)() | Returns the base. The base attribute allows you to define the base URI for this COLLADA document. |
| [getClass](#getclass)() |  |
| [getExtra](#getextra)() | Returns the extra. |
| [getItems](#getitems)() | Returns the libraries items. |
| [getScene](#getscene)() | Returns the scene. The scene embodies the entire set of information that can be visualized from the contents of a COLLADA resource. The scene element declares the base of the scene hierarchy or scene graph. The scene contains elements that comprise much of the visual and transformational information content as created by the authoring tools. |
| [getVersion](#getversion)() | Returns the version. The version attribute is the COLLADA schema revision with which the instance document conforms. Required Attribute. |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setAsset](#setasset)(Asset) | Sets the asset element. |
| [setBase](#setbase)(String) | Sets the base. The base attribute allows you to define the base URI for this COLLADA document. |
| [setExtra](#setextra)(Extra[]) | Sets the extra. |
| [setItems](#setitems)(ColladaElement[]) | Sets the libraries items. |
| [setScene](#setscene)(Scene) | Sets the scene. The scene embodies the entire set of information that can be visualized from the contents of a COLLADA resource. The scene element declares the base of the scene hierarchy or scene graph. The scene contains elements that comprise much of the visual and transformational information content as created by the authoring tools. |
| [setVersion](#setversion)(String) | Sets the version. The version attribute is the COLLADA schema revision with which the instance document conforms. Required Attribute. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Collada() {#constructor}

Initializes a new instance of the [`Collada`](../collada/) class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAsset() {#getasset}

Returns the asset element.

```java
public final Asset getAsset()
```

**Returns:** the asset element.

### getBase() {#getbase}

Returns the base. The base attribute allows you to define the base URI for this COLLADA document.

```java
public final String getBase()
```

**Returns:** the base. The base attribute allows you to define the base URI for this COLLADA document.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getExtra() {#getextra}

Returns the extra.

```java
public final Extra[] getExtra()
```

**Returns:** the extra.

### getItems() {#getitems}

Returns the libraries items.

```java
public final ColladaElement[] getItems()
```

**Returns:** the libraries items.

### getScene() {#getscene}

Returns the scene. The scene embodies the entire set of information that can be visualized from the contents of a COLLADA resource. The scene element declares the base of the scene hierarchy or scene graph. The scene contains elements that comprise much of the visual and transformational information content as created by the authoring tools.

```java
public final Scene getScene()
```

**Returns:** the scene. The scene embodies the entire set of information that can be visualized from the contents of a COLLADA resource. The scene element declares the base of the scene hierarchy or scene graph. The scene contains elements that comprise much of the visual and transformational information content as created by the authoring tools.

### getVersion() {#getversion}

Returns the version. The version attribute is the COLLADA schema revision with which the instance document conforms. Required Attribute.

```java
public final String getVersion()
```

**Returns:** the version. The version attribute is the COLLADA schema revision with which the instance document conforms. Required Attribute.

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

### setAsset(Asset) {#setasset}

Sets the asset element.

```java
public final void setAsset(Asset value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Asset | The value to set. |

### setBase(String) {#setbase}

Sets the base. The base attribute allows you to define the base URI for this COLLADA document.

```java
public final void setBase(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

### setExtra(Extra[]) {#setextra}

Sets the extra.

```java
public final void setExtra(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | The value to set. |

### setItems(ColladaElement[]) {#setitems}

Sets the libraries items.

```java
public final void setItems(ColladaElement[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | ColladaElement[] | The value to set. |

### setScene(Scene) {#setscene}

Sets the scene. The scene embodies the entire set of information that can be visualized from the contents of a COLLADA resource. The scene element declares the base of the scene hierarchy or scene graph. The scene contains elements that comprise much of the visual and transformational information content as created by the authoring tools.

```java
public final void setScene(Scene value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Scene | The value to set. |

### setVersion(String) {#setversion}

Sets the version. The version attribute is the COLLADA schema revision with which the instance document conforms. Required Attribute.

```java
public final void setVersion(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | The value to set. |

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

* class [ColladaElement](../colladaelement/)
* namespace [com.aspose.cad.fileformats.collada.fileparser.elements](../../com.aspose.cad.fileformats.collada.fileparser.elements/)
* assembly [Aspose.CAD](../../)

