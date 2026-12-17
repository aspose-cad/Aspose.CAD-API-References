---
title: "CadDimensionStyleTable Class"
linktitle: "CadDimensionStyleTable"
articleTitle: "CadDimensionStyleTable"
second_title: "Aspose.CAD for Java API Reference"
description: "com.aspose.cad.fileformats.cad.cadtables.CadDimensionStyleTable class. The Cad dimension style table."
type: docs
weight: 40
url: "/java/com.aspose.cad.fileformats.cad.cadtables/caddimensionstyletable/"
keywords: "CadDimensionStyleTable, com.aspose.cad.fileformats.cad.cadtables, Aspose.CAD for Java, Aspose.CAD API Reference"
product_version: "26.10"
---
## CadDimensionStyleTable class

The Cad dimension style table.

```java
public class CadDimensionStyleTable extends CadOwnedObjectBase
```

## Constructors

| Name | Description |
| --- | --- |
| [CadDimensionStyleTable](#constructor)() | Initializes a new instance of the CadDimensionStyleTable class. |

## Methods

| Name | Description |
| --- | --- |
| [equals](#equals)(Object) |  |
| [getApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getapplicationcodescontainer)() | Returns the application defined codes container. |
| [getAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattribute102values)() | Returns the attribute102 values. |
| [getAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getattributes)() | Returns the attributes. |
| [getClass](#getclass)() |  |
| [getDimAltMzf](#getdimaltmzf)() | Returns alternate sub-zero factor for dimensions. |
| [getDimAltMzs](#getdimaltmzs)() | Returns alternate sub-zero suffix for dimensions. |
| [getDimMzf](#getdimmzf)() | Returns sub-zero factor for dimensions. |
| [getDimMzs](#getdimmzs)() | Returns sub-zero suffix for dimensions. |
| [getDimTxtDirection](#getdimtxtdirection)() | Returns the reading direction of the text in dimension. 0 (false) value corresponds to left-to-right, 1 (true) corresponds to right-to-left. |
| [getDimadec](#getdimadec)() | Returns the number of precision places displayed in angular dimensions. |
| [getDimalt](#getdimalt)() | Returns the mode for displaying alternate units in dimension. If value is 0 alternate units are off, if the value is 1 alternate units are on. |
| [getDimaltd](#getdimaltd)() | Returns the number of decimal places in alternate units. If Dimalt is turned on, this value sets the number of digits displayed after the decimal point. |
| [getDimaltf](#getdimaltf)() | Returns the multiplier for the alternate units. If Dimalt is turned on, this value sets the factor of multiplying linear dimensions. Represents the number of millimeters in an inch. |
| [getDimaltrnd](#getdimaltrnd)() | Returns the rounding value for the alternate units, e.g., 0.0000. |
| [getDimalttd](#getdimalttd)() | Returns the number of decimal places for the tolerance values in the alternate units of a dimension. |
| [getDimalttz](#getdimalttz)() | Returns the mode for alternate tolerance zero suppression. |
| [getDimaltu](#getdimaltu)() | Returns the format for alternate units of all dimension styles (except angular). |
| [getDimaltz](#getdimaltz)() | Returns the suppression of zeros for alternate unit dimension values. |
| [getDimapost](#getdimapost)() | Returns a text prefix and/or suffix to the alternate dimension test for all dimensions styles (except angular). |
| [getDimarcsym](#getdimarcsym)() | Returns the mode to display arc symbols for arc length dimension. Possible values are: 0 (the arc length symbol is before the text of dimension), 1 (the arc length symbol is above the text of dimension), 2 (the arc length symbol is not shown). |
| [getDimasz](#getdimasz)() | Returns the size of dimension arrowheads. Applicable only when Dimtsz is 0. |
| [getDimatfit](#getdimatfit)() | Returns the mode for the arranging dimension text and arrows when there is not enough space. Possible values are: 0 (text and arrows will be outside extension lines), 1 (arrows will be moved first), 2 (text will be moved first), 3 (the best move of arrows or text will be applied). |
| [getDimaunit](#getdimaunit)() | Returns the units for angular dimensions. Possible values are: 0 (decimal degrees), 1 (degrees/minutes/seconds), 2 (gradians), 3 (radians). |
| [getDimazin](#getdimazin)() | Returns the mode to suppress zeros for angular dimensions. Possible values are: 0 (displays all zeros), 1 (suppresses leading zeros), 2 (suppresses trailing zeros), 3 (suppresses leading and trailing zeros). |
| [getDimblk](#getdimblk)() | Returns the arrowhead block name used at the ends of dimension lines. Valid standard names are ".", "_DOT", "_DOTSMALL", "_DOTBLANK", "_ORIGIN", "_ORIGIN2", "_OPEN", "_OPEN90", "_OPEN30", "_CLOSED", "_SMALL", "_NONE", "_OBLIQUE", "_BOXFILLED", "_BOXBLANK", "_CLOSEDBLANK","_DATUMFILLED", "_DATUMBLANK", "_INTEGRAL", "_ARCHTICK". |
| [getDimblk1](#getdimblk1)() | Returns the arrowhead for the first dimension line if Dimsah is 1. |
| [getDimblk1Handle](#getdimblk1handle)() | Returns the handle for the block referenced by Dimblk1. |
| [getDimblk2](#getdimblk2)() | Returns the arrowhead for the second dimension line if Dimsah is 1. |
| [getDimblk2Handle](#getdimblk2handle)() | Returns the handle for the block referenced by Dimblk2. |
| [getDimblkHandle](#getdimblkhandle)() | Returns the handle for the block referenced by Dimblk. |
| [getDimcen](#getdimcen)() | Returns the mode of drawing arc/circle center marks and centerlines. If the value is 0 no center marks are drawn, if negative cernterlines are drawn, if positive center marks are drawn. |
| [getDimclrd](#getdimclrd)() | Returns color to dimension lines, arrowheads, and dimension leader lines. Possible values are 1-225 (color index), 0 - by block, 256 - by layer. |
| [getDimclre](#getdimclre)() | Returns color to dimension extension lines. Possible values are 1-225 (color index), 0 - by block, 256 - by layer. |
| [getDimclrt](#getdimclrt)() | Returns color to dimension text. Possible values are 1-225 (color index), 0 - by block, 256 - by layer. |
| [getDimdec](#getdimdec)() | Returns the number of decimal places displayed for the primary units of a dimension. |
| [getDimdle](#getdimdle)() | Returns the distance the dimension line extends beyond the extension line. Applied when oblique strokes (not arrowheads) are drawn. |
| [getDimdli](#getdimdli)() | Returns the spacing of the dimension lines in baseline dimensions. Each dimension line is offset from the previous one by this value, if necessary, to avoid drawing over it. |
| [getDimdsep](#getdimdsep)() | Returns a decimal separator. Decimal point is used be default. |
| [getDimexe](#getdimexe)() | Returns the distance between extension line and dimension line. |
| [getDimexo](#getdimexo)() | Returns the distance between extension lines and origin points. |
| [getDimfit](#getdimfit)() | Returns the combination of Dimatfit and Dimtmove. If this value is in range 0 � 3, then Dimatfit is also set to 0 � 3 and Dumtmove is set to 0. It this value is 4 or 5, then Dimatfit is 3 and Dimtmove is 1 or 2. |
| [getDimfrac](#getdimfrac)() | Returns the fraction mode for architectural or fractional units (Dimlunit). Possible values are 0 (horizontal stacking), 1 (diagonal stacking), 2 (no stacking). |
| [getDimfxl](#getdimfxl)() | Error in comments: File: C:\Users\andre\AppData\Local\Temp\a26a1406-9b0f-4fbc-ba7c-be3894041e2f\src\Cad.core\FileFormats\Cad\CadTables\CadDimensionStyleTable.cs NodeType: Metaspec.CsPropertyAccessor LineInfo: Line:1049, Column:13 Exception: System.InvalidOperationException: Операция является недопустимой из-за текущего состояния объекта. в Aspose.CsPorterJava.AstTransformer.DcTransformer.Translators.DcTranslator.ValidateTags(DcTag dcTag, DcEtag dcEtag) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DcTransformer\Translators\DcTranslator.cs:строка 146 в Aspose.CsPorterJava.AstTransformer.DcTransformer.CommentTranslator.TranslateToNetComment(CsNode node, DcData data) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DcTransformer\CommentTranslator.cs:строка 27 в Aspose.CsPorterJava.AstTransformer.DeclarationVisitors.CommentsConverter.TranslateComments(CsNode node, DcData data, CsEntity entity, IJavaCommentProcessor javaCommentProcessor) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DeclarationVisitors\CommentsConverter.cs:строка 172 |
| [getDimfxlon](#getdimfxlon)() | Returns whether the lengths of the extension are fixed. If the value is true (1), the lengths of the extension lines are set in DIMFXL. |
| [getDimgap](#getdimgap)() | Returns the distance around the dimension text when the dimension line breaks it. |
| [getDimjogang](#getdimjogang)() | Returns the angle of the transverse segment of the dimension line in a jogged radius dimension. |
| [getDimjust](#getdimjust)() | Returns the mode for horizontal positioning of text. Possible values are: 0 (text is above the dimension line and centered between the extension lines), 1 (the text is next to the first extension line), 2 (the text is next to the second extension line), 3 (the text is above and aligned with the first extension line), 4 (the text is above and aligned with the second extension line). |
| [getDimldrblk](#getdimldrblk)() | Returns the arrow type for leaders. The list of available values is the same as for Dimblk. |
| [getDimlfac](#getdimlfac)() | Returns a scale factor for linear dimension measurements. |
| [getDimlim](#getdimlim)() | Returns dimension limits as the default text. Possible values are: 0 (limits are not generated as default text), 1 (limits are generated as default text). If this value is 1 Dimtol value is considered as off. |
| [getDimlunit](#getdimlunit)() | Returns units mode (not applied to angular dimensions). Possible values are: 1 (scientific), 2 (decimal), 3 (engineering), 4 (architectural stacked), 5 (fractional stacked), 6 (Microsoft Windows Desktop). |
| [getDimlwd](#getdimlwd)() | Returns the lineweight of dimension lines. Possible values are: -3 (default LWDEFAULT value), -2 (by block), -1 (by layer). |
| [getDimlwe](#getdimlwe)() | Returns the lineweight of extension lines. Possible values are: -3 (default LWDEFAULT value), -2 (by block), -1 (by layer). |
| [getDimpost](#getdimpost)() | Returns the text prefix or suffix (or both) for the dimension measurement. The `<>` placeholder positions the dimension value within the text. |
| [getDimrnd](#getdimrnd)() | Returns rounding precision for dimension distance (except angular dimensions). |
| [getDimsah](#getdimsah)() | Returns which arrowhead bocks should be used. If the value is 0 the arrowheads set up by Dimblk are used, if the value is 1 the arrwheads from Dimblk1 and Dimblk2 are used. |
| [getDimscale](#getdimscale)() | Returns the scale of the dimension. Applicable to the sizes, distances, and offsets but not to the measured lengths, coordinates, and angles. |
| [getDimsd1](#getdimsd1)() | Returns the suppression of the first dimension line and arrowhead. Possible values are: 0 (not suppressed), 1 (suppressed). |
| [getDimsd2](#getdimsd2)() | Returns the suppression of the second dimension line and arrowhead. Possible values are: 0 (not suppressed), 1 (suppressed). |
| [getDimse1](#getdimse1)() | Returns the suppression of the first extension line. Possible values are: 0 (not suppressed), 1 (suppressed). |
| [getDimse2](#getdimse2)() | Returns the suppression of the second extension line. Possible values are: 0 (not suppressed), 1 (suppressed). |
| [getDimsoxd](#getdimsoxd)() | Returns the suppression of arrowheads if there is not enough space inside the extension lines. Possible values are: 0 (not suppressed), 1 (suppressed). |
| [getDimtad](#getdimtad)() | Returns the mode for vertical position of text in relation to the dimension line. Possible values are: 0 (centered between the extension lines), 1 (above the dimension line), 2 (on the side of the dimension line farthest away from the defining points), 3 (position is according to Japanese Industrial Standards (JIS)), 4 (below the dimension line). |
| [getDimtdec](#getdimtdec)() | Returns the number of decimal places to display in tolerance values for the primary units in a dimension. Applicable only when Dimtol is on. |
| [getDimtfac](#getdimtfac)() | Returns a scale factor for the text height of fractions and tolerance values relative to the dimension text height. |
| [getDimtfill](#getdimtfill)() | Returns the fill background of dimension text. Possible values are: 0 (no background), 1 (the background color of the drawing), 2 (the color specified by Dimtfillclr). |
| [getDimtfillclr](#getdimtfillclr)() | Returns the fill background of dimension text. Possible values are: 0 (no background), 1 (the background color of the drawing), 2 (the color specified by Dimtfillclr). |
| [getDimtih](#getdimtih)() | Returns the position of dimension text inside the extension lines (except ordinate dimensions). Possible values are: 0 (aligns text with the dimension line), 1 (horizontal text). |
| [getDimtix](#getdimtix)() | Returns whether text should be drawn between extension lines. Possible values are: 0 (text is inside the extension lines), 1 (text is between the extension lines even if it would ordinarily be placed outside those lines). |
| [getDimtm](#getdimtm)() | Returns the minimum tolerance limit for dimension text. Applied when Dimtol or Dimlim is on. |
| [getDimtmove](#getdimtmove)() | Returns the mode for dimension text movement. Possible values are: 0 (move the dimension line with dimension text), 1 (Add a leader when dimension text is moved), 2 (move text freely). |
| [getDimtofl](#getdimtofl)() | Returns the mode to draw a dimension line between the extension lines even when the text is placed outside. Possible values are: 0 (do not draw dimension lines between the measured points), 1 (draw dimension lines between the measured points). |
| [getDimtoh](#getdimtoh)() | Returns the position of dimension text outside the extension lines. Possible values are: 0 (align text with the dimension line), 1 (text is horizontal). |
| [getDimtol](#getdimtol)() | Returns whether tolerances should be added to dimension text. Possible values are: 0 (off), 1 (on, Dimlim is considered as off). |
| [getDimtolj](#getdimtolj)() | Returns the vertical justification for tolerance values relative to the text. Possible values are: 0 (bottom), 1 (middle), 2 (top). |
| [getDimtp](#getdimtp)() | Returns the maximum tolerance limit for dimension text. Applied when Dimtol or Dimlim is on. |
| [getDimtsz](#getdimtsz)() | Returns mode of drawing strokes and arrowheads for linear, radius, and diameter diensions. If the value is 0 arrowheads will be drawn, positive value defines the size of oblique strokes instead of arrowheads. The value is multiplied by the Dimscale. |
| [getDimtvp](#getdimtvp)() | Returns the vertical position of dimension text above or below the dimension line. |
| [getDimtxsty](#getdimtxsty)() | Returns the text style name of the dimension. |
| [getDimtxt](#getdimtxt)() | Returns the height of dimension text. |
| [getDimtzin](#getdimtzin)() | Returns the suppression of zeros in tolerance values. Possible values are: 0 (suppresses zero feet and precisely zero inches), 1 (uncludes zero feet and precisely zero inches), 2 (includes zero feet and suppresses zero inches), 3 (includes zero inches and suppresses zero feet), 4 (suppresses leading zeros), 8 (suppresses trailing zeros), 12 (suppresses both leading and trailing zeros). |
| [getDimunit](#getdimunit)() | Returns the value, that was used to set units but now is replaced with Dimlunit and Dimfrac. |
| [getDimupt](#getdimupt)() | Returns the mode for user-positioned text. Possible values are: 0 (cursor controls only the dimension line location), 1 (cursor controls both the text position and the dimension line location). |
| [getDimzin](#getdimzin)() | Returns the suppression of zeros in the primary unit value. Possible values arer: 0 (suppresses zero feet and precisely zero inches), 1 (includes zero feet and precisely zero inches), 2 (includes zero feet and suppresses zero inches), 3 (includes zero inches and suppresses zero feet), 4 (bit 3, suppresses leading zeros), 8 (bit 4, suppresses trailing zeros), 12 (bit 3 and bit 4, suppresses both leading and trailing zeros). |
| [getEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getembeddedobjectscontainer)() | Returns the embedded objects container. |
| [getHandleDimstyle](#gethandledimstyle)() | Returns the handle dimstyle. |
| [getHardOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#gethardowner)() | Returns the hard owner. |
| [getNumreactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getnumreactors)() | The Numreactors. |
| [getObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getobjecthandle)() | Returns the object handle. |
| [getReactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getreactors)() | Get or sets the reactors handle. |
| [getSoftOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getsoftowner)() | Returns the soft owner. |
| [getStandardFlag](#getstandardflag)() | Returns the standard flag bit-coded values. Possible values are: 16 (table entry is externally dependent on an xref), 32 and 16 (the externally dependent xref has been successfully resolved), 64 (the table entry was referenced by at least one entity in the drawing the last time the drawing was edited. |
| [getStorageFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#getstorageflag)() | Returns a value indicating that this entity has associated binary data in the data store. |
| [getStyleName](#getstylename)() | Returns the dimension style name. |
| [getUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getuid)() | Identifier to use if object handle doesn't work. Done as method not to disturb FileComparer's property comparer |
| [getXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#getxdatacontainer)() | Returns the xdata container. |
| [hashCode](#hashcode)() |  |
| [isSoftOwnerSet](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#issoftownerset)() | Returns a value indicating whether soft owner is set. |
| [notify](#notify)() |  |
| [notifyAll](#notifyall)() |  |
| [setApplicationCodesContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setapplicationcodescontainer)(CadApplicationCodesContainer) | Sets the application defined codes container. |
| [setAttribute102Values](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattribute102values)(List&lt;CadCodeValue&gt;) | Sets the attribute102 values. |
| [setAttributes](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setattributes)(List&lt;CadObjectAttribute&gt;) | Sets the attributes. |
| [setDimAltMzf](#setdimaltmzf)(double) | Sets alternate sub-zero factor for dimensions. |
| [setDimAltMzs](#setdimaltmzs)(String) | Sets alternate sub-zero suffix for dimensions. |
| [setDimMzf](#setdimmzf)(double) | Sets sub-zero factor for dimensions. |
| [setDimMzs](#setdimmzs)(String) | Sets sub-zero suffix for dimensions. |
| [setDimTxtDirection](#setdimtxtdirection)(boolean) | Sets the reading direction of the text in dimension. 0 (false) value corresponds to left-to-right, 1 (true) corresponds to right-to-left. |
| [setDimadec](#setdimadec)(short) | Sets the number of precision places displayed in angular dimensions. |
| [setDimalt](#setdimalt)(short) | Sets the mode for displaying alternate units in dimension. If value is 0 alternate units are off, if the value is 1 alternate units are on. |
| [setDimaltd](#setdimaltd)(short) | Sets the number of decimal places in alternate units. If Dimalt is turned on, this value sets the number of digits displayed after the decimal point. |
| [setDimaltf](#setdimaltf)(double) | Sets the multiplier for the alternate units. If Dimalt is turned on, this value sets the factor of multiplying linear dimensions. Represents the number of millimeters in an inch. |
| [setDimaltrnd](#setdimaltrnd)(double) | Sets the rounding value for the alternate units, e.g., 0.0000. |
| [setDimalttd](#setdimalttd)(short) | Sets the number of decimal places for the tolerance values in the alternate units of a dimension. |
| [setDimalttz](#setdimalttz)(short) | Sets the mode for alternate tolerance zero suppression. |
| [setDimaltu](#setdimaltu)(short) | Sets the format for alternate units of all dimension styles (except angular). |
| [setDimaltz](#setdimaltz)(short) | Sets the suppression of zeros for alternate unit dimension values. |
| [setDimapost](#setdimapost)(String) | Sets a text prefix and/or suffix to the alternate dimension test for all dimensions styles (except angular). |
| [setDimarcsym](#setdimarcsym)(int) | Sets the mode to display arc symbols for arc length dimension. Possible values are: 0 (the arc length symbol is before the text of dimension), 1 (the arc length symbol is above the text of dimension), 2 (the arc length symbol is not shown). |
| [setDimasz](#setdimasz)(double) | Sets the size of dimension arrowheads. Applicable only when Dimtsz is 0. |
| [setDimatfit](#setdimatfit)(short) | Sets the mode for the arranging dimension text and arrows when there is not enough space. Possible values are: 0 (text and arrows will be outside extension lines), 1 (arrows will be moved first), 2 (text will be moved first), 3 (the best move of arrows or text will be applied). |
| [setDimaunit](#setdimaunit)(short) | Sets the units for angular dimensions. Possible values are: 0 (decimal degrees), 1 (degrees/minutes/seconds), 2 (gradians), 3 (radians). |
| [setDimazin](#setdimazin)(short) | Sets the mode to suppress zeros for angular dimensions. Possible values are: 0 (displays all zeros), 1 (suppresses leading zeros), 2 (suppresses trailing zeros), 3 (suppresses leading and trailing zeros). |
| [setDimblk](#setdimblk)(String) | Sets the arrowhead block name used at the ends of dimension lines. Valid standard names are ".", "_DOT", "_DOTSMALL", "_DOTBLANK", "_ORIGIN", "_ORIGIN2", "_OPEN", "_OPEN90", "_OPEN30", "_CLOSED", "_SMALL", "_NONE", "_OBLIQUE", "_BOXFILLED", "_BOXBLANK", "_CLOSEDBLANK","_DATUMFILLED", "_DATUMBLANK", "_INTEGRAL", "_ARCHTICK". |
| [setDimblk1](#setdimblk1)(String) | Sets the arrowhead for the first dimension line if Dimsah is 1. |
| [setDimblk1Handle](#setdimblk1handle)(String) | Sets the handle for the block referenced by Dimblk1. |
| [setDimblk2](#setdimblk2)(String) | Sets the arrowhead for the second dimension line if Dimsah is 1. |
| [setDimblk2Handle](#setdimblk2handle)(String) | Sets the handle for the block referenced by Dimblk2. |
| [setDimblkHandle](#setdimblkhandle)(String) | Sets the handle for the block referenced by Dimblk. |
| [setDimcen](#setdimcen)(double) | Sets the mode of drawing arc/circle center marks and centerlines. If the value is 0 no center marks are drawn, if negative cernterlines are drawn, if positive center marks are drawn. |
| [setDimclrd](#setdimclrd)(short) | Sets color to dimension lines, arrowheads, and dimension leader lines. Possible values are 1-225 (color index), 0 - by block, 256 - by layer. |
| [setDimclre](#setdimclre)(short) | Sets color to dimension extension lines. Possible values are 1-225 (color index), 0 - by block, 256 - by layer. |
| [setDimclrt](#setdimclrt)(short) | Sets color to dimension text. Possible values are 1-225 (color index), 0 - by block, 256 - by layer. |
| [setDimdec](#setdimdec)(short) | Sets the number of decimal places displayed for the primary units of a dimension. |
| [setDimdle](#setdimdle)(double) | Sets the distance the dimension line extends beyond the extension line. Applied when oblique strokes (not arrowheads) are drawn. |
| [setDimdli](#setdimdli)(double) | Sets the spacing of the dimension lines in baseline dimensions. Each dimension line is offset from the previous one by this value, if necessary, to avoid drawing over it. |
| [setDimdsep](#setdimdsep)(short) | Sets a decimal separator. Decimal point is used be default. |
| [setDimexe](#setdimexe)(double) | Sets the distance between extension line and dimension line. |
| [setDimexo](#setdimexo)(double) | Sets the distance between extension lines and origin points. |
| [setDimfit](#setdimfit)(short) | Sets the combination of Dimatfit and Dimtmove. If this value is in range 0 � 3, then Dimatfit is also set to 0 � 3 and Dumtmove is set to 0. It this value is 4 or 5, then Dimatfit is 3 and Dimtmove is 1 or 2. |
| [setDimfrac](#setdimfrac)(short) | Sets the fraction mode for architectural or fractional units (Dimlunit). Possible values are 0 (horizontal stacking), 1 (diagonal stacking), 2 (no stacking). |
| [setDimfxl](#setdimfxl)(double) | Error in comments: File: C:\Users\andre\AppData\Local\Temp\a26a1406-9b0f-4fbc-ba7c-be3894041e2f\src\Cad.core\FileFormats\Cad\CadTables\CadDimensionStyleTable.cs NodeType: Metaspec.CsPropertyAccessor LineInfo: Line:1059, Column:13 Exception: System.InvalidOperationException: Операция является недопустимой из-за текущего состояния объекта. в Aspose.CsPorterJava.AstTransformer.DcTransformer.Translators.DcTranslator.ValidateTags(DcTag dcTag, DcEtag dcEtag) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DcTransformer\Translators\DcTranslator.cs:строка 146 в Aspose.CsPorterJava.AstTransformer.DcTransformer.CommentTranslator.TranslateToNetComment(CsNode node, DcData data) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DcTransformer\CommentTranslator.cs:строка 27 в Aspose.CsPorterJava.AstTransformer.DeclarationVisitors.CommentsConverter.TranslateComments(CsNode node, DcData data, CsEntity entity, IJavaCommentProcessor javaCommentProcessor) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DeclarationVisitors\CommentsConverter.cs:строка 172 |
| [setDimfxlon](#setdimfxlon)(boolean) | Sets whether the lengths of the extension are fixed. If the value is true (1), the lengths of the extension lines are set in DIMFXL. |
| [setDimgap](#setdimgap)(double) | Sets the distance around the dimension text when the dimension line breaks it. |
| [setDimjogang](#setdimjogang)(double) | Sets the angle of the transverse segment of the dimension line in a jogged radius dimension. |
| [setDimjust](#setdimjust)(short) | Sets the mode for horizontal positioning of text. Possible values are: 0 (text is above the dimension line and centered between the extension lines), 1 (the text is next to the first extension line), 2 (the text is next to the second extension line), 3 (the text is above and aligned with the first extension line), 4 (the text is above and aligned with the second extension line). |
| [setDimldrblk](#setdimldrblk)(String) | Sets the arrow type for leaders. The list of available values is the same as for Dimblk. |
| [setDimlfac](#setdimlfac)(double) | Sets a scale factor for linear dimension measurements. |
| [setDimlim](#setdimlim)(short) | Sets dimension limits as the default text. Possible values are: 0 (limits are not generated as default text), 1 (limits are generated as default text). If this value is 1 Dimtol value is considered as off. |
| [setDimlunit](#setdimlunit)(short) | Sets units mode (not applied to angular dimensions). Possible values are: 1 (scientific), 2 (decimal), 3 (engineering), 4 (architectural stacked), 5 (fractional stacked), 6 (Microsoft Windows Desktop). |
| [setDimlwd](#setdimlwd)(short) | Sets the lineweight of dimension lines. Possible values are: -3 (default LWDEFAULT value), -2 (by block), -1 (by layer). |
| [setDimlwe](#setdimlwe)(short) | Sets the lineweight of extension lines. Possible values are: -3 (default LWDEFAULT value), -2 (by block), -1 (by layer). |
| [setDimpost](#setdimpost)(String) | Sets the text prefix or suffix (or both) for the dimension measurement. The `<>` placeholder positions the dimension value within the text. |
| [setDimrnd](#setdimrnd)(double) | Sets rounding precision for dimension distance (except angular dimensions). |
| [setDimsah](#setdimsah)(short) | Sets which arrowhead bocks should be used. If the value is 0 the arrowheads set up by Dimblk are used, if the value is 1 the arrwheads from Dimblk1 and Dimblk2 are used. |
| [setDimscale](#setdimscale)(double) | Sets the scale of the dimension. Applicable to the sizes, distances, and offsets but not to the measured lengths, coordinates, and angles. |
| [setDimsd1](#setdimsd1)(short) | Sets the suppression of the first dimension line and arrowhead. Possible values are: 0 (not suppressed), 1 (suppressed). |
| [setDimsd2](#setdimsd2)(short) | Sets the suppression of the second dimension line and arrowhead. Possible values are: 0 (not suppressed), 1 (suppressed). |
| [setDimse1](#setdimse1)(short) | Sets the suppression of the first extension line. Possible values are: 0 (not suppressed), 1 (suppressed). |
| [setDimse2](#setdimse2)(short) | Sets the suppression of the second extension line. Possible values are: 0 (not suppressed), 1 (suppressed). |
| [setDimsoxd](#setdimsoxd)(short) | Sets the suppression of arrowheads if there is not enough space inside the extension lines. Possible values are: 0 (not suppressed), 1 (suppressed). |
| [setDimtad](#setdimtad)(short) | Sets the mode for vertical position of text in relation to the dimension line. Possible values are: 0 (centered between the extension lines), 1 (above the dimension line), 2 (on the side of the dimension line farthest away from the defining points), 3 (position is according to Japanese Industrial Standards (JIS)), 4 (below the dimension line). |
| [setDimtdec](#setdimtdec)(short) | Sets the number of decimal places to display in tolerance values for the primary units in a dimension. Applicable only when Dimtol is on. |
| [setDimtfac](#setdimtfac)(double) | Sets a scale factor for the text height of fractions and tolerance values relative to the dimension text height. |
| [setDimtfill](#setdimtfill)(short) | Sets the fill background of dimension text. Possible values are: 0 (no background), 1 (the background color of the drawing), 2 (the color specified by Dimtfillclr). |
| [setDimtfillclr](#setdimtfillclr)(short) | Sets the fill background of dimension text. Possible values are: 0 (no background), 1 (the background color of the drawing), 2 (the color specified by Dimtfillclr). |
| [setDimtih](#setdimtih)(Short) | Sets the position of dimension text inside the extension lines (except ordinate dimensions). Possible values are: 0 (aligns text with the dimension line), 1 (horizontal text). |
| [setDimtix](#setdimtix)(short) | Sets whether text should be drawn between extension lines. Possible values are: 0 (text is inside the extension lines), 1 (text is between the extension lines even if it would ordinarily be placed outside those lines). |
| [setDimtm](#setdimtm)(double) | Sets the minimum tolerance limit for dimension text. Applied when Dimtol or Dimlim is on. |
| [setDimtmove](#setdimtmove)(short) | Sets the mode for dimension text movement. Possible values are: 0 (move the dimension line with dimension text), 1 (Add a leader when dimension text is moved), 2 (move text freely). |
| [setDimtofl](#setdimtofl)(short) | Sets the mode to draw a dimension line between the extension lines even when the text is placed outside. Possible values are: 0 (do not draw dimension lines between the measured points), 1 (draw dimension lines between the measured points). |
| [setDimtoh](#setdimtoh)(Short) | Sets the position of dimension text outside the extension lines. Possible values are: 0 (align text with the dimension line), 1 (text is horizontal). |
| [setDimtol](#setdimtol)(short) | Sets whether tolerances should be added to dimension text. Possible values are: 0 (off), 1 (on, Dimlim is considered as off). |
| [setDimtolj](#setdimtolj)(short) | Sets the vertical justification for tolerance values relative to the text. Possible values are: 0 (bottom), 1 (middle), 2 (top). |
| [setDimtp](#setdimtp)(double) | Sets the maximum tolerance limit for dimension text. Applied when Dimtol or Dimlim is on. |
| [setDimtsz](#setdimtsz)(double) | Sets mode of drawing strokes and arrowheads for linear, radius, and diameter diensions. If the value is 0 arrowheads will be drawn, positive value defines the size of oblique strokes instead of arrowheads. The value is multiplied by the Dimscale. |
| [setDimtvp](#setdimtvp)(double) | Sets the vertical position of dimension text above or below the dimension line. |
| [setDimtxsty](#setdimtxsty)(String) | Sets the text style name of the dimension. |
| [setDimtxt](#setdimtxt)(double) | Sets the height of dimension text. |
| [setDimtzin](#setdimtzin)(short) | Sets the suppression of zeros in tolerance values. Possible values are: 0 (suppresses zero feet and precisely zero inches), 1 (uncludes zero feet and precisely zero inches), 2 (includes zero feet and suppresses zero inches), 3 (includes zero inches and suppresses zero feet), 4 (suppresses leading zeros), 8 (suppresses trailing zeros), 12 (suppresses both leading and trailing zeros). |
| [setDimunit](#setdimunit)(short) | Sets the value, that was used to set units but now is replaced with Dimlunit and Dimfrac. |
| [setDimupt](#setdimupt)(short) | Sets the mode for user-positioned text. Possible values are: 0 (cursor controls only the dimension line location), 1 (cursor controls both the text position and the dimension line location). |
| [setDimzin](#setdimzin)(short) | Sets the suppression of zeros in the primary unit value. Possible values arer: 0 (suppresses zero feet and precisely zero inches), 1 (includes zero feet and precisely zero inches), 2 (includes zero feet and suppresses zero inches), 3 (includes zero inches and suppresses zero feet), 4 (bit 3, suppresses leading zeros), 8 (bit 4, suppresses trailing zeros), 12 (bit 3 and bit 4, suppresses both leading and trailing zeros). |
| [setEmbeddedObjectsContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setembeddedobjectscontainer)(CadEmbeddedObjectContainer) | Sets the embedded objects container. |
| [setHandleDimstyle](#sethandledimstyle)(String) | Sets the handle dimstyle. |
| [setHardOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#sethardowner)(String) | Sets the hard owner. |
| [setNumreactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setnumreactors)(int) | The Numreactors |
| [setObjectHandle](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setobjecthandle)(String) | Sets the object handle. |
| [setReactors](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setreactors)(List&lt;String&gt;) | Get or sets the reactors handle |
| [setSoftOwner](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setsoftowner)(String) | Sets the soft owner. |
| [setStandardFlag](#setstandardflag)(short) | Sets the standard flag bit-coded values. Possible values are: 16 (table entry is externally dependent on an xref), 32 and 16 (the externally dependent xref has been successfully resolved), 64 (the table entry was referenced by at least one entity in the drawing the last time the drawing was edited. |
| [setStorageFlag](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/#setstorageflag)(boolean) | Sets a value indicating that this entity has associated binary data in the data store. |
| [setStyleName](#setstylename)(String) | Sets the dimension style name. |
| [setUID](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setuid)(String) | Sets |
| [setXdataContainer](../../com.aspose.cad.fileformats.cad.cadobjects/cadobjectbase/#setxdatacontainer)(CadXdataContainer) | Sets the xdata container. |
| [toString](#tostring)() |  |
| [wait](#wait)() |  |
| [wait](#wait_1)(long) |  |
| [wait](#wait_2)(long, int) |  |

### CadDimensionStyleTable() {#constructor}

Initializes a new instance of the CadDimensionStyleTable class.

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

### getDimAltMzf() {#getdimaltmzf}

Returns alternate sub-zero factor for dimensions.

```java
public final double getDimAltMzf()
```

**Returns:** alternate sub-zero factor for dimensions.

### getDimAltMzs() {#getdimaltmzs}

Returns alternate sub-zero suffix for dimensions.

```java
public final String getDimAltMzs()
```

**Returns:** alternate sub-zero suffix for dimensions.

### getDimMzf() {#getdimmzf}

Returns sub-zero factor for dimensions.

```java
public final double getDimMzf()
```

**Returns:** sub-zero factor for dimensions.

### getDimMzs() {#getdimmzs}

Returns sub-zero suffix for dimensions.

```java
public final String getDimMzs()
```

**Returns:** sub-zero suffix for dimensions.

### getDimTxtDirection() {#getdimtxtdirection}

Returns the reading direction of the text in dimension.
0 (false) value corresponds to left-to-right, 1 (true) corresponds to right-to-left.

The direction of the text in dimension.

```java
public final boolean getDimTxtDirection()
```

**Returns:** the reading direction of the text in dimension. 0 (false) value corresponds to left-to-right, 1 (true) corresponds to right-to-left. The direction of the text in dimension.

### getDimadec() {#getdimadec}

Returns the number of precision places displayed in angular dimensions.

```java
public final short getDimadec()
```

**Returns:** the number of precision places displayed in angular dimensions.

### getDimalt() {#getdimalt}

Returns the mode for displaying alternate units in dimension.
If value is 0 alternate units are off, if the value is 1 alternate units are on.

```java
public final short getDimalt()
```

**Returns:** the mode for displaying alternate units in dimension. If value is 0 alternate units are off, if the value is 1 alternate units are on.

### getDimaltd() {#getdimaltd}

Returns the number of decimal places in alternate units.
If Dimalt is turned on, this value sets the number of digits displayed after the decimal point.

```java
public final short getDimaltd()
```

**Returns:** the number of decimal places in alternate units. If Dimalt is turned on, this value sets the number of digits displayed after the decimal point.

### getDimaltf() {#getdimaltf}

Returns the multiplier for the alternate units.
If Dimalt is turned on, this value sets the factor of multiplying linear dimensions.
Represents the number of millimeters in an inch.

```java
public final double getDimaltf()
```

**Returns:** the multiplier for the alternate units. If Dimalt is turned on, this value sets the factor of multiplying linear dimensions. Represents the number of millimeters in an inch.

### getDimaltrnd() {#getdimaltrnd}

Returns the rounding value for the alternate units, e.g., 0.0000.

```java
public final double getDimaltrnd()
```

**Returns:** the rounding value for the alternate units, e.g., 0.0000.

### getDimalttd() {#getdimalttd}

Returns the number of decimal places for the tolerance values in the alternate units of a dimension.

```java
public final short getDimalttd()
```

**Returns:** the number of decimal places for the tolerance values in the alternate units of a dimension.

### getDimalttz() {#getdimalttz}

Returns the mode for alternate tolerance zero suppression.

```java
public final short getDimalttz()
```

**Returns:** the mode for alternate tolerance zero suppression.

### getDimaltu() {#getdimaltu}

Returns the format for alternate units of all dimension styles (except angular).

```java
public final short getDimaltu()
```

**Returns:** the format for alternate units of all dimension styles (except angular).

### getDimaltz() {#getdimaltz}

Returns the suppression of zeros for alternate unit dimension values.

```java
public final short getDimaltz()
```

**Returns:** the suppression of zeros for alternate unit dimension values.

### getDimapost() {#getdimapost}

Returns a text prefix and/or suffix to the alternate dimension test for all dimensions styles (except angular).

```java
public final String getDimapost()
```

**Returns:** a text prefix and/or suffix to the alternate dimension test for all dimensions styles (except angular).

### getDimarcsym() {#getdimarcsym}

Returns the mode to display arc symbols for arc length dimension.
Possible values are: 0 (the arc length symbol is before the text of dimension), 1 (the arc length symbol is above
the text of dimension), 2 (the arc length symbol is not shown).

The mode to display arc symbols for arc length dimension.

```java
public final int getDimarcsym()
```

**Returns:** the mode to display arc symbols for arc length dimension. Possible values are: 0 (the arc length symbol is before the text of dimension), 1 (the arc length symbol is above the text of dimension), 2 (the arc length symbol is not shown).

### getDimasz() {#getdimasz}

Returns the size of dimension arrowheads.
Applicable only when Dimtsz is 0.

```java
public final double getDimasz()
```

**Returns:** the size of dimension arrowheads. Applicable only when Dimtsz is 0.

### getDimatfit() {#getdimatfit}

Returns the mode for the arranging dimension text and arrows when there is not enough space.
Possible values are: 0 (text and arrows will be outside extension lines), 1 (arrows will be moved first),
2 (text will be moved first), 3 (the best move of arrows or text will be applied).

```java
public final short getDimatfit()
```

**Returns:** the mode for the arranging dimension text and arrows when there is not enough space. Possible values are: 0 (text and arrows will be outside extension lines), 1 (arrows will be moved first), 2 (text will be moved first), 3 (the best move of arrows or text will be applied).

### getDimaunit() {#getdimaunit}

Returns the units for angular dimensions.
Possible values are: 0 (decimal degrees), 1 (degrees/minutes/seconds), 2 (gradians), 3 (radians).

```java
public final short getDimaunit()
```

**Returns:** the units for angular dimensions. Possible values are: 0 (decimal degrees), 1 (degrees/minutes/seconds), 2 (gradians), 3 (radians).

### getDimazin() {#getdimazin}

Returns the mode to suppress zeros for angular dimensions.
Possible values are: 0 (displays all zeros), 1 (suppresses leading zeros), 2 (suppresses trailing zeros),
3 (suppresses leading and trailing zeros).

```java
public final short getDimazin()
```

**Returns:** the mode to suppress zeros for angular dimensions. Possible values are: 0 (displays all zeros), 1 (suppresses leading zeros), 2 (suppresses trailing zeros), 3 (suppresses leading and trailing zeros).

### getDimblk() {#getdimblk}

Returns the arrowhead block name used at the ends of dimension lines.
Valid standard names are ".", "_DOT", "_DOTSMALL", "_DOTBLANK",
"_ORIGIN", "_ORIGIN2", "_OPEN", "_OPEN90", "_OPEN30", "_CLOSED", "_SMALL",
"_NONE", "_OBLIQUE", "_BOXFILLED", "_BOXBLANK", "_CLOSEDBLANK","_DATUMFILLED",
"_DATUMBLANK", "_INTEGRAL", "_ARCHTICK".

The arrowhead block name.

```java
public final String getDimblk()
```

**Returns:** the arrowhead block name used at the ends of dimension lines. Valid standard names are ".", "_DOT", "_DOTSMALL", "_DOTBLANK", "_ORIGIN", "_ORIGIN2", "_OPEN", "_OPEN90", "_OPEN30", "_CLOSED", "_SMALL", "_NONE", "_OBLIQUE", "_BOXFILLED", "_BOXBLANK", "_CLOSEDBLANK","_DATUMFILLED", "_DATUMBLANK", "_INTEGRAL", "_ARCHTICK". The arrowhead block name.

### getDimblk1() {#getdimblk1}

Returns the arrowhead for the first dimension line if Dimsah is 1.

The arrowhead for the first dimension line if Dimsah is 1.

```java
public final String getDimblk1()
```

**Returns:** the arrowhead for the first dimension line if Dimsah is 1.

### getDimblk1Handle() {#getdimblk1handle}

Returns the handle for the block referenced by Dimblk1.

```java
public final String getDimblk1Handle()
```

**Returns:** the handle for the block referenced by Dimblk1.

### getDimblk2() {#getdimblk2}

Returns the arrowhead for the second dimension line if Dimsah is 1.

The arrowhead for the second dimension line if Dimsah is 1.

```java
public final String getDimblk2()
```

**Returns:** the arrowhead for the second dimension line if Dimsah is 1.

### getDimblk2Handle() {#getdimblk2handle}

Returns the handle for the block referenced by Dimblk2.

```java
public final String getDimblk2Handle()
```

**Returns:** the handle for the block referenced by Dimblk2.

### getDimblkHandle() {#getdimblkhandle}

Returns the handle for the block referenced by Dimblk.

```java
public final String getDimblkHandle()
```

**Returns:** the handle for the block referenced by Dimblk.

### getDimcen() {#getdimcen}

Returns the mode of drawing arc/circle center marks and centerlines.
If the value is 0 no center marks are drawn, if negative cernterlines are drawn, if positive center marks are drawn.

```java
public final double getDimcen()
```

**Returns:** the mode of drawing arc/circle center marks and centerlines. If the value is 0 no center marks are drawn, if negative cernterlines are drawn, if positive center marks are drawn.

### getDimclrd() {#getdimclrd}

Returns color to dimension lines, arrowheads, and dimension leader lines.
Possible values are 1-225 (color index), 0 - by block, 256 - by layer.

```java
public final short getDimclrd()
```

**Returns:** color to dimension lines, arrowheads, and dimension leader lines. Possible values are 1-225 (color index), 0 - by block, 256 - by layer.

### getDimclre() {#getdimclre}

Returns color to dimension extension lines.
Possible values are 1-225 (color index), 0 - by block, 256 - by layer.

```java
public final short getDimclre()
```

**Returns:** color to dimension extension lines. Possible values are 1-225 (color index), 0 - by block, 256 - by layer.

### getDimclrt() {#getdimclrt}

Returns color to dimension text.
Possible values are 1-225 (color index), 0 - by block, 256 - by layer.

```java
public final short getDimclrt()
```

**Returns:** color to dimension text. Possible values are 1-225 (color index), 0 - by block, 256 - by layer.

### getDimdec() {#getdimdec}

Returns the number of decimal places displayed for the primary units of a dimension.

```java
public final short getDimdec()
```

**Returns:** the number of decimal places displayed for the primary units of a dimension.

### getDimdle() {#getdimdle}

Returns the distance the dimension line extends beyond the extension line.
Applied when oblique strokes (not arrowheads) are drawn.

```java
public final double getDimdle()
```

**Returns:** the distance the dimension line extends beyond the extension line. Applied when oblique strokes (not arrowheads) are drawn.

### getDimdli() {#getdimdli}

Returns the spacing of the dimension lines in baseline dimensions.
Each dimension line is offset from the previous one by this value, if necessary, to avoid drawing over it.

```java
public final double getDimdli()
```

**Returns:** the spacing of the dimension lines in baseline dimensions. Each dimension line is offset from the previous one by this value, if necessary, to avoid drawing over it.

### getDimdsep() {#getdimdsep}

Returns a decimal separator.
Decimal point is used be default.

```java
public final short getDimdsep()
```

**Returns:** a decimal separator. Decimal point is used be default.

### getDimexe() {#getdimexe}

Returns the distance between extension line and dimension line.

```java
public final double getDimexe()
```

**Returns:** the distance between extension line and dimension line.

### getDimexo() {#getdimexo}

Returns the distance between extension lines and origin points.

```java
public final double getDimexo()
```

**Returns:** the distance between extension lines and origin points.

### getDimfit() {#getdimfit}

Returns the combination of Dimatfit and Dimtmove.
If this value is in range 0 � 3, then Dimatfit is also set to 0 � 3 and Dumtmove is set to 0.
It this value is 4 or 5, then Dimatfit is 3 and Dimtmove is 1 or 2.

```java
public final short getDimfit()
```

**Returns:** the combination of Dimatfit and Dimtmove. If this value is in range 0 � 3, then Dimatfit is also set to 0 � 3 and Dumtmove is set to 0. It this value is 4 or 5, then Dimatfit is 3 and Dimtmove is 1 or 2.

### getDimfrac() {#getdimfrac}

Returns the fraction mode for architectural or fractional units (Dimlunit).
Possible values are 0 (horizontal stacking), 1 (diagonal stacking), 2 (no stacking).

```java
public final short getDimfrac()
```

**Returns:** the fraction mode for architectural or fractional units (Dimlunit). Possible values are 0 (horizontal stacking), 1 (diagonal stacking), 2 (no stacking).

### getDimfxl() {#getdimfxl}

Error in comments:
File: C:\Users\andre\AppData\Local\Temp\a26a1406-9b0f-4fbc-ba7c-be3894041e2f\src\Cad.core\FileFormats\Cad\CadTables\CadDimensionStyleTable.cs
NodeType: Metaspec.CsPropertyAccessor
LineInfo: Line:1049, Column:13
Exception: System.InvalidOperationException: Операция является недопустимой из-за текущего состояния объекта.
в Aspose.CsPorterJava.AstTransformer.DcTransformer.Translators.DcTranslator.ValidateTags(DcTag dcTag, DcEtag dcEtag) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DcTransformer\Translators\DcTranslator.cs:строка 146
в Aspose.CsPorterJava.AstTransformer.DcTransformer.CommentTranslator.TranslateToNetComment(CsNode node, DcData data) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DcTransformer\CommentTranslator.cs:строка 27
в Aspose.CsPorterJava.AstTransformer.DeclarationVisitors.CommentsConverter.TranslateComments(CsNode node, DcData data, CsEntity entity, IJavaCommentProcessor javaCommentProcessor) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DeclarationVisitors\CommentsConverter.cs:строка 172

```java
public final double getDimfxl()
```

**Returns:** error in comments: File: C:\Users\andre\AppData\Local\Temp\a26a1406-9b0f-4fbc-ba7c-be3894041e2f\src\Cad.core\FileFormats\Cad\CadTables\CadDimensionStyleTable.cs NodeType: Metaspec.CsPropertyAccessor LineInfo: Line:1049, Column:13 Exception: System.InvalidOperationException: Операция является недопустимой из-за текущего состояния объекта. в Aspose.CsPorterJava.AstTransformer.DcTransformer.Translators.DcTranslator.ValidateTags(DcTag dcTag, DcEtag dcEtag) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DcTransformer\Translators\DcTranslator.cs:строка 146 в Aspose.CsPorterJava.AstTransformer.DcTransformer.CommentTranslator.TranslateToNetComment(CsNode node, DcData data) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DcTransformer\CommentTranslator.cs:строка 27 в Aspose.CsPorterJava.AstTransformer.DeclarationVisitors.CommentsConverter.TranslateComments(CsNode node, DcData data, CsEntity entity, IJavaCommentProcessor javaCommentProcessor) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DeclarationVisitors\CommentsConverter.cs:строка 172.

### getDimfxlon() {#getdimfxlon}

Returns whether the lengths of the extension are fixed.
If the value is true (1), the lengths of the extension lines are set in DIMFXL.

The value indicating whether the lengths of the extension are fixed.

```java
public final boolean getDimfxlon()
```

**Returns:** whether the lengths of the extension are fixed. If the value is true (1), the lengths of the extension lines are set in DIMFXL. The value indicating whether the lengths of the extension are fixed.

### getDimgap() {#getdimgap}

Returns the distance around the dimension text when the dimension line breaks it.

```java
public final double getDimgap()
```

**Returns:** the distance around the dimension text when the dimension line breaks it.

### getDimjogang() {#getdimjogang}

Returns the angle of the transverse segment of the dimension line in a jogged radius dimension.

```java
public final double getDimjogang()
```

**Returns:** the angle of the transverse segment of the dimension line in a jogged radius dimension.

### getDimjust() {#getdimjust}

Returns the mode for horizontal positioning of text.
Possible values are: 0 (text is above the dimension line and centered between the extension lines),
1 (the text is next to the first extension line), 2 (the text is next to the second extension line),
3 (the text is above and aligned with the first extension line), 4 (the text is above and aligned with the second extension line).

```java
public final short getDimjust()
```

**Returns:** the mode for horizontal positioning of text. Possible values are: 0 (text is above the dimension line and centered between the extension lines), 1 (the text is next to the first extension line), 2 (the text is next to the second extension line), 3 (the text is above and aligned with the first extension line), 4 (the text is above and aligned with the second extension line).

### getDimldrblk() {#getdimldrblk}

Returns the arrow type for leaders.
The list of available values is the same as for Dimblk.

```java
public final String getDimldrblk()
```

**Returns:** the arrow type for leaders. The list of available values is the same as for Dimblk.

### getDimlfac() {#getdimlfac}

Returns a scale factor for linear dimension measurements.

```java
public final double getDimlfac()
```

**Returns:** a scale factor for linear dimension measurements.

### getDimlim() {#getdimlim}

Returns dimension limits as the default text.
Possible values are: 0 (limits are not generated as default text), 1 (limits are generated as default text).
If this value is 1 Dimtol value is considered as off.

```java
public final short getDimlim()
```

**Returns:** dimension limits as the default text. Possible values are: 0 (limits are not generated as default text), 1 (limits are generated as default text). If this value is 1 Dimtol value is considered as off.

### getDimlunit() {#getdimlunit}

Returns units mode (not applied to angular dimensions).
Possible values are: 1 (scientific), 2 (decimal), 3 (engineering), 4 (architectural stacked),
5 (fractional stacked), 6 (Microsoft Windows Desktop).

```java
public final short getDimlunit()
```

**Returns:** units mode (not applied to angular dimensions). Possible values are: 1 (scientific), 2 (decimal), 3 (engineering), 4 (architectural stacked), 5 (fractional stacked), 6 (Microsoft Windows Desktop).

### getDimlwd() {#getdimlwd}

Returns the lineweight of dimension lines.
Possible values are: -3 (default LWDEFAULT value), -2 (by block), -1 (by layer).

```java
public final short getDimlwd()
```

**Returns:** the lineweight of dimension lines. Possible values are: -3 (default LWDEFAULT value), -2 (by block), -1 (by layer).

### getDimlwe() {#getdimlwe}

Returns the lineweight of extension lines.
Possible values are: -3 (default LWDEFAULT value), -2 (by block), -1 (by layer).

```java
public final short getDimlwe()
```

**Returns:** the lineweight of extension lines. Possible values are: -3 (default LWDEFAULT value), -2 (by block), -1 (by layer).

### getDimpost() {#getdimpost}

Returns the text prefix or suffix (or both) for the dimension measurement.
The `<>` placeholder positions the dimension value within the text.

```java
public final String getDimpost()
```

**Returns:** the dimension measurement prefix or suffix

### getDimrnd() {#getdimrnd}

Returns rounding precision for dimension distance (except angular dimensions).

```java
public final double getDimrnd()
```

**Returns:** rounding precision for dimension distance (except angular dimensions).

### getDimsah() {#getdimsah}

Returns which arrowhead bocks should be used.
If the value is 0 the arrowheads set up by Dimblk are used, if the value is 1 the arrwheads from Dimblk1 and Dimblk2 are used.

```java
public final short getDimsah()
```

**Returns:** which arrowhead bocks should be used. If the value is 0 the arrowheads set up by Dimblk are used, if the value is 1 the arrwheads from Dimblk1 and Dimblk2 are used.

### getDimscale() {#getdimscale}

Returns the scale of the dimension.
Applicable to the sizes, distances, and offsets but not to the measured lengths, coordinates, and angles.

```java
public final double getDimscale()
```

**Returns:** the scale of the dimension. Applicable to the sizes, distances, and offsets but not to the measured lengths, coordinates, and angles.

### getDimsd1() {#getdimsd1}

Returns the suppression of the first dimension line and arrowhead.
Possible values are: 0 (not suppressed), 1 (suppressed).

```java
public final short getDimsd1()
```

**Returns:** the suppression of the first dimension line and arrowhead. Possible values are: 0 (not suppressed), 1 (suppressed).

### getDimsd2() {#getdimsd2}

Returns the suppression of the second dimension line and arrowhead.
Possible values are: 0 (not suppressed), 1 (suppressed).

```java
public final short getDimsd2()
```

**Returns:** the suppression of the second dimension line and arrowhead. Possible values are: 0 (not suppressed), 1 (suppressed).

### getDimse1() {#getdimse1}

Returns the suppression of the first extension line.
Possible values are: 0 (not suppressed), 1 (suppressed).

```java
public final short getDimse1()
```

**Returns:** the suppression of the first extension line. Possible values are: 0 (not suppressed), 1 (suppressed).

### getDimse2() {#getdimse2}

Returns the suppression of the second extension line.
Possible values are: 0 (not suppressed), 1 (suppressed).

```java
public final short getDimse2()
```

**Returns:** the suppression of the second extension line. Possible values are: 0 (not suppressed), 1 (suppressed).

### getDimsoxd() {#getdimsoxd}

Returns the suppression of arrowheads if there is not enough space inside the extension lines.
Possible values are: 0 (not suppressed), 1 (suppressed).

```java
public final short getDimsoxd()
```

**Returns:** the suppression of arrowheads if there is not enough space inside the extension lines. Possible values are: 0 (not suppressed), 1 (suppressed).

### getDimtad() {#getdimtad}

Returns the mode for vertical position of text in relation to the dimension line.
Possible values are: 0 (centered between the extension lines), 1 (above the dimension line),
2 (on the side of the dimension line farthest away from the defining points), 3 (position is according to Japanese Industrial Standards (JIS)),
4 (below the dimension line).

```java
public final short getDimtad()
```

**Returns:** the mode for vertical position of text in relation to the dimension line. Possible values are: 0 (centered between the extension lines), 1 (above the dimension line), 2 (on the side of the dimension line farthest away from the defining points), 3 (position is according to Japanese Industrial Standards (JIS)), 4 (below the dimension line).

### getDimtdec() {#getdimtdec}

Returns the number of decimal places to display in tolerance values for the primary units in a dimension.
Applicable only when Dimtol is on.

```java
public final short getDimtdec()
```

**Returns:** the number of decimal places to display in tolerance values for the primary units in a dimension. Applicable only when Dimtol is on.

### getDimtfac() {#getdimtfac}

Returns a scale factor for the text height of fractions and tolerance values relative to the dimension text height.

```java
public final double getDimtfac()
```

**Returns:** a scale factor for the text height of fractions and tolerance values relative to the dimension text height.

### getDimtfill() {#getdimtfill}

Returns the fill background of dimension text.
Possible values are: 0 (no background), 1 (the background color of the drawing), 2 (the color specified by Dimtfillclr).

The the fill background of dimension text.

```java
public final short getDimtfill()
```

**Returns:** the fill background of dimension text. Possible values are: 0 (no background), 1 (the background color of the drawing), 2 (the color specified by Dimtfillclr). The the fill background of dimension text.

### getDimtfillclr() {#getdimtfillclr}

Returns the fill background of dimension text.
Possible values are: 0 (no background), 1 (the background color of the drawing), 2 (the color specified by Dimtfillclr).

The the fill background of dimension text.

```java
public final short getDimtfillclr()
```

**Returns:** the fill background of dimension text. Possible values are: 0 (no background), 1 (the background color of the drawing), 2 (the color specified by Dimtfillclr). The the fill background of dimension text.

### getDimtih() {#getdimtih}

Returns the position of dimension text inside the extension lines (except ordinate dimensions).
Possible values are: 0 (aligns text with the dimension line), 1 (horizontal text).

```java
public final Short getDimtih()
```

**Returns:** the position of dimension text inside the extension lines (except ordinate dimensions). Possible values are: 0 (aligns text with the dimension line), 1 (horizontal text).

### getDimtix() {#getdimtix}

Returns whether text should be drawn between extension lines.
Possible values are: 0 (text is inside the extension lines), 1 (text is between the extension lines even if it would ordinarily be placed outside those lines).

```java
public final short getDimtix()
```

**Returns:** whether text should be drawn between extension lines. Possible values are: 0 (text is inside the extension lines), 1 (text is between the extension lines even if it would ordinarily be placed outside those lines).

### getDimtm() {#getdimtm}

Returns the minimum tolerance limit for dimension text.
Applied when Dimtol or Dimlim is on.

```java
public final double getDimtm()
```

**Returns:** the minimum tolerance limit for dimension text. Applied when Dimtol or Dimlim is on.

### getDimtmove() {#getdimtmove}

Returns the mode for dimension text movement.
Possible values are: 0 (move the dimension line with dimension text), 1 (Add a leader when dimension text is moved),
2 (move text freely).

```java
public final short getDimtmove()
```

**Returns:** the mode for dimension text movement. Possible values are: 0 (move the dimension line with dimension text), 1 (Add a leader when dimension text is moved), 2 (move text freely).

### getDimtofl() {#getdimtofl}

Returns the mode to draw a dimension line between the extension lines even when the text is placed outside.
Possible values are: 0 (do not draw dimension lines between the measured points),
1 (draw dimension lines between the measured points).

```java
public final short getDimtofl()
```

**Returns:** the mode to draw a dimension line between the extension lines even when the text is placed outside. Possible values are: 0 (do not draw dimension lines between the measured points), 1 (draw dimension lines between the measured points).

### getDimtoh() {#getdimtoh}

Returns the position of dimension text outside the extension lines.
Possible values are: 0 (align text with the dimension line), 1 (text is horizontal).

```java
public final Short getDimtoh()
```

**Returns:** the position of dimension text outside the extension lines. Possible values are: 0 (align text with the dimension line), 1 (text is horizontal).

### getDimtol() {#getdimtol}

Returns whether tolerances should be added to dimension text.
Possible values are: 0 (off), 1 (on, Dimlim is considered as off).

```java
public final short getDimtol()
```

**Returns:** whether tolerances should be added to dimension text. Possible values are: 0 (off), 1 (on, Dimlim is considered as off).

### getDimtolj() {#getdimtolj}

Returns the vertical justification for tolerance values relative to the text.
Possible values are: 0 (bottom), 1 (middle), 2 (top).

```java
public final short getDimtolj()
```

**Returns:** the vertical justification for tolerance values relative to the text. Possible values are: 0 (bottom), 1 (middle), 2 (top).

### getDimtp() {#getdimtp}

Returns the maximum tolerance limit for dimension text.
Applied when Dimtol or Dimlim is on.

```java
public final double getDimtp()
```

**Returns:** the maximum tolerance limit for dimension text. Applied when Dimtol or Dimlim is on.

### getDimtsz() {#getdimtsz}

Returns mode of drawing strokes and arrowheads for linear, radius, and diameter diensions.
If the value is 0 arrowheads will be drawn, positive value defines the size of oblique strokes instead of arrowheads.
The value is multiplied by the Dimscale.

```java
public final double getDimtsz()
```

**Returns:** mode of drawing strokes and arrowheads for linear, radius, and diameter diensions. If the value is 0 arrowheads will be drawn, positive value defines the size of oblique strokes instead of arrowheads. The value is multiplied by the Dimscale.

### getDimtvp() {#getdimtvp}

Returns the vertical position of dimension text above or below the dimension line.

```java
public final double getDimtvp()
```

**Returns:** the vertical position of dimension text above or below the dimension line.

### getDimtxsty() {#getdimtxsty}

Returns the text style name of the dimension.

```java
public final String getDimtxsty()
```

**Returns:** the text style name of the dimension.

### getDimtxt() {#getdimtxt}

Returns the height of dimension text.

```java
public final double getDimtxt()
```

**Returns:** the height of dimension text.

### getDimtzin() {#getdimtzin}

Returns the suppression of zeros in tolerance values.
Possible values are: 0 (suppresses zero feet and precisely zero inches), 1 (uncludes zero feet and precisely zero inches),
2 (includes zero feet and suppresses zero inches), 3 (includes zero inches and suppresses zero feet),
4 (suppresses leading zeros), 8 (suppresses trailing zeros), 12 (suppresses both leading and trailing zeros).

```java
public final short getDimtzin()
```

**Returns:** the suppression of zeros in tolerance values. Possible values are: 0 (suppresses zero feet and precisely zero inches), 1 (uncludes zero feet and precisely zero inches), 2 (includes zero feet and suppresses zero inches), 3 (includes zero inches and suppresses zero feet), 4 (suppresses leading zeros), 8 (suppresses trailing zeros), 12 (suppresses both leading and trailing zeros).

### getDimunit() {#getdimunit}

Returns the value, that was used to set units but now is replaced with Dimlunit and Dimfrac.

```java
public final short getDimunit()
```

**Returns:** the value, that was used to set units but now is replaced with Dimlunit and Dimfrac.

### getDimupt() {#getdimupt}

Returns the mode for user-positioned text.
Possible values are: 0 (cursor controls only the dimension line location),
1 (cursor controls both the text position and the dimension line location).

```java
public final short getDimupt()
```

**Returns:** the mode for user-positioned text. Possible values are: 0 (cursor controls only the dimension line location), 1 (cursor controls both the text position and the dimension line location).

### getDimzin() {#getdimzin}

Returns the suppression of zeros in the primary unit value.
Possible values arer: 0 (suppresses zero feet and precisely zero inches), 1 (includes zero feet and precisely zero inches),
2 (includes zero feet and suppresses zero inches), 3 (includes zero inches and suppresses zero feet),
4 (bit 3, suppresses leading zeros), 8 (bit 4, suppresses trailing zeros), 12 (bit 3 and bit 4, suppresses both leading and trailing zeros).

```java
public final short getDimzin()
```

**Returns:** the suppression of zeros in the primary unit value. Possible values arer: 0 (suppresses zero feet and precisely zero inches), 1 (includes zero feet and precisely zero inches), 2 (includes zero feet and suppresses zero inches), 3 (includes zero inches and suppresses zero feet), 4 (bit 3, suppresses leading zeros), 8 (bit 4, suppresses trailing zeros), 12 (bit 3 and bit 4, suppresses both leading and trailing zeros).

### getHandleDimstyle() {#gethandledimstyle}

Returns the handle dimstyle.

The handle dimstyle.

```java
public final String getHandleDimstyle()
```

**Returns:** the handle dimstyle.

### getStandardFlag() {#getstandardflag}

Returns the standard flag bit-coded values.
Possible values are: 16 (table entry is externally dependent on an xref),
32 and 16 (the externally dependent xref has been successfully resolved),
64 (the table entry was referenced by at least one entity in the drawing the last time the drawing was edited.

```java
public final short getStandardFlag()
```

**Returns:** the standard flag bit-coded values. Possible values are: 16 (table entry is externally dependent on an xref), 32 and 16 (the externally dependent xref has been successfully resolved), 64 (the table entry was referenced by at least one entity in the drawing the last time the drawing was edited.

### getStyleName() {#getstylename}

Returns the dimension style name.

```java
public final String getStyleName()
```

**Returns:** the dimension style name.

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

### setDimAltMzf(double) {#setdimaltmzf}

Sets alternate sub-zero factor for dimensions.

```java
public final void setDimAltMzf(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | alternate sub-zero factor for dimensions. |

### setDimAltMzs(String) {#setdimaltmzs}

Sets alternate sub-zero suffix for dimensions.

```java
public final void setDimAltMzs(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | alternate sub-zero suffix for dimensions. |

### setDimMzf(double) {#setdimmzf}

Sets sub-zero factor for dimensions.

```java
public final void setDimMzf(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | sub-zero factor for dimensions. |

### setDimMzs(String) {#setdimmzs}

Sets sub-zero suffix for dimensions.

```java
public final void setDimMzs(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | sub-zero suffix for dimensions. |

### setDimTxtDirection(boolean) {#setdimtxtdirection}

Sets the reading direction of the text in dimension.
0 (false) value corresponds to left-to-right, 1 (true) corresponds to right-to-left.

The direction of the text in dimension.

```java
public final void setDimTxtDirection(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | the reading direction of the text in dimension. 0 (false) value corresponds to left-to-right, 1 (true) corresponds to right-to-left. The direction of the text in dimension. |

### setDimadec(short) {#setdimadec}

Sets the number of precision places displayed in angular dimensions.

```java
public final void setDimadec(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the number of precision places displayed in angular dimensions. |

### setDimalt(short) {#setdimalt}

Sets the mode for displaying alternate units in dimension.
If value is 0 alternate units are off, if the value is 1 alternate units are on.

```java
public final void setDimalt(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the mode for displaying alternate units in dimension. If value is 0 alternate units are off, if the value is 1 alternate units are on. |

### setDimaltd(short) {#setdimaltd}

Sets the number of decimal places in alternate units.
If Dimalt is turned on, this value sets the number of digits displayed after the decimal point.

```java
public final void setDimaltd(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the number of decimal places in alternate units. If Dimalt is turned on, this value sets the number of digits displayed after the decimal point. |

### setDimaltf(double) {#setdimaltf}

Sets the multiplier for the alternate units.
If Dimalt is turned on, this value sets the factor of multiplying linear dimensions.
Represents the number of millimeters in an inch.

```java
public final void setDimaltf(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the multiplier for the alternate units. If Dimalt is turned on, this value sets the factor of multiplying linear dimensions. Represents the number of millimeters in an inch. |

### setDimaltrnd(double) {#setdimaltrnd}

Sets the rounding value for the alternate units, e.g., 0.0000.

```java
public final void setDimaltrnd(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the rounding value for the alternate units, e.g., 0.0000. |

### setDimalttd(short) {#setdimalttd}

Sets the number of decimal places for the tolerance values in the alternate units of a dimension.

```java
public final void setDimalttd(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the number of decimal places for the tolerance values in the alternate units of a dimension. |

### setDimalttz(short) {#setdimalttz}

Sets the mode for alternate tolerance zero suppression.

```java
public final void setDimalttz(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the mode for alternate tolerance zero suppression. |

### setDimaltu(short) {#setdimaltu}

Sets the format for alternate units of all dimension styles (except angular).

```java
public final void setDimaltu(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the format for alternate units of all dimension styles (except angular). |

### setDimaltz(short) {#setdimaltz}

Sets the suppression of zeros for alternate unit dimension values.

```java
public final void setDimaltz(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the suppression of zeros for alternate unit dimension values. |

### setDimapost(String) {#setdimapost}

Sets a text prefix and/or suffix to the alternate dimension test for all dimensions styles (except angular).

```java
public final void setDimapost(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | a text prefix and/or suffix to the alternate dimension test for all dimensions styles (except angular). |

### setDimarcsym(int) {#setdimarcsym}

Sets the mode to display arc symbols for arc length dimension.
Possible values are: 0 (the arc length symbol is before the text of dimension), 1 (the arc length symbol is above
the text of dimension), 2 (the arc length symbol is not shown).

The mode to display arc symbols for arc length dimension.

```java
public final void setDimarcsym(int value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | int | the mode to display arc symbols for arc length dimension. Possible values are: 0 (the arc length symbol is before the text of dimension), 1 (the arc length symbol is above the text of dimension), 2 (the arc length symbol is not shown). |

### setDimasz(double) {#setdimasz}

Sets the size of dimension arrowheads.
Applicable only when Dimtsz is 0.

```java
public final void setDimasz(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the size of dimension arrowheads. Applicable only when Dimtsz is 0. |

### setDimatfit(short) {#setdimatfit}

Sets the mode for the arranging dimension text and arrows when there is not enough space.
Possible values are: 0 (text and arrows will be outside extension lines), 1 (arrows will be moved first),
2 (text will be moved first), 3 (the best move of arrows or text will be applied).

```java
public final void setDimatfit(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the mode for the arranging dimension text and arrows when there is not enough space. Possible values are: 0 (text and arrows will be outside extension lines), 1 (arrows will be moved first), 2 (text will be moved first), 3 (the best move of arrows or text will be applied). |

### setDimaunit(short) {#setdimaunit}

Sets the units for angular dimensions.
Possible values are: 0 (decimal degrees), 1 (degrees/minutes/seconds), 2 (gradians), 3 (radians).

```java
public final void setDimaunit(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the units for angular dimensions. Possible values are: 0 (decimal degrees), 1 (degrees/minutes/seconds), 2 (gradians), 3 (radians). |

### setDimazin(short) {#setdimazin}

Sets the mode to suppress zeros for angular dimensions.
Possible values are: 0 (displays all zeros), 1 (suppresses leading zeros), 2 (suppresses trailing zeros),
3 (suppresses leading and trailing zeros).

```java
public final void setDimazin(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the mode to suppress zeros for angular dimensions. Possible values are: 0 (displays all zeros), 1 (suppresses leading zeros), 2 (suppresses trailing zeros), 3 (suppresses leading and trailing zeros). |

### setDimblk(String) {#setdimblk}

Sets the arrowhead block name used at the ends of dimension lines.
Valid standard names are ".", "_DOT", "_DOTSMALL", "_DOTBLANK",
"_ORIGIN", "_ORIGIN2", "_OPEN", "_OPEN90", "_OPEN30", "_CLOSED", "_SMALL",
"_NONE", "_OBLIQUE", "_BOXFILLED", "_BOXBLANK", "_CLOSEDBLANK","_DATUMFILLED",
"_DATUMBLANK", "_INTEGRAL", "_ARCHTICK".

The arrowhead block name.

```java
public final void setDimblk(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the arrowhead block name used at the ends of dimension lines. Valid standard names are ".", "_DOT", "_DOTSMALL", "_DOTBLANK", "_ORIGIN", "_ORIGIN2", "_OPEN", "_OPEN90", "_OPEN30", "_CLOSED", "_SMALL", "_NONE", "_OBLIQUE", "_BOXFILLED", "_BOXBLANK", "_CLOSEDBLANK","_DATUMFILLED", "_DATUMBLANK", "_INTEGRAL", "_ARCHTICK". The arrowhead block name. |

### setDimblk1(String) {#setdimblk1}

Sets the arrowhead for the first dimension line if Dimsah is 1.

The arrowhead for the first dimension line if Dimsah is 1.

```java
public final void setDimblk1(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the arrowhead for the first dimension line if Dimsah is 1. |

### setDimblk1Handle(String) {#setdimblk1handle}

Sets the handle for the block referenced by Dimblk1.

```java
public final void setDimblk1Handle(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the handle for the block referenced by Dimblk1. |

### setDimblk2(String) {#setdimblk2}

Sets the arrowhead for the second dimension line if Dimsah is 1.

The arrowhead for the second dimension line if Dimsah is 1.

```java
public final void setDimblk2(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the arrowhead for the second dimension line if Dimsah is 1. |

### setDimblk2Handle(String) {#setdimblk2handle}

Sets the handle for the block referenced by Dimblk2.

```java
public final void setDimblk2Handle(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the handle for the block referenced by Dimblk2. |

### setDimblkHandle(String) {#setdimblkhandle}

Sets the handle for the block referenced by Dimblk.

```java
public final void setDimblkHandle(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the handle for the block referenced by Dimblk. |

### setDimcen(double) {#setdimcen}

Sets the mode of drawing arc/circle center marks and centerlines.
If the value is 0 no center marks are drawn, if negative cernterlines are drawn, if positive center marks are drawn.

```java
public final void setDimcen(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the mode of drawing arc/circle center marks and centerlines. If the value is 0 no center marks are drawn, if negative cernterlines are drawn, if positive center marks are drawn. |

### setDimclrd(short) {#setdimclrd}

Sets color to dimension lines, arrowheads, and dimension leader lines.
Possible values are 1-225 (color index), 0 - by block, 256 - by layer.

```java
public final void setDimclrd(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | color to dimension lines, arrowheads, and dimension leader lines. Possible values are 1-225 (color index), 0 - by block, 256 - by layer. |

### setDimclre(short) {#setdimclre}

Sets color to dimension extension lines.
Possible values are 1-225 (color index), 0 - by block, 256 - by layer.

```java
public final void setDimclre(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | color to dimension extension lines. Possible values are 1-225 (color index), 0 - by block, 256 - by layer. |

### setDimclrt(short) {#setdimclrt}

Sets color to dimension text.
Possible values are 1-225 (color index), 0 - by block, 256 - by layer.

```java
public final void setDimclrt(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | color to dimension text. Possible values are 1-225 (color index), 0 - by block, 256 - by layer. |

### setDimdec(short) {#setdimdec}

Sets the number of decimal places displayed for the primary units of a dimension.

```java
public final void setDimdec(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the number of decimal places displayed for the primary units of a dimension. |

### setDimdle(double) {#setdimdle}

Sets the distance the dimension line extends beyond the extension line.
Applied when oblique strokes (not arrowheads) are drawn.

```java
public final void setDimdle(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the distance the dimension line extends beyond the extension line. Applied when oblique strokes (not arrowheads) are drawn. |

### setDimdli(double) {#setdimdli}

Sets the spacing of the dimension lines in baseline dimensions.
Each dimension line is offset from the previous one by this value, if necessary, to avoid drawing over it.

```java
public final void setDimdli(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the spacing of the dimension lines in baseline dimensions. Each dimension line is offset from the previous one by this value, if necessary, to avoid drawing over it. |

### setDimdsep(short) {#setdimdsep}

Sets a decimal separator.
Decimal point is used be default.

```java
public final void setDimdsep(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | a decimal separator. Decimal point is used be default. |

### setDimexe(double) {#setdimexe}

Sets the distance between extension line and dimension line.

```java
public final void setDimexe(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the distance between extension line and dimension line. |

### setDimexo(double) {#setdimexo}

Sets the distance between extension lines and origin points.

```java
public final void setDimexo(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the distance between extension lines and origin points. |

### setDimfit(short) {#setdimfit}

Sets the combination of Dimatfit and Dimtmove.
If this value is in range 0 � 3, then Dimatfit is also set to 0 � 3 and Dumtmove is set to 0.
It this value is 4 or 5, then Dimatfit is 3 and Dimtmove is 1 or 2.

```java
public final void setDimfit(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the combination of Dimatfit and Dimtmove. If this value is in range 0 � 3, then Dimatfit is also set to 0 � 3 and Dumtmove is set to 0. It this value is 4 or 5, then Dimatfit is 3 and Dimtmove is 1 or 2. |

### setDimfrac(short) {#setdimfrac}

Sets the fraction mode for architectural or fractional units (Dimlunit).
Possible values are 0 (horizontal stacking), 1 (diagonal stacking), 2 (no stacking).

```java
public final void setDimfrac(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the fraction mode for architectural or fractional units (Dimlunit). Possible values are 0 (horizontal stacking), 1 (diagonal stacking), 2 (no stacking). |

### setDimfxl(double) {#setdimfxl}

Error in comments:
File: C:\Users\andre\AppData\Local\Temp\a26a1406-9b0f-4fbc-ba7c-be3894041e2f\src\Cad.core\FileFormats\Cad\CadTables\CadDimensionStyleTable.cs
NodeType: Metaspec.CsPropertyAccessor
LineInfo: Line:1059, Column:13
Exception: System.InvalidOperationException: Операция является недопустимой из-за текущего состояния объекта.
в Aspose.CsPorterJava.AstTransformer.DcTransformer.Translators.DcTranslator.ValidateTags(DcTag dcTag, DcEtag dcEtag) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DcTransformer\Translators\DcTranslator.cs:строка 146
в Aspose.CsPorterJava.AstTransformer.DcTransformer.CommentTranslator.TranslateToNetComment(CsNode node, DcData data) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DcTransformer\CommentTranslator.cs:строка 27
в Aspose.CsPorterJava.AstTransformer.DeclarationVisitors.CommentsConverter.TranslateComments(CsNode node, DcData data, CsEntity entity, IJavaCommentProcessor javaCommentProcessor) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DeclarationVisitors\CommentsConverter.cs:строка 172

```java
public final void setDimfxl(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | error in comments: File: C:\Users\andre\AppData\Local\Temp\a26a1406-9b0f-4fbc-ba7c-be3894041e2f\src\Cad.core\FileFormats\Cad\CadTables\CadDimensionStyleTable.cs NodeType: Metaspec.CsPropertyAccessor LineInfo: Line:1059, Column:13 Exception: System.InvalidOperationException: Операция является недопустимой из-за текущего состояния объекта. в Aspose.CsPorterJava.AstTransformer.DcTransformer.Translators.DcTranslator.ValidateTags(DcTag dcTag, DcEtag dcEtag) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DcTransformer\Translators\DcTranslator.cs:строка 146 в Aspose.CsPorterJava.AstTransformer.DcTransformer.CommentTranslator.TranslateToNetComment(CsNode node, DcData data) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DcTransformer\CommentTranslator.cs:строка 27 в Aspose.CsPorterJava.AstTransformer.DeclarationVisitors.CommentsConverter.TranslateComments(CsNode node, DcData data, CsEntity entity, IJavaCommentProcessor javaCommentProcessor) в C:\Dev\Aspose\Tools\.NET\CsPorter\ImagingPorter\odessa-csporter\CsPorter.Core\AstTransformer\DeclarationVisitors\CommentsConverter.cs:строка 172. |

### setDimfxlon(boolean) {#setdimfxlon}

Sets whether the lengths of the extension are fixed.
If the value is true (1), the lengths of the extension lines are set in DIMFXL.

The value indicating whether the lengths of the extension are fixed.

```java
public final void setDimfxlon(boolean value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | whether the lengths of the extension are fixed. If the value is true (1), the lengths of the extension lines are set in DIMFXL. The value indicating whether the lengths of the extension are fixed. |

### setDimgap(double) {#setdimgap}

Sets the distance around the dimension text when the dimension line breaks it.

```java
public final void setDimgap(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the distance around the dimension text when the dimension line breaks it. |

### setDimjogang(double) {#setdimjogang}

Sets the angle of the transverse segment of the dimension line in a jogged radius dimension.

```java
public final void setDimjogang(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the angle of the transverse segment of the dimension line in a jogged radius dimension. |

### setDimjust(short) {#setdimjust}

Sets the mode for horizontal positioning of text.
Possible values are: 0 (text is above the dimension line and centered between the extension lines),
1 (the text is next to the first extension line), 2 (the text is next to the second extension line),
3 (the text is above and aligned with the first extension line), 4 (the text is above and aligned with the second extension line).

```java
public final void setDimjust(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the mode for horizontal positioning of text. Possible values are: 0 (text is above the dimension line and centered between the extension lines), 1 (the text is next to the first extension line), 2 (the text is next to the second extension line), 3 (the text is above and aligned with the first extension line), 4 (the text is above and aligned with the second extension line). |

### setDimldrblk(String) {#setdimldrblk}

Sets the arrow type for leaders.
The list of available values is the same as for Dimblk.

```java
public final void setDimldrblk(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the arrow type for leaders. The list of available values is the same as for Dimblk. |

### setDimlfac(double) {#setdimlfac}

Sets a scale factor for linear dimension measurements.

```java
public final void setDimlfac(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | a scale factor for linear dimension measurements. |

### setDimlim(short) {#setdimlim}

Sets dimension limits as the default text.
Possible values are: 0 (limits are not generated as default text), 1 (limits are generated as default text).
If this value is 1 Dimtol value is considered as off.

```java
public final void setDimlim(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | dimension limits as the default text. Possible values are: 0 (limits are not generated as default text), 1 (limits are generated as default text). If this value is 1 Dimtol value is considered as off. |

### setDimlunit(short) {#setdimlunit}

Sets units mode (not applied to angular dimensions).
Possible values are: 1 (scientific), 2 (decimal), 3 (engineering), 4 (architectural stacked),
5 (fractional stacked), 6 (Microsoft Windows Desktop).

```java
public final void setDimlunit(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | units mode (not applied to angular dimensions). Possible values are: 1 (scientific), 2 (decimal), 3 (engineering), 4 (architectural stacked), 5 (fractional stacked), 6 (Microsoft Windows Desktop). |

### setDimlwd(short) {#setdimlwd}

Sets the lineweight of dimension lines.
Possible values are: -3 (default LWDEFAULT value), -2 (by block), -1 (by layer).

```java
public final void setDimlwd(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the lineweight of dimension lines. Possible values are: -3 (default LWDEFAULT value), -2 (by block), -1 (by layer). |

### setDimlwe(short) {#setdimlwe}

Sets the lineweight of extension lines.
Possible values are: -3 (default LWDEFAULT value), -2 (by block), -1 (by layer).

```java
public final void setDimlwe(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the lineweight of extension lines. Possible values are: -3 (default LWDEFAULT value), -2 (by block), -1 (by layer). |

### setDimpost(String) {#setdimpost}

Sets the text prefix or suffix (or both) for the dimension measurement.
The `<>` placeholder positions the dimension value within the text.

```java
public final void setDimpost(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the dimension measurement prefix or suffix |

### setDimrnd(double) {#setdimrnd}

Sets rounding precision for dimension distance (except angular dimensions).

```java
public final void setDimrnd(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | rounding precision for dimension distance (except angular dimensions). |

### setDimsah(short) {#setdimsah}

Sets which arrowhead bocks should be used.
If the value is 0 the arrowheads set up by Dimblk are used, if the value is 1 the arrwheads from Dimblk1 and Dimblk2 are used.

```java
public final void setDimsah(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | which arrowhead bocks should be used. If the value is 0 the arrowheads set up by Dimblk are used, if the value is 1 the arrwheads from Dimblk1 and Dimblk2 are used. |

### setDimscale(double) {#setdimscale}

Sets the scale of the dimension.
Applicable to the sizes, distances, and offsets but not to the measured lengths, coordinates, and angles.

```java
public final void setDimscale(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the scale of the dimension. Applicable to the sizes, distances, and offsets but not to the measured lengths, coordinates, and angles. |

### setDimsd1(short) {#setdimsd1}

Sets the suppression of the first dimension line and arrowhead.
Possible values are: 0 (not suppressed), 1 (suppressed).

```java
public final void setDimsd1(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the suppression of the first dimension line and arrowhead. Possible values are: 0 (not suppressed), 1 (suppressed). |

### setDimsd2(short) {#setdimsd2}

Sets the suppression of the second dimension line and arrowhead.
Possible values are: 0 (not suppressed), 1 (suppressed).

```java
public final void setDimsd2(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the suppression of the second dimension line and arrowhead. Possible values are: 0 (not suppressed), 1 (suppressed). |

### setDimse1(short) {#setdimse1}

Sets the suppression of the first extension line.
Possible values are: 0 (not suppressed), 1 (suppressed).

```java
public final void setDimse1(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the suppression of the first extension line. Possible values are: 0 (not suppressed), 1 (suppressed). |

### setDimse2(short) {#setdimse2}

Sets the suppression of the second extension line.
Possible values are: 0 (not suppressed), 1 (suppressed).

```java
public final void setDimse2(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the suppression of the second extension line. Possible values are: 0 (not suppressed), 1 (suppressed). |

### setDimsoxd(short) {#setdimsoxd}

Sets the suppression of arrowheads if there is not enough space inside the extension lines.
Possible values are: 0 (not suppressed), 1 (suppressed).

```java
public final void setDimsoxd(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the suppression of arrowheads if there is not enough space inside the extension lines. Possible values are: 0 (not suppressed), 1 (suppressed). |

### setDimtad(short) {#setdimtad}

Sets the mode for vertical position of text in relation to the dimension line.
Possible values are: 0 (centered between the extension lines), 1 (above the dimension line),
2 (on the side of the dimension line farthest away from the defining points), 3 (position is according to Japanese Industrial Standards (JIS)),
4 (below the dimension line).

```java
public final void setDimtad(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the mode for vertical position of text in relation to the dimension line. Possible values are: 0 (centered between the extension lines), 1 (above the dimension line), 2 (on the side of the dimension line farthest away from the defining points), 3 (position is according to Japanese Industrial Standards (JIS)), 4 (below the dimension line). |

### setDimtdec(short) {#setdimtdec}

Sets the number of decimal places to display in tolerance values for the primary units in a dimension.
Applicable only when Dimtol is on.

```java
public final void setDimtdec(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the number of decimal places to display in tolerance values for the primary units in a dimension. Applicable only when Dimtol is on. |

### setDimtfac(double) {#setdimtfac}

Sets a scale factor for the text height of fractions and tolerance values relative to the dimension text height.

```java
public final void setDimtfac(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | a scale factor for the text height of fractions and tolerance values relative to the dimension text height. |

### setDimtfill(short) {#setdimtfill}

Sets the fill background of dimension text.
Possible values are: 0 (no background), 1 (the background color of the drawing), 2 (the color specified by Dimtfillclr).

The the fill background of dimension text.

```java
public final void setDimtfill(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the fill background of dimension text. Possible values are: 0 (no background), 1 (the background color of the drawing), 2 (the color specified by Dimtfillclr). The the fill background of dimension text. |

### setDimtfillclr(short) {#setdimtfillclr}

Sets the fill background of dimension text.
Possible values are: 0 (no background), 1 (the background color of the drawing), 2 (the color specified by Dimtfillclr).

The the fill background of dimension text.

```java
public final void setDimtfillclr(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the fill background of dimension text. Possible values are: 0 (no background), 1 (the background color of the drawing), 2 (the color specified by Dimtfillclr). The the fill background of dimension text. |

### setDimtih(Short) {#setdimtih}

Sets the position of dimension text inside the extension lines (except ordinate dimensions).
Possible values are: 0 (aligns text with the dimension line), 1 (horizontal text).

```java
public final void setDimtih(Short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Short | the position of dimension text inside the extension lines (except ordinate dimensions). Possible values are: 0 (aligns text with the dimension line), 1 (horizontal text). |

### setDimtix(short) {#setdimtix}

Sets whether text should be drawn between extension lines.
Possible values are: 0 (text is inside the extension lines), 1 (text is between the extension lines even if it would ordinarily be placed outside those lines).

```java
public final void setDimtix(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | whether text should be drawn between extension lines. Possible values are: 0 (text is inside the extension lines), 1 (text is between the extension lines even if it would ordinarily be placed outside those lines). |

### setDimtm(double) {#setdimtm}

Sets the minimum tolerance limit for dimension text.
Applied when Dimtol or Dimlim is on.

```java
public final void setDimtm(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the minimum tolerance limit for dimension text. Applied when Dimtol or Dimlim is on. |

### setDimtmove(short) {#setdimtmove}

Sets the mode for dimension text movement.
Possible values are: 0 (move the dimension line with dimension text), 1 (Add a leader when dimension text is moved),
2 (move text freely).

```java
public final void setDimtmove(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the mode for dimension text movement. Possible values are: 0 (move the dimension line with dimension text), 1 (Add a leader when dimension text is moved), 2 (move text freely). |

### setDimtofl(short) {#setdimtofl}

Sets the mode to draw a dimension line between the extension lines even when the text is placed outside.
Possible values are: 0 (do not draw dimension lines between the measured points),
1 (draw dimension lines between the measured points).

```java
public final void setDimtofl(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the mode to draw a dimension line between the extension lines even when the text is placed outside. Possible values are: 0 (do not draw dimension lines between the measured points), 1 (draw dimension lines between the measured points). |

### setDimtoh(Short) {#setdimtoh}

Sets the position of dimension text outside the extension lines.
Possible values are: 0 (align text with the dimension line), 1 (text is horizontal).

```java
public final void setDimtoh(Short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | Short | the position of dimension text outside the extension lines. Possible values are: 0 (align text with the dimension line), 1 (text is horizontal). |

### setDimtol(short) {#setdimtol}

Sets whether tolerances should be added to dimension text.
Possible values are: 0 (off), 1 (on, Dimlim is considered as off).

```java
public final void setDimtol(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | whether tolerances should be added to dimension text. Possible values are: 0 (off), 1 (on, Dimlim is considered as off). |

### setDimtolj(short) {#setdimtolj}

Sets the vertical justification for tolerance values relative to the text.
Possible values are: 0 (bottom), 1 (middle), 2 (top).

```java
public final void setDimtolj(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the vertical justification for tolerance values relative to the text. Possible values are: 0 (bottom), 1 (middle), 2 (top). |

### setDimtp(double) {#setdimtp}

Sets the maximum tolerance limit for dimension text.
Applied when Dimtol or Dimlim is on.

```java
public final void setDimtp(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the maximum tolerance limit for dimension text. Applied when Dimtol or Dimlim is on. |

### setDimtsz(double) {#setdimtsz}

Sets mode of drawing strokes and arrowheads for linear, radius, and diameter diensions.
If the value is 0 arrowheads will be drawn, positive value defines the size of oblique strokes instead of arrowheads.
The value is multiplied by the Dimscale.

```java
public final void setDimtsz(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | mode of drawing strokes and arrowheads for linear, radius, and diameter diensions. If the value is 0 arrowheads will be drawn, positive value defines the size of oblique strokes instead of arrowheads. The value is multiplied by the Dimscale. |

### setDimtvp(double) {#setdimtvp}

Sets the vertical position of dimension text above or below the dimension line.

```java
public final void setDimtvp(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the vertical position of dimension text above or below the dimension line. |

### setDimtxsty(String) {#setdimtxsty}

Sets the text style name of the dimension.

```java
public final void setDimtxsty(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the text style name of the dimension. |

### setDimtxt(double) {#setdimtxt}

Sets the height of dimension text.

```java
public final void setDimtxt(double value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | double | the height of dimension text. |

### setDimtzin(short) {#setdimtzin}

Sets the suppression of zeros in tolerance values.
Possible values are: 0 (suppresses zero feet and precisely zero inches), 1 (uncludes zero feet and precisely zero inches),
2 (includes zero feet and suppresses zero inches), 3 (includes zero inches and suppresses zero feet),
4 (suppresses leading zeros), 8 (suppresses trailing zeros), 12 (suppresses both leading and trailing zeros).

```java
public final void setDimtzin(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the suppression of zeros in tolerance values. Possible values are: 0 (suppresses zero feet and precisely zero inches), 1 (uncludes zero feet and precisely zero inches), 2 (includes zero feet and suppresses zero inches), 3 (includes zero inches and suppresses zero feet), 4 (suppresses leading zeros), 8 (suppresses trailing zeros), 12 (suppresses both leading and trailing zeros). |

### setDimunit(short) {#setdimunit}

Sets the value, that was used to set units but now is replaced with Dimlunit and Dimfrac.

```java
public final void setDimunit(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the value, that was used to set units but now is replaced with Dimlunit and Dimfrac. |

### setDimupt(short) {#setdimupt}

Sets the mode for user-positioned text.
Possible values are: 0 (cursor controls only the dimension line location),
1 (cursor controls both the text position and the dimension line location).

```java
public final void setDimupt(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the mode for user-positioned text. Possible values are: 0 (cursor controls only the dimension line location), 1 (cursor controls both the text position and the dimension line location). |

### setDimzin(short) {#setdimzin}

Sets the suppression of zeros in the primary unit value.
Possible values arer: 0 (suppresses zero feet and precisely zero inches), 1 (includes zero feet and precisely zero inches),
2 (includes zero feet and suppresses zero inches), 3 (includes zero inches and suppresses zero feet),
4 (bit 3, suppresses leading zeros), 8 (bit 4, suppresses trailing zeros), 12 (bit 3 and bit 4, suppresses both leading and trailing zeros).

```java
public final void setDimzin(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the suppression of zeros in the primary unit value. Possible values arer: 0 (suppresses zero feet and precisely zero inches), 1 (includes zero feet and precisely zero inches), 2 (includes zero feet and suppresses zero inches), 3 (includes zero inches and suppresses zero feet), 4 (bit 3, suppresses leading zeros), 8 (bit 4, suppresses trailing zeros), 12 (bit 3 and bit 4, suppresses both leading and trailing zeros). |

### setHandleDimstyle(String) {#sethandledimstyle}

Sets the handle dimstyle.

The handle dimstyle.

```java
public final void setHandleDimstyle(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the handle dimstyle. |

### setStandardFlag(short) {#setstandardflag}

Sets the standard flag bit-coded values.
Possible values are: 16 (table entry is externally dependent on an xref),
32 and 16 (the externally dependent xref has been successfully resolved),
64 (the table entry was referenced by at least one entity in the drawing the last time the drawing was edited.

```java
public final void setStandardFlag(short value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | short | the standard flag bit-coded values. Possible values are: 16 (table entry is externally dependent on an xref), 32 and 16 (the externally dependent xref has been successfully resolved), 64 (the table entry was referenced by at least one entity in the drawing the last time the drawing was edited. |

### setStyleName(String) {#setstylename}

Sets the dimension style name.

```java
public final void setStyleName(String value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| value | String | the dimension style name. |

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

* class [CadOwnedObjectBase](../../com.aspose.cad.fileformats.cad.cadobjects/cadownedobjectbase/)
* namespace [com.aspose.cad.fileformats.cad.cadtables](../../com.aspose.cad.fileformats.cad.cadtables/)
* assembly [Aspose.CAD](../../)

