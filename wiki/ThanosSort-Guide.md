# ThanosSort Guide

`ThanosSort` 会反复按移除策略随机删除当前序列长度的下取整或上取整一半元素，直到剩余结果有序。灭霸在此！

## 示例

```csharp
using StrangeSort.ThanosSort;

var values = new[] { 5, 1, 4, 4, 2, 3 };
var result = ThanosSorter.PruneUntilSorted(
    values,
    comparer: null,
    removalStrategy: RemovalCountStrategy.CeilingHalf,
    random: new Random(2026));
```

## 要点

1. 它不是随机排序，而是随机删到有序。
2. 幸存元素仍保持原有相对顺序。
3. 固定随机种子时结果可复现。

## 相关规范

[公开算法行为契约](https://github.com/yhcedpn/StrangeSort/blob/main/docs/contracts/public-algorithm-behavior.md)
