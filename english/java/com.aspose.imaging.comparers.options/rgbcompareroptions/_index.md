---
title: RgbComparerOptions
second_title: Aspose.Imaging for Java API Reference
description: Provides options for comparing images based on RGB channels.
type: docs
weight: 13
url: /java/com.aspose.imaging.comparers.options/rgbcompareroptions/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.imaging.comparers.options.IHasMaxDifferencePercent](../../com.aspose.imaging.comparers.options/ihasmaxdifferencepercent)
```
public class RgbComparerOptions implements IHasMaxDifferencePercent
```

Provides options for comparing images based on RGB channels.
## Constructors

| Constructor | Description |
| --- | --- |
| [RgbComparerOptions()](#RgbComparerOptions--) |  |
## Methods

| Method | Description |
| --- | --- |
| [getMaxChannelDifference()](#getMaxChannelDifference--) | Gets the maximum allowed difference per ARGB channel (0-255). |
| [setMaxChannelDifference(byte value)](#setMaxChannelDifference-byte-) | Sets the maximum allowed difference per ARGB channel (0-255). |
| [isIgnoreAlpha()](#isIgnoreAlpha--) | Gets whether to ignore alpha. |
| [setIgnoreAlpha(boolean value)](#setIgnoreAlpha-boolean-) | Sets whether to ignore alpha. |
| [getMaxDifferencePercent()](#getMaxDifferencePercent--) | Gets the percent of pixels that may differ. |
| [setMaxDifferencePercent(Double value)](#setMaxDifferencePercent-java.lang.Double-) | Sets the percent of pixels that may differ. |
### RgbComparerOptions() {#RgbComparerOptions--}
```
public RgbComparerOptions()
```


### getMaxChannelDifference() {#getMaxChannelDifference--}
```
public final byte getMaxChannelDifference()
```


Gets the maximum allowed difference per ARGB channel (0-255).

**Returns:**
byte - the maximum allowed difference per ARGB channel (0-255).
### setMaxChannelDifference(byte value) {#setMaxChannelDifference-byte-}
```
public final void setMaxChannelDifference(byte value)
```


Sets the maximum allowed difference per ARGB channel (0-255).

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | byte | the maximum allowed difference per ARGB channel (0-255). |

### isIgnoreAlpha() {#isIgnoreAlpha--}
```
public final boolean isIgnoreAlpha()
```


Gets whether to ignore alpha.

**Returns:**
boolean - whether to ignore alpha.
### setIgnoreAlpha(boolean value) {#setIgnoreAlpha-boolean-}
```
public final void setIgnoreAlpha(boolean value)
```


Sets whether to ignore alpha.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | boolean | whether to ignore alpha. |

### getMaxDifferencePercent() {#getMaxDifferencePercent--}
```
public final Double getMaxDifferencePercent()
```


Gets the percent of pixels that may differ.

**Returns:**
java.lang.Double - the percent of pixels that may differ.
### setMaxDifferencePercent(Double value) {#setMaxDifferencePercent-java.lang.Double-}
```
public final void setMaxDifferencePercent(Double value)
```


Sets the percent of pixels that may differ.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.Double | the percent of pixels that may differ. |

