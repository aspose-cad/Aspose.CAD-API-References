---
title: "Asset Class"
linktitle: "Asset"
articleTitle: "Asset"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.glb.Asset class. Metadata about the glTF asset."
type: docs
weight: 80
url: "/java/com.aspose.cad.fileformats.glb/asset/"
keywords: "Asset, com.aspose.cad.fileformats.glb, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Asset class

Metadata about the glTF asset.

```java
public final class Asset extends ExtraProperties
```

## Constructors

| Name | Description |
| --- | --- |
| [Asset](#constructor)() | Initializes a new instance of the `Asset` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(Object) |  |
| static [getAssemblyInformationalVersion](#getassemblyinformationalversion)() |  |
| [getClass](#getclass)() |  |
| [getClass](#getclass_1)() |  |
| [getContributor](#getcontributor)() | Returns the contributor. The contributor element defines authoring information for asset management. |
| [getCopyright](#getcopyright)() |  |
| [getCoverage](#getcoverage)() | Returns the coverage. Specifies the location of the asset using the WGS84 coordinate system. |
| [getCreated](#getcreated)() | Returns the time of asset creation. The created element contains the date and time that the parent element was created and is represented in an ISO 8601 format. The created element may appear zero or one time. |
| [getExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#getextension)(Class&lt;T&gt;) |  |
| [getExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#getextensions)() | Returns a collection of [`JsonSerializable`](../../com.aspose.cad.fileformats.glb.io/jsonserializable/) instances. |
| [getExtras](#getextras)() | Returns the extras. |
| [getGenerator](#getgenerator)() |  |
| [getKeywords](#getkeywords)() | Returns the keywords. The keywords element contains a list of words used as search criteria for the parent element. There may be only one keywords element. |
| [getMinVersion](#getminversion)() |  |
| [getModified](#getmodified)() | Returns the time of asset was last modified. The created element contains the date and time that the parent element was created and is represented in an ISO 8601 format. The created element may appear zero or one time. |
| [getRevision](#getrevision)() | Returns the revision information. The revision element contains the revision information for the parent element. The revision element may appear zero or one time. |
| [getSubject](#getsubject)() | Returns the subject. The subject element contains a description of the topical subject of the parent element. The subject element may appear zero or one time |
| [getTitle](#gettitle)() | Returns the title. The title element contains the title information for the parent element. The title element may appear zero or one time. |
| [getUnit](#getunit)() | Returns the unit. The unit element contains descriptive information about unit of measure. It has attributes for the name of the unit and the measurement with respect to the meter. The unit element may appear zero or one time. |
| [getUpAxis](#getupaxis)() | Returns the up axis. The up_axis element contains descriptive information about coordinate system of the geometric data. All coordinates are right-handed by definition. This element specifies which axis is considered up. The default is the Y-axis.The up_axis element may appear zero or one time. |
| [getVersion](#getversion)() |  |
| [hashCode](#hashcode)() |  |
| [hashCode](#hashcode_1)() |  |
| [notify](#notify)() |  |
| [notify](#notify_1)() |  |
| [notifyAll](#notifyall)() |  |
| [notifyAll](#notifyall_1)() |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(T) |  |
| [removeExtensions](../../com.aspose.cad.fileformats.glb/extraproperties/#removeextensions)(Class&lt;T&gt;) |  |
| [setContributor](#setcontributor)(Contributor[]) | Sets the contributor. The contributor element defines authoring information for asset management. |
| [setCopyright](#setcopyright)(String) |  |
| [setCoverage](#setcoverage)(Coverage) | Sets the coverage. Specifies the location of the asset using the WGS84 coordinate system. |
| [setCreated](#setcreated)(Date) | Sets the time of asset creation. The created element contains the date and time that the parent element was created and is represented in an ISO 8601 format. The created element may appear zero or one time. |
| [setExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#setextension)(T) |  |
| [setExtras](#setextras)(Extra[]) | Sets the extras. |
| [setExtras](../../com.aspose.cad.fileformats.glb/extraproperties/#setextras)(JsonContent) | Sets the extras content of this instance. |
| [setGenerator](#setgenerator)(String) |  |
| [setKeywords](#setkeywords)(String) | Sets the keywords. The keywords element contains a list of words used as search criteria for the parent element. There may be only one keywords element. |
| [setModified](#setmodified)(Date) | Sets the time of asset was last modified. The created element contains the date and time that the parent element was created and is represented in an ISO 8601 format. The created element may appear zero or one time. |
| [setRevision](#setrevision)(String) | Sets the revision information. The revision element contains the revision information for the parent element. The revision element may appear zero or one time. |
| [setSubject](#setsubject)(String) | Sets the subject. The subject element contains a description of the topical subject of the parent element. The subject element may appear zero or one time |
| [setTitle](#settitle)(String) | Sets the title. The title element contains the title information for the parent element. The title element may appear zero or one time. |
| [setUnit](#setunit)(AssetUnit) | Sets the unit. The unit element contains descriptive information about unit of measure. It has attributes for the name of the unit and the measurement with respect to the meter. The unit element may appear zero or one time. |
| [setUpAxis](#setupaxis)(String) | Sets the up axis. The up_axis element contains descriptive information about coordinate system of the geometric data. All coordinates are right-handed by definition. This element specifies which axis is considered up. The default is the Y-axis.The up_axis element may appear zero or one time. |
| [toString](#tostring)() |  |
| [toString](#tostring_1)() |  |
| [useExtension](../../com.aspose.cad.fileformats.glb/extraproperties/#useextension)(Class&lt;T&gt;) |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [wait](#wait_3)() |  |
| [wait](#wait_4)(long) |  |
| [wait](#wait_5)(long, int) |  |

### Asset() {#constructor}

Initializes a new instance of the [`Asset`](../../com.aspose.cad.fileformats.collada.fileparser.elements/asset/) class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### equals(Object) {#equals_1}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getAssemblyInformationalVersion() {#getassemblyinformationalversion}

```java
public static String getAssemblyInformationalVersion()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getClass() {#getclass_1}

```java
public final Class getClass()
```

**Returns:** Class

### getContributor() {#getcontributor}

Returns the contributor. The contributor element defines authoring information for asset management.

```java
public final Contributor[] getContributor()
```

**Returns:** the contributor. The contributor element defines authoring information for asset management.

### getCopyright() {#getcopyright}

```java
public String getCopyright()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getCoverage() {#getcoverage}

Returns the coverage. Specifies the location of the asset using the WGS84 coordinate system.

```java
public final Coverage getCoverage()
```

**Returns:** the coverage. Specifies the location of the asset using the WGS84 coordinate system.

### getCreated() {#getcreated}

Returns the time of asset creation. The created element contains the date and time that the parent element was created and is represented in an ISO 8601 format. The created element may appear zero or one time.

```java
public final Date getCreated()
```

**Returns:** the time of asset creation. The created element contains the date and time that the parent element was created and is represented in an ISO 8601 format. The created element may appear zero or one time.

### getExtras() {#getextras}

Returns the extras.

```java
public final Extra[] getExtras()
```

**Returns:** the extras.

### getGenerator() {#getgenerator}

```java
public String getGenerator()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### getKeywords() {#getkeywords}

Returns the keywords. The keywords element contains a list of words used as search criteria for the parent element. There may be only one keywords element.

```java
public final String getKeywords()
```

**Returns:** the keywords. The keywords element contains a list of words used as search criteria for the parent element. There may be only one keywords element.

### getMinVersion() {#getminversion}

```java
public com.aspose.ms.System.Version getMinVersion()
```

**Returns:** Version

### getModified() {#getmodified}

Returns the time of asset was last modified. The created element contains the date and time that the parent element was created and is represented in an ISO 8601 format. The created element may appear zero or one time.

```java
public final Date getModified()
```

**Returns:** the time of asset was last modified. The created element contains the date and time that the parent element was created and is represented in an ISO 8601 format. The created element may appear zero or one time.

### getRevision() {#getrevision}

Returns the revision information. The revision element contains the revision information for the parent element. The revision element may appear zero or one time.

```java
public final String getRevision()
```

**Returns:** the revision information. The revision element contains the revision information for the parent element. The revision element may appear zero or one time.

### getSubject() {#getsubject}

Returns the subject. The subject element contains a description of the topical subject of the parent element. The subject element may appear zero or one time

```java
public final String getSubject()
```

**Returns:** the subject. The subject element contains a description of the topical subject of the parent element. The subject element may appear zero or one time.

### getTitle() {#gettitle}

Returns the title. The title element contains the title information for the parent element. The title element may appear zero or one time.

```java
public final String getTitle()
```

**Returns:** the title. The title element contains the title information for the parent element. The title element may appear zero or one time.

### getUnit() {#getunit}

Returns the unit. The unit element contains descriptive information about unit of measure. It has attributes for the name of the unit and the measurement with respect to the meter. The unit element may appear zero or one time.

```java
public final AssetUnit getUnit()
```

**Returns:** the unit. The unit element contains descriptive information about unit of measure. It has attributes for the name of the unit and the measurement with respect to the meter. The unit element may appear zero or one time.

### getUpAxis() {#getupaxis}

Returns the up axis. The up_axis element contains descriptive information about coordinate system of the geometric data. All coordinates are right-handed by definition. This element specifies which axis is considered up. The default is the Y-axis.The up_axis element may appear zero or one time.

```java
public final String getUpAxis()
```

**Returns:** the up axis. The up_axis element contains descriptive information about coordinate system of the geometric data. All coordinates are right-handed by definition. This element specifies which axis is considered up. The default is the Y-axis.The up_axis element may appear zero or one time.

### getVersion() {#getversion}

```java
public com.aspose.ms.System.Version getVersion()
```

**Returns:** Version

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### hashCode() {#hashcode_1}

```java
public int hashCode()
```

**Returns:** int

### notify() {#notify}

```java
public final void notify()
```

### notify() {#notify_1}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### notifyAll() {#notifyall_1}

```java
public final void notifyAll()
```

### setContributor(Contributor[]) {#setcontributor}

Sets the contributor. The contributor element defines authoring information for asset management.

```java
public final void setContributor(Contributor[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Contributor[] | the contributor. The contributor element defines authoring information for asset management. |

### setCopyright(String) {#setcopyright}

```java
public void setCopyright(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

### setCoverage(Coverage) {#setcoverage}

Sets the coverage. Specifies the location of the asset using the WGS84 coordinate system.

```java
public final void setCoverage(Coverage value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Coverage | the coverage. Specifies the location of the asset using the WGS84 coordinate system. |

### setCreated(Date) {#setcreated}

Sets the time of asset creation. The created element contains the date and time that the parent element was created and is represented in an ISO 8601 format. The created element may appear zero or one time.

```java
public final void setCreated(Date value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Date | the time of asset creation. The created element contains the date and time that the parent element was created and is represented in an ISO 8601 format. The created element may appear zero or one time. |

### setExtras(Extra[]) {#setextras}

Sets the extras.

```java
public final void setExtras(Extra[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Extra[] | the extras. |

### setGenerator(String) {#setgenerator}

```java
public void setGenerator(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String |  |

### setKeywords(String) {#setkeywords}

Sets the keywords. The keywords element contains a list of words used as search criteria for the parent element. There may be only one keywords element.

```java
public final void setKeywords(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the keywords. The keywords element contains a list of words used as search criteria for the parent element. There may be only one keywords element. |

### setModified(Date) {#setmodified}

Sets the time of asset was last modified. The created element contains the date and time that the parent element was created and is represented in an ISO 8601 format. The created element may appear zero or one time.

```java
public final void setModified(Date value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Date | the time of asset was last modified. The created element contains the date and time that the parent element was created and is represented in an ISO 8601 format. The created element may appear zero or one time. |

### setRevision(String) {#setrevision}

Sets the revision information. The revision element contains the revision information for the parent element. The revision element may appear zero or one time.

```java
public final void setRevision(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the revision information. The revision element contains the revision information for the parent element. The revision element may appear zero or one time. |

### setSubject(String) {#setsubject}

Sets the subject. The subject element contains a description of the topical subject of the parent element. The subject element may appear zero or one time

```java
public final void setSubject(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the subject. The subject element contains a description of the topical subject of the parent element. The subject element may appear zero or one time. |

### setTitle(String) {#settitle}

Sets the title. The title element contains the title information for the parent element. The title element may appear zero or one time.

```java
public final void setTitle(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the title. The title element contains the title information for the parent element. The title element may appear zero or one time. |

### setUnit(AssetUnit) {#setunit}

Sets the unit. The unit element contains descriptive information about unit of measure. It has attributes for the name of the unit and the measurement with respect to the meter. The unit element may appear zero or one time.

```java
public final void setUnit(AssetUnit value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | AssetUnit | the unit. The unit element contains descriptive information about unit of measure. It has attributes for the name of the unit and the measurement with respect to the meter. The unit element may appear zero or one time. |

### setUpAxis(String) {#setupaxis}

Sets the up axis. The up_axis element contains descriptive information about coordinate system of the geometric data. All coordinates are right-handed by definition. This element specifies which axis is considered up. The default is the Y-axis.The up_axis element may appear zero or one time.

```java
public final void setUpAxis(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the up axis. The up_axis element contains descriptive information about coordinate system of the geometric data. All coordinates are right-handed by definition. This element specifies which axis is considered up. The default is the Y-axis.The up_axis element may appear zero or one time. |

### toString() {#tostring}

```java
public String toString()
```

**Returns:** [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html)

### toString() {#tostring_1}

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

### wait() {#wait_3}

```java
public final void wait()
```

### wait(long) {#wait_4}

```java
public final void wait(long arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long, int) {#wait_5}

```java
public final void wait(long arg0, int arg1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

### See Also

* class [ExtraProperties](../extraproperties/)
* namespace [com.aspose.cad.fileformats.glb](../../com.aspose.cad.fileformats.glb/)
* assembly [Aspose.CAD](../../)

