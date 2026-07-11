# StrangeSort 领域上下文

## 目的

`StrangeSort` 是一个 .NET 10 类库，提供以历史人物命名、且有意不遵循传统排序语义的算法。算法名称、公开方法名和既有行为共同构成公开 API；不得将这些算法静默改造成常规排序算法。

精确的输入、输出、异常和引用语义以 [公开算法行为契约](docs/contracts/public-algorithm-behavior.md) 为准。修改公开行为时，必须在同一次改动中更新该契约、测试以及受影响的 README 或 Wiki 文档。

## 核心术语

- **奇异算法**：名称和行为均为公开协议的一部分；每种算法的结果不一定有序。
- **数组重载**：接受 `T[]` 的公开方法。除行为契约特别说明外，它不修改输入数组；引用返回规则也是协议的一部分。
- **列表重载**：接受 `List<T>` 的公开方法。它原地修改列表；发生异常时允许留下部分修改，不提供回滚。
- **默认比较器**：调用方传入 `null` 比较器时使用 `Comparer<T>.Default`。只有实际需要比较时，才要求 `T` 可比较。
- **显式随机源**：调用方传入的 `Random`。对同一输入、策略和随机种子，要求数组和列表重载分别可复现，且结果一致的算法会在行为契约中明确说明。
- **有序子序列**：从原输入中删除元素而得到的序列，幸存元素的相对顺序不变。

## 算法词汇

- **StalinSort / `RemoveOutOfOrder`**：从左到右保留不小于最后保留值的元素，得到有序子序列。
- **ThanosSort / `PruneUntilSorted`**：反复按移除策略随机删除当前序列长度的下取整或上取整一半元素，直至有序。
- **EpsteinSort / `RetainOnlyMinorsAndSort`**：保留 `[0, 18)` 内的数值后排序。
- **BrezhnevSort / `RewriteAsOrdinalSequence`**：忽略输入值，只按长度改写或生成 `1..n`。
- **TrumpSort / `ShuffleAndWin`**：执行一次 Fisher-Yates 随机重排，不保证有序。

## 相关决策

- [ADR-0001：奇异算法的公开语义是刻意设计](docs/adr/0001-published-strange-algorithm-semantics.md)
- [ADR-0002：数组与列表重载具有不同的所有权和失败语义](docs/adr/0002-array-and-list-overload-semantics.md)
- [ADR-0003：显式随机源须支持可复现行为](docs/adr/0003-seeded-randomness-is-reproducible.md)
