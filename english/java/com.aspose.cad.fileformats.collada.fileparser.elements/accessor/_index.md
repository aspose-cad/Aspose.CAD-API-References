---
title: "Accessor Class"
linktitle: "Accessor"
articleTitle: "Accessor"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.collada.fileparser.elements.Accessor class. The accessor. The accessor element declares an access pattern to one of the array elem..."
type: docs
weight: 20
url: "/java/com.aspose.cad.fileformats.collada.fileparser.elements/accessor/"
keywords: "Accessor, com.aspose.cad.fileformats.collada.fileparser.elements, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Accessor class

The accessor.
The accessor element declares an access pattern to one of the array elements:
FLOAT_ARRAY, INT_ARRAY, NAME_ARRAY, BOOL_ARRAY, TOKEN_ARRAY, and IDREF_ARRAY.
The accessor element describes access to arrays that are organized in either an interleaved or non-interleaved manner,
depending on the offset and stride attributes.

```java
public class Accessor extends ColladaElement
```

## Constructors

| Name | Description |
| --- | --- |
| [Accessor](#constructor)() | Initializes a new instance of the `Accessor` class. |

## Methods

| Name | Description |
| --- | --- |
| [asColorArray](#ascolorarray)() |  |
| [asColorArray](#ascolorarray_1)(float) |  |
| [asIndicesArray](#asindicesarray)() |  |
| [asMatrix2x2Array](#asmatrix2x2array)() |  |
| [asMatrix3x3Array](#asmatrix3x3array)() |  |
| [asMatrix4x3Array](#asmatrix4x3array)() |  |
| [asMatrix4x4Array](#asmatrix4x4array)() |  |
| [asMultiArray](#asmultiarray)(int) |  |
| [asQuaternionArray](#asquaternionarray)() |  |
| [asScalarArray](#asscalararray)() |  |
| [asVector2Array](#asvector2array)() |  |
| [asVector3Array](#asvector3array)() |  |
| [asVector4Array](#asvector4array)() |  |
| [equals](#equals)(Object) |  |
| [equals](#equals_1)(Object) |  |
| [getByteLength](#getbytelength)() | Returns the number of bytes, starting at `ByteOffset`([`Accessor.getByteOffset()`](#getbyteoffset)) use by this `Accessor` |
| [getByteOffset](#getbyteoffset)() | Returns the starting byte offset within `SourceBufferView`([`Accessor.getSourceBufferView()`](#getsourcebufferview)). |
| [getClass](#getclass)() |  |
| [getClass](#getclass_1)() |  |
| [getCount](#getcount)() | Returns the count. The count attribute indicates the number of times the array is accessed. Required attribute. |
| [getCount](#getcount_1)() | Returns the number of items. |
| [getDimensions](#getdimensions)() | Returns the [`DimensionType`](../../com.aspose.cad.fileformats.glb/dimensiontype/) of an item. |
| [getEncoding](#getencoding)() | Returns the [`EncodingType`](../../com.aspose.cad.fileformats.glb/encodingtype/) of an item. |
| [getFormat](#getformat)() |  |
| [getNormalized](#getnormalized)() | Returns a value indicating whether the items values are normalized. |
| [getOffset](#getoffset)() | Returns the offset. The offset attribute indicates the index of the first value to be read from the array. The default value is 0. Optional attribute. |
| [getParameter](#getparameter)() | Returns the parameter. The accessor element may have any number of parameter elements. |
| [getSource](#getsource)() | Returns the source. The source attribute indicates the location of the array to access using a URL expression. Required attribute. |
| [getSourceBufferView](#getsourcebufferview)() | Returns the [`BufferView`](../../com.aspose.cad.fileformats.glb/bufferview/) buffer that contains the items as an encoded byte array. |
| [getStride](#getstride)() | Returns the stride. The stride attribute indicates number of values to be considered a unit during each access to the array. The default value is 1, indicating that a single value is accessed. Optional attribute. |
| [hashCode](#hashcode)() |  |
| [hashCode](#hashcode_1)() |  |
| [isSparse](#issparse)() | Returns a value indicating whether this `Accessor` has a sparse structure. |
| [notify](#notify)() |  |
| [notify](#notify_1)() |  |
| [notifyAll](#notifyall)() |  |
| [notifyAll](#notifyall_1)() |  |
| [setCount](#setcount)(long) | Sets the count. The count attribute indicates the number of times the array is accessed. Required attribute. |
| [setData](#setdata)(BufferView, int, int, DimensionType, EncodingType, Nullable&lt;Boolean&gt;) | Associates this `Accessor` with a [`BufferView`](../../com.aspose.cad.fileformats.glb/bufferview/) |
| [setIndexData](#setindexdata)(MemoryAccessor) |  |
| [setIndexData](#setindexdata_1)(BufferView, int, int, IndexEncodingType) | Associates this `Accessor` with a [`BufferView`](../../com.aspose.cad.fileformats.glb/bufferview/) |
| [setOffset](#setoffset)(long) | Sets the offset. The offset attribute indicates the index of the first value to be read from the array. The default value is 0. Optional attribute. |
| [setParameter](#setparameter)(Parameter[]) | Sets the parameter. The accessor element may have any number of parameter elements. |
| [setSource](#setsource)(String) | Sets the source. The source attribute indicates the location of the array to access using a URL expression. Required attribute. |
| [setStride](#setstride)(long) | Sets the stride. The stride attribute indicates number of values to be considered a unit during each access to the array. The default value is 1, indicating that a single value is accessed. Optional attribute. |
| [setVertexData](#setvertexdata)(MemoryAccessor) |  |
| [setVertexData](#setvertexdata_1)(BufferView, int, int) |  |
| [setVertexData](#setvertexdata_2)(BufferView, int, int, DimensionType) |  |
| [setVertexData](#setvertexdata_3)(BufferView, int, int, DimensionType, EncodingType) |  |
| [setVertexData](#setvertexdata_4)(BufferView, int, int, DimensionType, EncodingType, boolean) | Associates this `Accessor` with a [`BufferView`](../../com.aspose.cad.fileformats.glb/bufferview/) |
| [toString](#tostring)() |  |
| [toString](#tostring_1)() |  |
| [tryGetVertexBytes](#trygetvertexbytes)(int) |  |
| [updateBounds](#updatebounds)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |
| [wait](#wait_3)() |  |
| [wait](#wait_4)(long) |  |
| [wait](#wait_5)(long, int) |  |

### Accessor() {#constructor}

Initializes a new instance of the [`Accessor`](../accessor/) class.

### asColorArray() {#ascolorarray}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Vector4> asColorArray()
```

**Returns:** IGenericList<[Vector4](../../com.aspose.cad.math/vector4/)>

### asColorArray(float) {#ascolorarray_1}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Vector4> asColorArray(float defaultW)
```

| Parameter | Type | Description |
| --- | --- | --- |
| defaultW | float |  |

**Returns:** IGenericList<[Vector4](../../com.aspose.cad.math/vector4/)>

### asIndicesArray() {#asindicesarray}

```java
public IntegerArray asIndicesArray()
```

**Returns:** [IntegerArray](../../com.aspose.cad.fileformats.glb.memory/integerarray/)

### asMatrix2x2Array() {#asmatrix2x2array}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Matrix3x2> asMatrix2x2Array()
```

**Returns:** IGenericList<[Matrix3x2](../../com.aspose.cad.math/matrix3x2/)>

### asMatrix3x3Array() {#asmatrix3x3array}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Matrix4x4> asMatrix3x3Array()
```

**Returns:** IGenericList<[Matrix4x4](../../com.aspose.cad.math/matrix4x4/)>

### asMatrix4x3Array() {#asmatrix4x3array}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Matrix4x4> asMatrix4x3Array()
```

**Returns:** IGenericList<[Matrix4x4](../../com.aspose.cad.math/matrix4x4/)>

### asMatrix4x4Array() {#asmatrix4x4array}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Matrix4x4> asMatrix4x4Array()
```

**Returns:** IGenericList<[Matrix4x4](../../com.aspose.cad.math/matrix4x4/)>

### asMultiArray(int) {#asmultiarray}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<float[]> asMultiArray(int dimensions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| dimensions | int |  |

**Returns:** IGenericList<float[]>

### asQuaternionArray() {#asquaternionarray}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Quaternion> asQuaternionArray()
```

**Returns:** IGenericList<[Quaternion](../../com.aspose.cad.math/quaternion/)>

### asScalarArray() {#asscalararray}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Float> asScalarArray()
```

**Returns:** IGenericList<Float>

### asVector2Array() {#asvector2array}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Vector2> asVector2Array()
```

**Returns:** IGenericList<[Vector2](../../com.aspose.cad.math/vector2/)>

### asVector3Array() {#asvector3array}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Vector3> asVector3Array()
```

**Returns:** IGenericList<[Vector3](../../com.aspose.cad.math/vector3/)>

### asVector4Array() {#asvector4array}

```java
public com.aspose.ms.System.Collections.Generic.IGenericList<Vector4> asVector4Array()
```

**Returns:** IGenericList<[Vector4](../../com.aspose.cad.math/vector4/)>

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

### getByteLength() {#getbytelength}

Returns the number of bytes, starting at `ByteOffset`([`Accessor.getByteOffset()`](#getbyteoffset)) use by this [`Accessor`](../../com.aspose.cad.fileformats.glb/accessor/)

```java
public int getByteLength()
```

**Returns:** the number of bytes, starting at `ByteOffset`([`Accessor.getByteOffset()`](#getbyteoffset)) use by this [`Accessor`](../../com.aspose.cad.fileformats.glb/accessor/).

### getByteOffset() {#getbyteoffset}

Returns the starting byte offset within `SourceBufferView`([`Accessor.getSourceBufferView()`](#getsourcebufferview)).

```java
public int getByteOffset()
```

**Returns:** the starting byte offset within `SourceBufferView`([`Accessor.getSourceBufferView()`](#getsourcebufferview)).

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

### getCount() {#getcount}

Returns the count. The count attribute indicates the number of times the array is accessed. Required attribute.

```java
public final long getCount()
```

**Returns:** the count. The count attribute indicates the number of times the array is accessed. Required attribute.

### getCount() {#getcount_1}

Returns the number of items.

```java
public int getCount()
```

**Returns:** the number of items.

### getDimensions() {#getdimensions}

Returns the [`DimensionType`](../../com.aspose.cad.fileformats.glb/dimensiontype/) of an item.

```java
public DimensionType getDimensions()
```

**Returns:** the [`DimensionType`](../../com.aspose.cad.fileformats.glb/dimensiontype/) of an item.

### getEncoding() {#getencoding}

Returns the [`EncodingType`](../../com.aspose.cad.fileformats.glb/encodingtype/) of an item.

```java
public EncodingType getEncoding()
```

**Returns:** the [`EncodingType`](../../com.aspose.cad.fileformats.glb/encodingtype/) of an item.

### getFormat() {#getformat}

```java
public AttributeFormat getFormat()
```

**Returns:** [AttributeFormat](../../com.aspose.cad.fileformats.glb.memory/attributeformat/)

### getNormalized() {#getnormalized}

Returns a value indicating whether the items values are normalized.

```java
public boolean getNormalized()
```

**Returns:** a value indicating whether the items values are normalized.

### getOffset() {#getoffset}

Returns the offset. The offset attribute indicates the index of the first value to be read from the array. The default value is 0. Optional attribute.

```java
public final long getOffset()
```

**Returns:** the offset. The offset attribute indicates the index of the first value to be read from the array. The default value is 0. Optional attribute.

### getParameter() {#getparameter}

Returns the parameter. The accessor element may have any number of parameter elements.

```java
public final Parameter[] getParameter()
```

**Returns:** the parameter. The accessor element may have any number of parameter elements.

### getSource() {#getsource}

Returns the source. The source attribute indicates the location of the array to access using a URL expression. Required attribute.

```java
public final String getSource()
```

**Returns:** the source. The source attribute indicates the location of the array to access using a URL expression. Required attribute.

### getSourceBufferView() {#getsourcebufferview}

Returns the [`BufferView`](../../com.aspose.cad.fileformats.glb/bufferview/) buffer that contains the items as an encoded byte array.

```java
public BufferView getSourceBufferView()
```

**Returns:** the [`BufferView`](../../com.aspose.cad.fileformats.glb/bufferview/) buffer that contains the items as an encoded byte array.

### getStride() {#getstride}

Returns the stride. The stride attribute indicates number of values to be considered a unit during each access to the array. The default value is 1, indicating that a single value is accessed. Optional attribute.

```java
public final long getStride()
```

**Returns:** the stride. The stride attribute indicates number of values to be considered a unit during each access to the array. The default value is 1, indicating that a single value is accessed. Optional attribute.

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

### isSparse() {#issparse}

Returns a value indicating whether this [`Accessor`](../../com.aspose.cad.fileformats.glb/accessor/) has a sparse structure.

```java
public boolean isSparse()
```

**Returns:** a value indicating whether this [`Accessor`](../../com.aspose.cad.fileformats.glb/accessor/) has a sparse structure.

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

### setCount(long) {#setcount}

Sets the count. The count attribute indicates the number of times the array is accessed. Required attribute.

```java
public final void setCount(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | the count. The count attribute indicates the number of times the array is accessed. Required attribute. |

### setData(BufferView, int, int, DimensionType, EncodingType, Nullable&lt;Boolean&gt;) {#setdata}

Associates this [`Accessor`](../../com.aspose.cad.fileformats.glb/accessor/) with a [`BufferView`](../../com.aspose.cad.fileformats.glb/bufferview/)

```java
public void setData(BufferView buffer, int bufferByteOffset, int itemCount, DimensionType dimensions, EncodingType encoding, com.aspose.ms.System.Nullable<Boolean> normalized)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | BufferView | The [`BufferView`](../../com.aspose.cad.fileformats.glb/bufferview/) source. |
| bufferByteOffset | int | The start byte offset within `buffer`. |
| itemCount | int | The number of items in the accessor. |
| dimensions | DimensionType | The [`DimensionType`](../../com.aspose.cad.fileformats.glb/dimensiontype/) item type. |
| encoding | EncodingType | The [`EncodingType`](../../com.aspose.cad.fileformats.glb/encodingtype/) item encoding. |
| normalized | Nullable<Boolean> | The item normalization mode. |

### setIndexData(MemoryAccessor) {#setindexdata}

```java
public void setIndexData(MemoryAccessor src)
```

| Parameter | Type | Description |
| --- | --- | --- |
| src | MemoryAccessor |  |

### setIndexData(BufferView, int, int, IndexEncodingType) {#setindexdata_1}

Associates this [`Accessor`](../../com.aspose.cad.fileformats.glb/accessor/) with a [`BufferView`](../../com.aspose.cad.fileformats.glb/bufferview/)

```java
public void setIndexData(BufferView buffer, int bufferByteOffset, int itemCount, IndexEncodingType encoding)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | BufferView | The [`BufferView`](../../com.aspose.cad.fileformats.glb/bufferview/) source. |
| bufferByteOffset | int | The start byte offset within `buffer`. |
| itemCount | int | The number of items in the accessor. |
| encoding | IndexEncodingType | The [`IndexEncodingType`](../../com.aspose.cad.fileformats.glb/indexencodingtype/) item encoding. |

### setOffset(long) {#setoffset}

Sets the offset. The offset attribute indicates the index of the first value to be read from the array. The default value is 0. Optional attribute.

```java
public final void setOffset(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | the offset. The offset attribute indicates the index of the first value to be read from the array. The default value is 0. Optional attribute. |

### setParameter(Parameter[]) {#setparameter}

Sets the parameter. The accessor element may have any number of parameter elements.

```java
public final void setParameter(Parameter[] value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Parameter[] | the parameter. The accessor element may have any number of parameter elements. |

### setSource(String) {#setsource}

Sets the source. The source attribute indicates the location of the array to access using a URL expression. Required attribute.

```java
public final void setSource(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the source. The source attribute indicates the location of the array to access using a URL expression. Required attribute. |

### setStride(long) {#setstride}

Sets the stride. The stride attribute indicates number of values to be considered a unit during each access to the array. The default value is 1, indicating that a single value is accessed. Optional attribute.

```java
public final void setStride(long value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | long | the stride. The stride attribute indicates number of values to be considered a unit during each access to the array. The default value is 1, indicating that a single value is accessed. Optional attribute. |

### setVertexData(MemoryAccessor) {#setvertexdata}

```java
public void setVertexData(MemoryAccessor src)
```

| Parameter | Type | Description |
| --- | --- | --- |
| src | MemoryAccessor |  |

### setVertexData(BufferView, int, int) {#setvertexdata_1}

```java
public void setVertexData(BufferView buffer, int bufferByteOffset, int itemCount)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | BufferView |  |
| bufferByteOffset | int |  |
| itemCount | int |  |

### setVertexData(BufferView, int, int, DimensionType) {#setvertexdata_2}

```java
public void setVertexData(BufferView buffer, int bufferByteOffset, int itemCount, DimensionType dimensions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | BufferView |  |
| bufferByteOffset | int |  |
| itemCount | int |  |
| dimensions | DimensionType |  |

### setVertexData(BufferView, int, int, DimensionType, EncodingType) {#setvertexdata_3}

```java
public void setVertexData(BufferView buffer, int bufferByteOffset, int itemCount, DimensionType dimensions, EncodingType encoding)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | BufferView |  |
| bufferByteOffset | int |  |
| itemCount | int |  |
| dimensions | DimensionType |  |
| encoding | EncodingType |  |

### setVertexData(BufferView, int, int, DimensionType, EncodingType, boolean) {#setvertexdata_4}

Associates this [`Accessor`](../../com.aspose.cad.fileformats.glb/accessor/) with a [`BufferView`](../../com.aspose.cad.fileformats.glb/bufferview/)

```java
public void setVertexData(BufferView buffer, int bufferByteOffset, int itemCount, DimensionType dimensions, EncodingType encoding, boolean normalized)
```

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | BufferView | The [`BufferView`](../../com.aspose.cad.fileformats.glb/bufferview/) source. |
| bufferByteOffset | int | The start byte offset within `buffer`. |
| itemCount | int | The number of items in the accessor. |
| dimensions | DimensionType | The [`DimensionType`](../../com.aspose.cad.fileformats.glb/dimensiontype/) item type. |
| encoding | EncodingType | The [`EncodingType`](../../com.aspose.cad.fileformats.glb/encodingtype/) item encoding. |
| normalized | boolean | The item normalization mode. |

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

### tryGetVertexBytes(int) {#trygetvertexbytes}

```java
public com.aspose.ms.System.ArraySegment<Byte> tryGetVertexBytes(int vertexIdx)
```

| Parameter | Type | Description |
| --- | --- | --- |
| vertexIdx | int |  |

**Returns:** ArraySegment<Byte>

### updateBounds() {#updatebounds}

```java
public void updateBounds()
```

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

* class [ColladaElement](../colladaelement/)
* namespace [com.aspose.cad.fileformats.collada.fileparser.elements](../../com.aspose.cad.fileformats.collada.fileparser.elements/)
* assembly [Aspose.CAD](../../)

