---
title: "ValidationResult Class"
linktitle: "ValidationResult"
articleTitle: "ValidationResult"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.validation.ValidationResult class."
type: docs
weight: 100
url: "/java/com.aspose.cad.fileformats.glb.validation/validationresult/"
keywords: "ValidationResult, com.aspose.cad.fileformats.glb.validation, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## ValidationResult class



```java
public final class ValidationResult
```

## Constructors

| Name | Description |
| --- | --- |
| [ValidationResult](#constructor)(GlbData, ValidationMode) | Initializes a new instance of the ValidationResult class. |
| [ValidationResult](#constructor_1)(GlbData, ValidationMode, boolean) | Initializes a new instance of the ValidationResult class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getClass](#getclass)() |  |
| [getErrors](#geterrors)() |  |
| [getMode](#getmode)() |  |
| [getRoot](#getroot)() |  |
| [hasErrors](#haserrors)() |  |
| [hashCode](#hashcode)() |  |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setError](#seterror)(ModelException) |  |
| [setModelError](#setmodelerror)(GlbData, ArgumentException) |  |
| [setSchemaError](#setschemaerror)(EndOfStreamException) |  |
| [setSchemaError](#setschemaerror_1)(GlbData, String) |  |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### ValidationResult(GlbData, ValidationMode) {#constructor}

Initializes a new instance of the ValidationResult class.

| Parameter | Type | Description |
| --- | --- | --- |
| root | GlbData |  |
| mode | ValidationMode |  |

### ValidationResult(GlbData, ValidationMode, boolean) {#constructor_1}

Initializes a new instance of the ValidationResult class.

| Parameter | Type | Description |
| --- | --- | --- |
| root | GlbData |  |
| mode | ValidationMode |  |
| instantThrow | boolean |  |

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

### getErrors() {#geterrors}

```java
public com.aspose.ms.System.Collections.Generic.IGenericEnumerable<com.aspose.ms.System.Exception> getErrors()
```

**Returns:** IGenericEnumerable<[Exception](https://docs.oracle.com/javase/8/docs/api/java/lang/Exception.html)>

### getMode() {#getmode}

```java
public ValidationMode getMode()
```

**Returns:** [ValidationMode](../../../com.aspose.cad.fileformats.glb.validation/validationmode/)

### getRoot() {#getroot}

```java
public GlbData getRoot()
```

**Returns:** [GlbData](../../../com.aspose.cad.fileformats.glb/glbdata/)

### hasErrors() {#haserrors}

```java
public boolean hasErrors()
```

**Returns:** boolean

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

### setError(ModelException) {#seterror}

```java
public void setError(ModelException ex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ex | ModelException |  |

### setModelError(GlbData, ArgumentException) {#setmodelerror}

```java
public void setModelError(GlbData model, com.aspose.ms.System.ArgumentException ex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| model | GlbData |  |
| ex | ArgumentException |  |

### setSchemaError(EndOfStreamException) {#setschemaerror}

```java
public void setSchemaError(com.aspose.ms.System.IO.EndOfStreamException ex)
```

| Parameter | Type | Description |
| --- | --- | --- |
| ex | EndOfStreamException |  |

### setSchemaError(GlbData, String) {#setschemaerror_1}

```java
public void setSchemaError(GlbData model, String error)
```

| Parameter | Type | Description |
| --- | --- | --- |
| model | GlbData |  |
| error | String |  |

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

* namespace [com.aspose.cad.fileformats.glb.validation](../../com.aspose.cad.fileformats.glb.validation/)
* assembly [Aspose.CAD](../../)

