---
title: "JsonContent Class"
linktitle: "JsonContent"
articleTitle: "JsonContent"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.io.JsonContent class. Represents an immutable json object stored in memory. The data structure is stored in memory as a DOM, u..."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.glb.io/jsoncontent/"
keywords: "JsonContent, com.aspose.cad.fileformats.glb.io, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## JsonContent class

Represents an immutable json object stored in memory.

The data structure is stored in memory as a DOM, using standard objects and collections.`
`
Use `Serialize(object, JSONOPTIONS)` and `Deserialize{T}(JSONOPTIONS)` to convert to your types.`
`
Use `Parse(JsonDocument)` and `ToJson(JSONOPTIONS)` to convert from/to raw json text.`
`

```java
public final class JsonContent extends com.aspose.ms.lang.Struct<JsonContent> implements com.aspose.ms.System.ICloneable, com.aspose.ms.System.IEquatable<JsonContent>, Cloneable
```

## Constructors

| Name | Description |
| --- | --- |
| [JsonContent](#constructor)() | Initializes a new instance of the JsonContent class. |

## Methods

| Name | Description |
| --- | --- |
| [Clone](#clone)() |  |
| [CloneTo](#cloneto)(JsonContent) |  |
| static [areEqualByContent](#areequalbycontent)(JsonContent, JsonContent, float) | Compares two `JsonContent` objects for equality. |
| [clone](#clone)() |  |
| static [createFrom](#createfrom)(IConvertible) |  |
| static [createFrom](#createfrom_1)(IList) |  |
| static [createFrom](#createfrom_2)(IDictionary) |  |
| [deepClone](#deepclone)() |  |
| [deepClone_Rename_Namesake](#deepclone_rename_namesake)() |  |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(JsonContent) |  |
| [getClass](#getclass)() |  |
| [getContent](#getcontent)() | Returns the dynamic json structure. |
| [getNode](#getnode)(IConvertible...) |  |
| [getValue](#getvalue)(IConvertible...) |  |
| [hashCode](#hashcode)() |  |
| static [isEquals](#isequals)(JsonContent, JsonContent) |  |
| static [isJsonSerializable](#isjsonserializable)(Object) |  |
| static [isJsonSerializable](#isjsonserializable_1)(Object, Object[]) |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| static [to_JsonContent](#to_jsoncontent)(boolean) |  |
| static [to_JsonContent](#to_jsoncontent_1)(String) |  |
| static [to_JsonContent](#to_jsoncontent_2)(int) |  |
| static [to_JsonContent](#to_jsoncontent_3)(long) |  |
| static [to_JsonContent](#to_jsoncontent_4)(float) |  |
| static [to_JsonContent](#to_jsoncontent_5)(double) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### JsonContent() {#constructor}

Initializes a new instance of the JsonContent class.

### Clone() {#clone}

```java
public JsonContent Clone()
```

**Returns:** [JsonContent](../../com.aspose.cad.fileformats.glb.io/jsoncontent/)

### CloneTo(JsonContent) {#cloneto}

```java
public void CloneTo(JsonContent that)
```

| Parameter | Type | Description |
| --- | --- | --- |
| that | JsonContent |  |

### areEqualByContent(JsonContent, JsonContent, float) {#areequalbycontent}

Compares two [`JsonContent`](../jsoncontent/) objects for equality.

```java
public static boolean areEqualByContent(JsonContent a, JsonContent b, float precission)
```

| Parameter | Type | Description |
| --- | --- | --- |
| a | JsonContent | The first object to compare. |
| b | JsonContent | The second object to compare. |
| precission | float | The precission threshold when comparing floating point values. |

**Returns:** true if the objects are considered equal

### clone() {#clone}

```java
public Object clone()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### createFrom(IConvertible) {#createfrom}

```java
public static JsonContent createFrom(com.aspose.ms.System.IConvertible value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IConvertible |  |

**Returns:** [JsonContent](../../com.aspose.cad.fileformats.glb.io/jsoncontent/)

### createFrom(IList) {#createfrom_1}

```java
public static JsonContent createFrom(com.aspose.ms.System.Collections.IList value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IList |  |

**Returns:** [JsonContent](../../com.aspose.cad.fileformats.glb.io/jsoncontent/)

### createFrom(IDictionary) {#createfrom_2}

```java
public static JsonContent createFrom(com.aspose.ms.System.Collections.IDictionary value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | IDictionary |  |

**Returns:** [JsonContent](../../com.aspose.cad.fileformats.glb.io/jsoncontent/)

### deepClone() {#deepclone}

```java
public final JsonContent deepClone()
```

**Returns:** [JsonContent](../../com.aspose.cad.fileformats.glb.io/jsoncontent/)

### deepClone_Rename_Namesake() {#deepclone_rename_namesake}

```java
public final Object deepClone_Rename_Namesake()
```

**Returns:** [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html)

### equals(Object) {#equals}

```java
public boolean equals(Object obj)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj | Object |  |

**Returns:** boolean

### equals(JsonContent) {#equals_1}

```java
public final boolean equals(JsonContent other)
```

| Parameter | Type | Description |
| --- | --- | --- |
| other | JsonContent |  |

**Returns:** boolean

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getContent() {#getcontent}

Returns the dynamic json structure.

The possible value types can be:`
`
- An `IConvertible` object.`
`
- A non empty `IGenericList{T}` object.`
`
- A non empty `IGenericDictionary{String, Object}` object.

```java
public final Object getContent()
```

**Returns:** the dynamic json structure. The possible value types can be: - An `IConvertible` object. - A non empty `IGenericList{T}` object. - A non empty `IGenericDictionary{String, Object}` object.

### getNode(IConvertible...) {#getnode}

```java
public JsonContent getNode(com.aspose.ms.System.IConvertible... path)
```

| Parameter | Type | Description |
| --- | --- | --- |
| path | IConvertible... |  |

**Returns:** [JsonContent](../../com.aspose.cad.fileformats.glb.io/jsoncontent/)

### getValue(IConvertible...) {#getvalue}

```java
public <T extends com.aspose.ms.System.IConvertible> T getValue(com.aspose.ms.System.IConvertible... path)
```

| Parameter | Type | Description |
| --- | --- | --- |
| path | IConvertible... |  |

**Returns:** IConvertible> T

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isEquals(JsonContent, JsonContent) {#isequals}

```java
public static boolean isEquals(JsonContent obj1, JsonContent obj2)
```

| Parameter | Type | Description |
| --- | --- | --- |
| obj1 | JsonContent |  |
| obj2 | JsonContent |  |

**Returns:** boolean

### isJsonSerializable(Object) {#isjsonserializable}

```java
public static boolean isJsonSerializable(Object value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object |  |

**Returns:** boolean

### isJsonSerializable(Object, Object[]) {#isjsonserializable_1}

```java
public static boolean isJsonSerializable(Object value, Object[] invalidValue)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Object |  |
| invalidValue | Object[] |  |

**Returns:** boolean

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

### to_JsonContent(boolean) {#to_jsoncontent}

```java
public static JsonContent to_JsonContent(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean |  |

**Returns:** [JsonContent](../../com.aspose.cad.fileformats.glb.io/jsoncontent/)

### to_JsonContent(String) {#to_jsoncontent_1}

```java
public static JsonContent to_JsonContent(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

**Returns:** [JsonContent](../../com.aspose.cad.fileformats.glb.io/jsoncontent/)

### to_JsonContent(int) {#to_jsoncontent_2}

```java
public static JsonContent to_JsonContent(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int |  |

**Returns:** [JsonContent](../../com.aspose.cad.fileformats.glb.io/jsoncontent/)

### to_JsonContent(long) {#to_jsoncontent_3}

```java
public static JsonContent to_JsonContent(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long |  |

**Returns:** [JsonContent](../../com.aspose.cad.fileformats.glb.io/jsoncontent/)

### to_JsonContent(float) {#to_jsoncontent_4}

```java
public static JsonContent to_JsonContent(float value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | float |  |

**Returns:** [JsonContent](../../com.aspose.cad.fileformats.glb.io/jsoncontent/)

### to_JsonContent(double) {#to_jsoncontent_5}

```java
public static JsonContent to_JsonContent(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double |  |

**Returns:** [JsonContent](../../com.aspose.cad.fileformats.glb.io/jsoncontent/)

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

* namespace [com.aspose.cad.fileformats.glb.io](../../com.aspose.cad.fileformats.glb.io/)
* assembly [Aspose.CAD](../../)

