---
title: BinaryComparerOptions
second_title: Aspose.Imaging for Java API Reference
description: Options for binary image comparison.
type: docs
weight: 10
url: /java/com.aspose.imaging.comparers.options/binarycompareroptions/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.imaging.comparers.options.IHasMaxDifferencePercent](../../com.aspose.imaging.comparers.options/ihasmaxdifferencepercent)
```
public class BinaryComparerOptions implements IHasMaxDifferencePercent
```

Options for binary image comparison.
## Constructors

| Constructor | Description |
| --- | --- |
| [BinaryComparerOptions()](#BinaryComparerOptions--) |  |
## Methods

| Method | Description |
| --- | --- |
| [getMaxDifferencePercent()](#getMaxDifferencePercent--) | Gets the percent of file bytes that may differ. |
| [setMaxDifferencePercent(Double value)](#setMaxDifferencePercent-java.lang.Double-) | Sets the percent of file bytes that may differ. |
| [getRequireEqualLength()](#getRequireEqualLength--) | Gets a value indicating whether compared streams must have equal length. |
| [setRequireEqualLength(boolean value)](#setRequireEqualLength-boolean-) | Sets a value indicating whether compared streams must have equal length. |
### BinaryComparerOptions() {#BinaryComparerOptions--}
```
public BinaryComparerOptions()
```


### getMaxDifferencePercent() {#getMaxDifferencePercent--}
```
public final Double getMaxDifferencePercent()
```


Gets the percent of file bytes that may differ.

**Returns:**
java.lang.Double - the percent of file bytes that may differ.
### setMaxDifferencePercent(Double value) {#setMaxDifferencePercent-java.lang.Double-}
```
public final void setMaxDifferencePercent(Double value)
```


Sets the percent of file bytes that may differ.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.Double | the percent of file bytes that may differ. |

### getRequireEqualLength() {#getRequireEqualLength--}
```
public final boolean getRequireEqualLength()
```


Gets a value indicating whether compared streams must have equal length. When `true` (the default), streams of different length are treated as a complete mismatch.

**Returns:**
boolean - a value indicating whether compared streams must have equal length.
### setRequireEqualLength(boolean value) {#setRequireEqualLength-boolean-}
```
public final void setRequireEqualLength(boolean value)
```


Sets a value indicating whether compared streams must have equal length. When `true` (the default), streams of different length are treated as a complete mismatch.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | a value indicating whether compared streams must have equal length. |

