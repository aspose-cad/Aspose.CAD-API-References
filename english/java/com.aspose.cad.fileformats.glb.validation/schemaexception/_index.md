---
title: "SchemaException Class"
linktitle: "SchemaException"
articleTitle: "SchemaException"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.validation.SchemaException class. Represents an exception produced by an invalid JSON document."
type: docs
weight: 60
url: "/java/com.aspose.cad.fileformats.glb.validation/schemaexception/"
keywords: "SchemaException, com.aspose.cad.fileformats.glb.validation, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## SchemaException class

Represents an exception produced by an invalid JSON document.

```java
public class SchemaException extends ModelException
```

## Constructors

| Name | Description |
| --- | --- |
| [SchemaException](#constructor)(JsonSerializable, String) | Initializes a new instance of the SchemaException class. |
| [SchemaException](#constructor_1)(JsonSerializable, String, ExceptionSeverity) | Initializes a new instance of the SchemaException class. |
| [SchemaException](#constructor_2)(JsonSerializable, JsonException) | Initializes a new instance of the SchemaException class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getMessage](../../com.aspose.cad.fileformats.glb.validation/modelexception/#getmessage)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### SchemaException(JsonSerializable, String) {#constructor}

Initializes a new instance of the SchemaException class.

| Parameter | Type | Description |
| --- | --- | --- |
| target | JsonSerializable |  |
| message | String |  |

### SchemaException(JsonSerializable, String, ExceptionSeverity) {#constructor_1}

Initializes a new instance of the SchemaException class.

| Parameter | Type | Description |
| --- | --- | --- |
| target | JsonSerializable |  |
| message | String |  |
| severity | ExceptionSeverity |  |

### SchemaException(JsonSerializable, JsonException) {#constructor_2}

Initializes a new instance of the SchemaException class.

| Parameter | Type | Description |
| --- | --- | --- |
| target | JsonSerializable |  |
| rex | JsonException |  |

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

* class [ModelException](../modelexception/)
* namespace [com.aspose.cad.fileformats.glb.validation](../../com.aspose.cad.fileformats.glb.validation/)
* assembly [Aspose.CAD](../../)

