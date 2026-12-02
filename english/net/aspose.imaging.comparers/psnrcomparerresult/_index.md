---
title: Class PsnrComparerResult
second_title: Aspose.Imaging for .NET API Reference
description: Aspose.Imaging.Comparers.PsnrComparerResult class. Peak SignaltoNoise Ration comparer result
type: docs
weight: 500
url: /net/aspose.imaging.comparers/psnrcomparerresult/
---
## PsnrComparerResult class

Peak Signal-to-Noise Ration comparer result.

```csharp
public sealed class PsnrComparerResult : IImageComparerResult
```

## Properties

| Name | Description |
| --- | --- |
| [Decibels](../../aspose.imaging.comparers/psnrcomparerresult/decibels/) { get; } | Gets the Peak Signal-to-Noise Ration in decibels. |
| [SimilarityPercent](../../aspose.imaging.comparers/psnrcomparerresult/similaritypercent/) { get; } | Gets the similarity in the range 0-100 from [`Decibels`](./decibels/) as `100 * (1 - 10^(-Decibels / 20))`. +∞ is 100. Non-positive dB, including −∞, and NaN are 0. |

### See Also

* interface [IImageComparerResult](../iimagecomparerresult/)
* namespace [Aspose.Imaging.Comparers](../../aspose.imaging.comparers/)
* assembly [Aspose.Imaging](../../)


