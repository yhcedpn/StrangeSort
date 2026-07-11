# TrumpSort Guide

`TrumpSort` 会对输入执行一次随机重排，不保证结果有序。无论如何，先赢再说！用它的人每一天都在赢！

## 示例

```csharp
using StrangeSort.TrumpSort;

var values = new[] { 1, 2, 3, 4, 5 };
var result = TrumpSorter.ShuffleAndWin(values, new Random(2026));
```

## 要点

1. 它只做一次 Fisher-Yates shuffle。
2. 不删除元素，不改写元素值。
3. 固定随机种子时结果可复现。

## 相关规范

[公开算法行为契约](https://github.com/yhcedpn/StrangeSort/blob/main/docs/contracts/public-algorithm-behavior.md)
