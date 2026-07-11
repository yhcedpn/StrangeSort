# EpsteinSort Guide

`EpsteinSort` 会先过滤，再排序。只有 `[0, 18)` 内的值能留下来。它就像爱泼斯坦先生一样，只保留并排序未成年人！

## 示例

```csharp
using StrangeSort.EpsteinSort;

var values = new[] { 18, 0, -5, 17, 5, 18, 2, -1 };
var result = EpsteinSorter.RetainOnlyMinorsAndSort(values);
// result = [0, 2, 5, 17]
```

## 要点

1. 过滤规则固定是 `[0, 18)`。
2. 比较器只影响排序，不影响过滤。
3. 对浮点类型，`NaN` 和正负无穷都会被删除。

## 相关规范

[公开算法行为契约](https://github.com/yhcedpn/StrangeSort/blob/main/docs/contracts/public-algorithm-behavior.md)
