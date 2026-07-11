# BrezhnevSort Guide

`BrezhnevSort` 不看输入值，只按输入长度生成 `1..n`。该算法会把任意数值序列直接改写成序数序列，可以让任意数值序列和勃列日涅夫同志领导的中央的总路线一起摇摆！

## 示例

```csharp
using StrangeSort.BrezhnevSort;

var values = new[] { 999, -3, 42, 0 };
var result = BrezhnevSorter.RewriteAsOrdinalSequence(values);
// result = [1, 2, 3, 4]
```

## 要点

1. 输出只由输入长度决定。
2. 它不是重排，而是重写。
3. 输入值再特殊，也不会影响结果。

## 相关规范

[公开算法行为契约](https://github.com/yhcedpn/StrangeSort/blob/main/docs/contracts/public-algorithm-behavior.md)
