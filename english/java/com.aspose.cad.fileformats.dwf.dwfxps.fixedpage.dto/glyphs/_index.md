---
title: "Glyphs Class"
linktitle: "Glyphs"
articleTitle: "Glyphs"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto.Glyphs class. The glyphs. The Glyphs element represents a run of uniformly-formatted text from a single f..."
type: docs
weight: 120
url: "/java/com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto/glyphs/"
keywords: "Glyphs, com.aspose.cad.fileformats.dwf.dwfxps.fixedpage.dto, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## Glyphs class

The glyphs.
The Glyphs element represents a run of uniformly-formatted text from a single font.
It provides information necessary for accurate rendering and supports search
and selection features in viewing consumers.

```java
public class Glyphs
```

## Constructors

| Name | Description |
| --- | --- |
| [Glyphs](#constructor)() | Initializes a new instance of the `Glyphs` class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getBidiLevel](#getbidilevel)() | Specifies the BIDI level. Specifies the Unicode algorithm bidirectional nesting level. Even values imply left-to-right layout, odd values imply right-to-left layout. Right-to-left layout places the run origin at the right side of the first glyph, with positive advance widths (representing advances to the left) placing subsequent glyphs to the left of the previous glyph.Valid values range from 0 to 61, inclusive. |
| [getCaretStops](#getcaretstops)() | Returns the caret stops. Identifies the positions within the sequence of Unicode characters at which a text-selection tool can place a text-editing caret. Potential caret-stop positions are identified by their indices into the UTF-16 code units represented by the UnicodeString attribute value. When this attribute is missing, the text in the UnicodeString attribute value MUST be interpreted as having a caret stop between every Unicode UTF-16 code unit and at the beginning and end of the text. The value SHOULD indicate that the caret cannot stop in front of most combining marks or in front of the second UTF-16 code unit of UTF-16 surrogate pairs. |
| [getClass](#getclass)() |  |
| [getClip](#getclip)() | Returns the clip. Limits the rendered region of the element. Only portions of the Glyphs element that fall within the clip region (even partially clipped characters) produce marks on the page. |
| [getDeviceFontName](#getdevicefontname)() | Returns the device font name. Uniquely identifies a specific device font. The identifier is typically defined by a hardware vendor or font vendor. |
| [getFill](#getfill)() | Returns the fill. |
| [getFixedPageNavigateUri](#getfixedpagenavigateuri)() | Returns the fixed page navigate uri. Associates a hyperlink URI with the element. May be a relative reference or a URI that addresses a resource that is internal to or external to the package. |
| [getFontRenderingEmSize](#getfontrenderingemsize)() | Returns the font rendering EM size. Specifies the font size in drawing surface units, expressed as a float in units of the effective coordinate space. A value of 0 results in no visible text. |
| [getFontUri](#getfonturi)() | Returns the font uri. The URI of the physical font from which all glyphs in the run are drawn.The URI MUST reference a font contained in the package. If the physical font referenced is a TrueType Collection (containing multiple font faces), the fragment portion of the URI is a 0-based index indicating which font face of the TrueType Collection should be used. |
| [getGlyphsClip](#getglyphsclip)() | Returns the glyphs clip. Limits the rendered region of the element. Only portions of the Glyphs element that fall within the clip region (even partially clipped characters) produce marks on the page. |
| [getGlyphsFill](#getglyphsfill)() | Returns the glyphs fill. Describes the brush used to fill the shape of the rendered glyphs. |
| [getGlyphsOpacityMask](#getglyphsopacitymask)() | Returns the glyphs opacity mask. Specifies a mask of alpha values that is applied to the glyphs in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |
| [getGlyphsRenderTransform](#getglyphsrendertransform)() | Returns the glyphs render transform. Establishes a new coordinate frame for the glyph run specified by the Glyphs element. The render transform affects clip, opacity mask, fill, x origin, y origin, the actual shape of individual glyphs, and the advance widths. The render transform also affects the font size and values specified in the Indices attribute. |
| [getIndices](#getindices)() | Returns the indices. Specifies a series of glyph indices and their attributes used for rendering the glyph run. If the UnicodeString attribute of the Glyphs element is not specified or contains an empty value (“” or “{ }”), and if the Indices attribute is not specified or contains no glyph indices, then a consumer MUST instantiate an error condition. |
| [getLanguage](#getlanguage)() | Returns the language. Specifies the default language used for the current element and for any child or descendant elements. The language is specified according to RFC 3066. |
| [getName](#getname)() | Returns the name. Contains a string value that identifies the current element as a named, addressable point in the document for the purpose of hyperlinking. |
| [getOpacity](#getopacity)() | Returns the opacity. Defines the uniform transparency of the glyph element. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid. |
| [getOpacityMask](#getopacitymask)() | Returns the opacity mask. Specifies a mask of alpha values that is applied to the glyphs in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |
| [getOriginX](#getoriginx)() | Returns the origin x. Specifies the x coordinate of the first glyph in the run, in units of the effective coordinate space. The glyph is placed so that the leading edge of its advance vector and its baseline intersect with the point defined by the OriginX and OriginY attributes. |
| [getOriginY](#getoriginy)() | Returns the origin y. Specifies the y coordinate of the first glyph in the run, in units of the effective coordinate space. The glyph is placed so that the leading edge of its advance vector and its baseline intersect with the point defined by the OriginX and OriginY attributes. |
| [getRenderTransform](#getrendertransform)() | Returns the render transform. Establishes a new coordinate frame for the glyph run specified by the Glyphs element. The render transform affects clip, opacity mask, fill, x origin, y origin, the actual shape of individual glyphs, and the advance widths. The render transform also affects the font size and values specified in the Indices attribute. |
| [getStyleSimulations](#getstylesimulations)() | Returns the style simulations. Specifies a style simulation. Valid values are None, ItalicSimulation, BoldSimulation, and BoldItalicSimulation. |
| [getUnicodeString](#getunicodestring)() | Returns the unicode string. Contains the string of text rendered by the Glyphs element. The text is specified as Unicode code points. If the UnicodeString attribute of the Glyphs element is not specified or contains an empty value (“” or “{ }”), and if the Indices attribute is not specified or contains no glyph indices, then a consumer MUST instantiate an error condition. |
| [hashCode](#hashcode)() |  |
| [isSideways](#issideways)() | Returns a value indicating whether is sideways. Indicates that a glyph is turned on its side, with the origin being defined as the top center of the unturned glyph. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setBidiLevel](#setbidilevel)(String) | Specifies the BIDI level. Specifies the Unicode algorithm bidirectional nesting level. Even values imply left-to-right layout, odd values imply right-to-left layout. Right-to-left layout places the run origin at the right side of the first glyph, with positive advance widths (representing advances to the left) placing subsequent glyphs to the left of the previous glyph.Valid values range from 0 to 61, inclusive. |
| [setCaretStops](#setcaretstops)(String) | Sets the caret stops. Identifies the positions within the sequence of Unicode characters at which a text-selection tool can place a text-editing caret. Potential caret-stop positions are identified by their indices into the UTF-16 code units represented by the UnicodeString attribute value. When this attribute is missing, the text in the UnicodeString attribute value MUST be interpreted as having a caret stop between every Unicode UTF-16 code unit and at the beginning and end of the text. The value SHOULD indicate that the caret cannot stop in front of most combining marks or in front of the second UTF-16 code unit of UTF-16 surrogate pairs. |
| [setClip](#setclip)(String) | Sets the clip. Limits the rendered region of the element. Only portions of the Glyphs element that fall within the clip region (even partially clipped characters) produce marks on the page. |
| [setDeviceFontName](#setdevicefontname)(String) | Sets the device font name. Uniquely identifies a specific device font. The identifier is typically defined by a hardware vendor or font vendor. |
| [setFill](#setfill)(String) | Sets the fill. |
| [setFixedPageNavigateUri](#setfixedpagenavigateuri)(String) | Sets the fixed page navigate uri. Associates a hyperlink URI with the element. May be a relative reference or a URI that addresses a resource that is internal to or external to the package. |
| [setFontRenderingEmSize](#setfontrenderingemsize)(double) | Sets the font rendering EM size. Specifies the font size in drawing surface units, expressed as a float in units of the effective coordinate space. A value of 0 results in no visible text. |
| [setFontUri](#setfonturi)(String) | Sets the font uri. The URI of the physical font from which all glyphs in the run are drawn.The URI MUST reference a font contained in the package. If the physical font referenced is a TrueType Collection (containing multiple font faces), the fragment portion of the URI is a 0-based index indicating which font face of the TrueType Collection should be used. |
| [setGlyphsClip](#setglyphsclip)(Geometry) | Sets the glyphs clip. Limits the rendered region of the element. Only portions of the Glyphs element that fall within the clip region (even partially clipped characters) produce marks on the page. |
| [setGlyphsFill](#setglyphsfill)(Brush) | Sets the glyphs fill. Describes the brush used to fill the shape of the rendered glyphs. |
| [setGlyphsOpacityMask](#setglyphsopacitymask)(Brush) | Sets the glyphs opacity mask. Specifies a mask of alpha values that is applied to the glyphs in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |
| [setGlyphsRenderTransform](#setglyphsrendertransform)(Transform) | Sets the glyphs render transform. Establishes a new coordinate frame for the glyph run specified by the Glyphs element. The render transform affects clip, opacity mask, fill, x origin, y origin, the actual shape of individual glyphs, and the advance widths. The render transform also affects the font size and values specified in the Indices attribute. |
| [setIndices](#setindices)(String) | Sets the indices. Specifies a series of glyph indices and their attributes used for rendering the glyph run. If the UnicodeString attribute of the Glyphs element is not specified or contains an empty value (“” or “{ }”), and if the Indices attribute is not specified or contains no glyph indices, then a consumer MUST instantiate an error condition. |
| [setLanguage](#setlanguage)(String) | Sets the language. Specifies the default language used for the current element and for any child or descendant elements. The language is specified according to RFC 3066. |
| [setName](#setname)(String) | Sets the name. Contains a string value that identifies the current element as a named, addressable point in the document for the purpose of hyperlinking. |
| [setOpacity](#setopacity)(double) | Sets the opacity. Defines the uniform transparency of the glyph element. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid. |
| [setOpacityMask](#setopacitymask)(String) | Sets the opacity mask. Specifies a mask of alpha values that is applied to the glyphs in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |
| [setOriginX](#setoriginx)(double) | Sets the origin x. Specifies the x coordinate of the first glyph in the run, in units of the effective coordinate space. The glyph is placed so that the leading edge of its advance vector and its baseline intersect with the point defined by the OriginX and OriginY attributes. |
| [setOriginY](#setoriginy)(double) | Sets the origin y. Specifies the y coordinate of the first glyph in the run, in units of the effective coordinate space. The glyph is placed so that the leading edge of its advance vector and its baseline intersect with the point defined by the OriginX and OriginY attributes. |
| [setRenderTransform](#setrendertransform)(String) | Sets the render transform. Establishes a new coordinate frame for the glyph run specified by the Glyphs element. The render transform affects clip, opacity mask, fill, x origin, y origin, the actual shape of individual glyphs, and the advance widths. The render transform also affects the font size and values specified in the Indices attribute. |
| [setSideways](#setsideways)(boolean) | Sets a value indicating whether is sideways. Indicates that a glyph is turned on its side, with the origin being defined as the top center of the unturned glyph. |
| [setStyleSimulations](#setstylesimulations)(String) | Sets the style simulations. Specifies a style simulation. Valid values are None, ItalicSimulation, BoldSimulation, and BoldItalicSimulation. |
| [setUnicodeString](#setunicodestring)(String) | Sets the unicode string. Contains the string of text rendered by the Glyphs element. The text is specified as Unicode code points. If the UnicodeString attribute of the Glyphs element is not specified or contains an empty value (“” or “{ }”), and if the Indices attribute is not specified or contains no glyph indices, then a consumer MUST instantiate an error condition. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### Glyphs() {#constructor}

Initializes a new instance of the [`Glyphs`](../glyphs/) class.

### equals(Object) {#equals}

```java
public boolean equals(Object arg0)
```

| Parameter | Type | Description |
| --- | --- | --- |
| arg0 | Object |  |

**Returns:** boolean

### getBidiLevel() {#getbidilevel}

Specifies the BIDI level.
Specifies the Unicode algorithm bidirectional nesting level.
Even values imply left-to-right layout, odd values imply right-to-left layout.
Right-to-left layout places the run origin at the right side of the first glyph,
with positive advance widths (representing advances to the left)
placing subsequent glyphs to the left of the previous glyph.Valid values range from 0 to 61, inclusive.

```java
public final String getBidiLevel()
```

**Returns:** the BIDI level. Specifies the Unicode algorithm bidirectional nesting level. Even values imply left-to-right layout, odd values imply right-to-left layout. Right-to-left layout places the run origin at the right side of the first glyph, with positive advance widths (representing advances to the left) placing subsequent glyphs to the left of the previous glyph.Valid values range from 0 to 61, inclusive.

### getCaretStops() {#getcaretstops}

Returns the caret stops.
Identifies the positions within the sequence of Unicode characters at which a text-selection tool can place a text-editing caret.
Potential caret-stop positions are identified by their indices into the UTF-16 code units represented by the UnicodeString attribute value.
When this attribute is missing, the text in the UnicodeString attribute value MUST be interpreted
as having a caret stop between every Unicode UTF-16 code unit and at the beginning and end of the text.
The value SHOULD indicate that the caret cannot stop in front of most combining marks or in front of the second UTF-16 code unit of UTF-16 surrogate pairs.

```java
public final String getCaretStops()
```

**Returns:** the caret stops. Identifies the positions within the sequence of Unicode characters at which a text-selection tool can place a text-editing caret. Potential caret-stop positions are identified by their indices into the UTF-16 code units represented by the UnicodeString attribute value. When this attribute is missing, the text in the UnicodeString attribute value MUST be interpreted as having a caret stop between every Unicode UTF-16 code unit and at the beginning and end of the text. The value SHOULD indicate that the caret cannot stop in front of most combining marks or in front of the second UTF-16 code unit of UTF-16 surrogate pairs.

### getClass() {#getclass}

```java
public final Class getClass()
```

**Returns:** Class

### getClip() {#getclip}

Returns the clip.
Limits the rendered region of the element.
Only portions of the Glyphs element that fall within
the clip region (even partially clipped characters) produce marks on the page.

```java
public final String getClip()
```

**Returns:** the clip. Limits the rendered region of the element. Only portions of the Glyphs element that fall within the clip region (even partially clipped characters) produce marks on the page.

### getDeviceFontName() {#getdevicefontname}

Returns the device font name.
Uniquely identifies a specific device font.
The identifier is typically defined by a hardware vendor or font vendor.

```java
public final String getDeviceFontName()
```

**Returns:** the device font name. Uniquely identifies a specific device font. The identifier is typically defined by a hardware vendor or font vendor.

### getFill() {#getfill}

Returns the fill.

```java
public final String getFill()
```

**Returns:** the fill.

### getFixedPageNavigateUri() {#getfixedpagenavigateuri}

Returns the fixed page navigate uri.
Associates a hyperlink URI with the element.
May be a relative reference or a URI that addresses a resource
that is internal to or external to the package.

```java
public final String getFixedPageNavigateUri()
```

**Returns:** the fixed page navigate uri. Associates a hyperlink URI with the element. May be a relative reference or a URI that addresses a resource that is internal to or external to the package.

### getFontRenderingEmSize() {#getfontrenderingemsize}

Returns the font rendering EM size.
Specifies the font size in drawing surface units,
expressed as a float in units of the effective coordinate space.
A value of 0 results in no visible text.

```java
public final double getFontRenderingEmSize()
```

**Returns:** the font rendering EM size. Specifies the font size in drawing surface units, expressed as a float in units of the effective coordinate space. A value of 0 results in no visible text.

### getFontUri() {#getfonturi}

Returns the font uri.
The URI of the physical font from which all glyphs in the run are drawn.The URI MUST reference a font contained in the package.
If the physical font referenced is a TrueType Collection (containing multiple font faces),
the fragment portion of the URI is a 0-based index indicating which font face of the TrueType Collection should be used.

```java
public final String getFontUri()
```

**Returns:** the font uri. The URI of the physical font from which all glyphs in the run are drawn.The URI MUST reference a font contained in the package. If the physical font referenced is a TrueType Collection (containing multiple font faces), the fragment portion of the URI is a 0-based index indicating which font face of the TrueType Collection should be used.

### getGlyphsClip() {#getglyphsclip}

Returns the glyphs clip.
Limits the rendered region of the element.
Only portions of the Glyphs element that fall within the clip region
(even partially clipped characters) produce marks on the page.

```java
public final Geometry getGlyphsClip()
```

**Returns:** the glyphs clip. Limits the rendered region of the element. Only portions of the Glyphs element that fall within the clip region (even partially clipped characters) produce marks on the page.

### getGlyphsFill() {#getglyphsfill}

Returns the glyphs fill.
Describes the brush used to fill the shape of the rendered glyphs.

```java
public final Brush getGlyphsFill()
```

**Returns:** the glyphs fill. Describes the brush used to fill the shape of the rendered glyphs.

### getGlyphsOpacityMask() {#getglyphsopacitymask}

Returns the glyphs opacity mask.
Specifies a mask of alpha values that is applied to the glyphs in the same fashion as the Opacity attribute,
but allowing different alpha values for different areas of the element.

```java
public final Brush getGlyphsOpacityMask()
```

**Returns:** the glyphs opacity mask. Specifies a mask of alpha values that is applied to the glyphs in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element.

### getGlyphsRenderTransform() {#getglyphsrendertransform}

Returns the glyphs render transform.
Establishes a new coordinate frame for the glyph run specified by the Glyphs element.
The render transform affects clip, opacity mask, fill, x origin, y origin, the actual shape of individual glyphs, and the advance widths.
The render transform also affects the font size and values specified in the Indices attribute.

```java
public final Transform getGlyphsRenderTransform()
```

**Returns:** the glyphs render transform. Establishes a new coordinate frame for the glyph run specified by the Glyphs element. The render transform affects clip, opacity mask, fill, x origin, y origin, the actual shape of individual glyphs, and the advance widths. The render transform also affects the font size and values specified in the Indices attribute.

### getIndices() {#getindices}

Returns the indices.
Specifies a series of glyph indices and their attributes used for rendering the glyph run.
If the UnicodeString attribute of the Glyphs element is not specified
or contains an empty value (“” or “{ }”), and if the Indices attribute is not specified or contains no glyph indices,
then a consumer MUST instantiate an error condition.

```java
public final String getIndices()
```

**Returns:** the indices. Specifies a series of glyph indices and their attributes used for rendering the glyph run. If the UnicodeString attribute of the Glyphs element is not specified or contains an empty value (“” or “{ }”), and if the Indices attribute is not specified or contains no glyph indices, then a consumer MUST instantiate an error condition.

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

### getOpacity() {#getopacity}

Returns the opacity.
Defines the uniform transparency of the glyph element.
Values range from 0 (fully transparent) to 1 (fully opaque),
inclusive.Values outside of this range are invalid.

```java
public final double getOpacity()
```

**Returns:** the opacity. Defines the uniform transparency of the glyph element. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid.

### getOpacityMask() {#getopacitymask}

Returns the opacity mask.
Specifies a mask of alpha values that is applied to the glyphs in the same fashion as the Opacity attribute,
but allowing different alpha values for different areas of the element.

```java
public final String getOpacityMask()
```

**Returns:** the opacity mask. Specifies a mask of alpha values that is applied to the glyphs in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element.

### getOriginX() {#getoriginx}

Returns the origin x.
Specifies the x coordinate of the first glyph in the run, in units of the effective coordinate space.
The glyph is placed so that the leading edge of its advance vector and its baseline intersect
with the point defined by the OriginX and OriginY attributes.

```java
public final double getOriginX()
```

**Returns:** the origin x. Specifies the x coordinate of the first glyph in the run, in units of the effective coordinate space. The glyph is placed so that the leading edge of its advance vector and its baseline intersect with the point defined by the OriginX and OriginY attributes.

### getOriginY() {#getoriginy}

Returns the origin y.
Specifies the y coordinate of the first glyph in the run, in units of the effective coordinate space.
The glyph is placed so that the leading edge of its advance vector and its baseline intersect
with the point defined by the OriginX and OriginY attributes.

```java
public final double getOriginY()
```

**Returns:** the origin y. Specifies the y coordinate of the first glyph in the run, in units of the effective coordinate space. The glyph is placed so that the leading edge of its advance vector and its baseline intersect with the point defined by the OriginX and OriginY attributes.

### getRenderTransform() {#getrendertransform}

Returns the render transform.
Establishes a new coordinate frame for the glyph run specified by the Glyphs element.
The render transform affects clip, opacity mask, fill, x origin, y origin, the actual shape of individual glyphs,
and the advance widths. The render transform also affects the font size and values specified in the Indices attribute.

```java
public final String getRenderTransform()
```

**Returns:** the render transform. Establishes a new coordinate frame for the glyph run specified by the Glyphs element. The render transform affects clip, opacity mask, fill, x origin, y origin, the actual shape of individual glyphs, and the advance widths. The render transform also affects the font size and values specified in the Indices attribute.

### getStyleSimulations() {#getstylesimulations}

Returns the style simulations.
Specifies a style simulation.
Valid values are None, ItalicSimulation, BoldSimulation, and BoldItalicSimulation.

```java
public final String getStyleSimulations()
```

**Returns:** the style simulations. Specifies a style simulation. Valid values are None, ItalicSimulation, BoldSimulation, and BoldItalicSimulation.

### getUnicodeString() {#getunicodestring}

Returns the unicode string.
Contains the string of text rendered by the Glyphs element.
The text is specified as Unicode code points.
If the UnicodeString attribute of the Glyphs element is not specified
or contains an empty value (“” or “{ }”), and if the Indices attribute is not specified
or contains no glyph indices, then a consumer MUST instantiate an error condition.

```java
public final String getUnicodeString()
```

**Returns:** the unicode string. Contains the string of text rendered by the Glyphs element. The text is specified as Unicode code points. If the UnicodeString attribute of the Glyphs element is not specified or contains an empty value (“” or “{ }”), and if the Indices attribute is not specified or contains no glyph indices, then a consumer MUST instantiate an error condition.

### hashCode() {#hashcode}

```java
public int hashCode()
```

**Returns:** int

### isSideways() {#issideways}

Returns a value indicating whether is sideways.
Indicates that a glyph is turned on its side,
with the origin being defined as the top center of the unturned glyph.

```java
public final boolean isSideways()
```

**Returns:** a value indicating whether is sideways. Indicates that a glyph is turned on its side, with the origin being defined as the top center of the unturned glyph.

### notify() {#notify}

```java
public final void notify()
```

### notifyAll() {#notifyall}

```java
public final void notifyAll()
```

### setBidiLevel(String) {#setbidilevel}

Specifies the BIDI level.
Specifies the Unicode algorithm bidirectional nesting level.
Even values imply left-to-right layout, odd values imply right-to-left layout.
Right-to-left layout places the run origin at the right side of the first glyph,
with positive advance widths (representing advances to the left)
placing subsequent glyphs to the left of the previous glyph.Valid values range from 0 to 61, inclusive.

```java
public final void setBidiLevel(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the BIDI level. Specifies the Unicode algorithm bidirectional nesting level. Even values imply left-to-right layout, odd values imply right-to-left layout. Right-to-left layout places the run origin at the right side of the first glyph, with positive advance widths (representing advances to the left) placing subsequent glyphs to the left of the previous glyph.Valid values range from 0 to 61, inclusive. |

### setCaretStops(String) {#setcaretstops}

Sets the caret stops.
Identifies the positions within the sequence of Unicode characters at which a text-selection tool can place a text-editing caret.
Potential caret-stop positions are identified by their indices into the UTF-16 code units represented by the UnicodeString attribute value.
When this attribute is missing, the text in the UnicodeString attribute value MUST be interpreted
as having a caret stop between every Unicode UTF-16 code unit and at the beginning and end of the text.
The value SHOULD indicate that the caret cannot stop in front of most combining marks or in front of the second UTF-16 code unit of UTF-16 surrogate pairs.

```java
public final void setCaretStops(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the caret stops. Identifies the positions within the sequence of Unicode characters at which a text-selection tool can place a text-editing caret. Potential caret-stop positions are identified by their indices into the UTF-16 code units represented by the UnicodeString attribute value. When this attribute is missing, the text in the UnicodeString attribute value MUST be interpreted as having a caret stop between every Unicode UTF-16 code unit and at the beginning and end of the text. The value SHOULD indicate that the caret cannot stop in front of most combining marks or in front of the second UTF-16 code unit of UTF-16 surrogate pairs. |

### setClip(String) {#setclip}

Sets the clip.
Limits the rendered region of the element.
Only portions of the Glyphs element that fall within
the clip region (even partially clipped characters) produce marks on the page.

```java
public final void setClip(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the clip. Limits the rendered region of the element. Only portions of the Glyphs element that fall within the clip region (even partially clipped characters) produce marks on the page. |

### setDeviceFontName(String) {#setdevicefontname}

Sets the device font name.
Uniquely identifies a specific device font.
The identifier is typically defined by a hardware vendor or font vendor.

```java
public final void setDeviceFontName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the device font name. Uniquely identifies a specific device font. The identifier is typically defined by a hardware vendor or font vendor. |

### setFill(String) {#setfill}

Sets the fill.

```java
public final void setFill(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the fill. |

### setFixedPageNavigateUri(String) {#setfixedpagenavigateuri}

Sets the fixed page navigate uri.
Associates a hyperlink URI with the element.
May be a relative reference or a URI that addresses a resource
that is internal to or external to the package.

```java
public final void setFixedPageNavigateUri(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the fixed page navigate uri. Associates a hyperlink URI with the element. May be a relative reference or a URI that addresses a resource that is internal to or external to the package. |

### setFontRenderingEmSize(double) {#setfontrenderingemsize}

Sets the font rendering EM size.
Specifies the font size in drawing surface units,
expressed as a float in units of the effective coordinate space.
A value of 0 results in no visible text.

```java
public final void setFontRenderingEmSize(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the font rendering EM size. Specifies the font size in drawing surface units, expressed as a float in units of the effective coordinate space. A value of 0 results in no visible text. |

### setFontUri(String) {#setfonturi}

Sets the font uri.
The URI of the physical font from which all glyphs in the run are drawn.The URI MUST reference a font contained in the package.
If the physical font referenced is a TrueType Collection (containing multiple font faces),
the fragment portion of the URI is a 0-based index indicating which font face of the TrueType Collection should be used.

```java
public final void setFontUri(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the font uri. The URI of the physical font from which all glyphs in the run are drawn.The URI MUST reference a font contained in the package. If the physical font referenced is a TrueType Collection (containing multiple font faces), the fragment portion of the URI is a 0-based index indicating which font face of the TrueType Collection should be used. |

### setGlyphsClip(Geometry) {#setglyphsclip}

Sets the glyphs clip.
Limits the rendered region of the element.
Only portions of the Glyphs element that fall within the clip region
(even partially clipped characters) produce marks on the page.

```java
public final void setGlyphsClip(Geometry value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Geometry | the glyphs clip. Limits the rendered region of the element. Only portions of the Glyphs element that fall within the clip region (even partially clipped characters) produce marks on the page. |

### setGlyphsFill(Brush) {#setglyphsfill}

Sets the glyphs fill.
Describes the brush used to fill the shape of the rendered glyphs.

```java
public final void setGlyphsFill(Brush value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Brush | the glyphs fill. Describes the brush used to fill the shape of the rendered glyphs. |

### setGlyphsOpacityMask(Brush) {#setglyphsopacitymask}

Sets the glyphs opacity mask.
Specifies a mask of alpha values that is applied to the glyphs in the same fashion as the Opacity attribute,
but allowing different alpha values for different areas of the element.

```java
public final void setGlyphsOpacityMask(Brush value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Brush | the glyphs opacity mask. Specifies a mask of alpha values that is applied to the glyphs in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |

### setGlyphsRenderTransform(Transform) {#setglyphsrendertransform}

Sets the glyphs render transform.
Establishes a new coordinate frame for the glyph run specified by the Glyphs element.
The render transform affects clip, opacity mask, fill, x origin, y origin, the actual shape of individual glyphs, and the advance widths.
The render transform also affects the font size and values specified in the Indices attribute.

```java
public final void setGlyphsRenderTransform(Transform value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Transform | the glyphs render transform. Establishes a new coordinate frame for the glyph run specified by the Glyphs element. The render transform affects clip, opacity mask, fill, x origin, y origin, the actual shape of individual glyphs, and the advance widths. The render transform also affects the font size and values specified in the Indices attribute. |

### setIndices(String) {#setindices}

Sets the indices.
Specifies a series of glyph indices and their attributes used for rendering the glyph run.
If the UnicodeString attribute of the Glyphs element is not specified
or contains an empty value (“” or “{ }”), and if the Indices attribute is not specified or contains no glyph indices,
then a consumer MUST instantiate an error condition.

```java
public final void setIndices(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the indices. Specifies a series of glyph indices and their attributes used for rendering the glyph run. If the UnicodeString attribute of the Glyphs element is not specified or contains an empty value (“” or “{ }”), and if the Indices attribute is not specified or contains no glyph indices, then a consumer MUST instantiate an error condition. |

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

### setOpacity(double) {#setopacity}

Sets the opacity.
Defines the uniform transparency of the glyph element.
Values range from 0 (fully transparent) to 1 (fully opaque),
inclusive.Values outside of this range are invalid.

```java
public final void setOpacity(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the opacity. Defines the uniform transparency of the glyph element. Values range from 0 (fully transparent) to 1 (fully opaque), inclusive.Values outside of this range are invalid. |

### setOpacityMask(String) {#setopacitymask}

Sets the opacity mask.
Specifies a mask of alpha values that is applied to the glyphs in the same fashion as the Opacity attribute,
but allowing different alpha values for different areas of the element.

```java
public final void setOpacityMask(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the opacity mask. Specifies a mask of alpha values that is applied to the glyphs in the same fashion as the Opacity attribute, but allowing different alpha values for different areas of the element. |

### setOriginX(double) {#setoriginx}

Sets the origin x.
Specifies the x coordinate of the first glyph in the run, in units of the effective coordinate space.
The glyph is placed so that the leading edge of its advance vector and its baseline intersect
with the point defined by the OriginX and OriginY attributes.

```java
public final void setOriginX(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the origin x. Specifies the x coordinate of the first glyph in the run, in units of the effective coordinate space. The glyph is placed so that the leading edge of its advance vector and its baseline intersect with the point defined by the OriginX and OriginY attributes. |

### setOriginY(double) {#setoriginy}

Sets the origin y.
Specifies the y coordinate of the first glyph in the run, in units of the effective coordinate space.
The glyph is placed so that the leading edge of its advance vector and its baseline intersect
with the point defined by the OriginX and OriginY attributes.

```java
public final void setOriginY(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the origin y. Specifies the y coordinate of the first glyph in the run, in units of the effective coordinate space. The glyph is placed so that the leading edge of its advance vector and its baseline intersect with the point defined by the OriginX and OriginY attributes. |

### setRenderTransform(String) {#setrendertransform}

Sets the render transform.
Establishes a new coordinate frame for the glyph run specified by the Glyphs element.
The render transform affects clip, opacity mask, fill, x origin, y origin, the actual shape of individual glyphs,
and the advance widths. The render transform also affects the font size and values specified in the Indices attribute.

```java
public final void setRenderTransform(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the render transform. Establishes a new coordinate frame for the glyph run specified by the Glyphs element. The render transform affects clip, opacity mask, fill, x origin, y origin, the actual shape of individual glyphs, and the advance widths. The render transform also affects the font size and values specified in the Indices attribute. |

### setSideways(boolean) {#setsideways}

Sets a value indicating whether is sideways.
Indicates that a glyph is turned on its side,
with the origin being defined as the top center of the unturned glyph.

```java
public final void setSideways(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether is sideways. Indicates that a glyph is turned on its side, with the origin being defined as the top center of the unturned glyph. |

### setStyleSimulations(String) {#setstylesimulations}

Sets the style simulations.
Specifies a style simulation.
Valid values are None, ItalicSimulation, BoldSimulation, and BoldItalicSimulation.

```java
public final void setStyleSimulations(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the style simulations. Specifies a style simulation. Valid values are None, ItalicSimulation, BoldSimulation, and BoldItalicSimulation. |

### setUnicodeString(String) {#setunicodestring}

Sets the unicode string.
Contains the string of text rendered by the Glyphs element.
The text is specified as Unicode code points.
If the UnicodeString attribute of the Glyphs element is not specified
or contains an empty value (“” or “{ }”), and if the Indices attribute is not specified
or contains no glyph indices, then a consumer MUST instantiate an error condition.

```java
public final void setUnicodeString(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the unicode string. Contains the string of text rendered by the Glyphs element. The text is specified as Unicode code points. If the UnicodeString attribute of the Glyphs element is not specified or contains an empty value (“” or “{ }”), and if the Indices attribute is not specified or contains no glyph indices, then a consumer MUST instantiate an error condition. |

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

