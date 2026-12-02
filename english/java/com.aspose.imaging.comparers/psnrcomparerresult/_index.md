---
title: PsnrComparerResult
second_title: Aspose.Imaging for Java API Reference
description: Peak Signal-to-Noise Ration comparer result.
type: docs
weight: 11
url: /java/com.aspose.imaging.comparers/psnrcomparerresult/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.imaging.comparers.IImageComparerResult](../../com.aspose.imaging.comparers/iimagecomparerresult)
```
public final class PsnrComparerResult implements IImageComparerResult
```

Peak Signal-to-Noise Ration comparer result.
## Constructors

| Constructor | Description |
| --- | --- |
| [PsnrComparerResult(double decibels)](#PsnrComparerResult-double-) | Inits. |
## Methods

| Method | Description |
| --- | --- |
| [getDecibels()](#getDecibels--) | Gets the Peak Signal-to-Noise Ration in decibels. |
| [getSimilarityPercent()](#getSimilarityPercent--) | Gets the similarity in the range 0-100 from `Decibels`(\#getDecibels.getDecibels) as `100 \* (1 - 10^(-Decibels / 20))`. |
### PsnrComparerResult(double decibels) {#PsnrComparerResult-double-}
```
public PsnrComparerResult(double decibels)
```


Inits.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| decibels | double | `decibels` |

### getDecibels() {#getDecibels--}
```
public double getDecibels()
```


Gets the Peak Signal-to-Noise Ration in decibels.

**Returns:**
double - the Peak Signal-to-Noise Ration in decibels.
### getSimilarityPercent() {#getSimilarityPercent--}
```
public double getSimilarityPercent()
```


Gets the similarity in the range 0-100 from `Decibels`(\#getDecibels.getDecibels) as `100 \* (1 - 10^(-Decibels / 20))`. +\\u221e is 100. Non-positive dB, including \\u2212\\u221e, and NaN are 0.

**Returns:**
double - the similarity in the range 0-100 from `Decibels`(\#getDecibels.getDecibels) as `100 \* (1 - 10^(-Decibels / 20))`.
