---
title: "AdaptiveMovAvg-求卡夫曼自适应移动平均"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=948"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "948"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# AdaptiveMovAvg-求卡夫曼自适应移动平均

### AdaptiveMovAvg-求卡夫曼自适应移动平均

```cpp
Numeric AdaptiveMovAvg(Series<Numeric> Price,Numeric EffRatioLength,Numeric FastAvgLength,Numeric SlowAvgLength)
```

**说明：**

> 该函数计算指定参数的数值型序列值的卡夫曼自适应移动平均值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price          | Series&lt;Numeric&gt; | 需要进行移动平均计算的值 |
| EffRatioLength | Numeric         | 用于计算效率比的值 |
| FastAvgLength  | Numeric         | 快速平均需要的周期数 |
| SlowAvgLength  | Numeric         | 慢速平均需要的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定参数的数值型序列值的卡夫曼自适应移动平均值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print(" AdaptiveMovAvg:" + Text( AdaptiveMovAvg(Open, 15, 10, 20)));
    }
```
