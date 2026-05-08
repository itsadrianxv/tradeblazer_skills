---
title: "PriceOscillator-求振荡"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=954"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "954"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PriceOscillator-求振荡

### PriceOscillator-求振荡 

```cpp
Numeric PriceOscillator(Numeric Price,Numeric FastLength,Numeric SlowLength)
```

**说明：**

> 该函数计算快慢速周期的数值型序列值的振荡值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price      | Numeric | 用于求振荡的值 |
| FastLength | Numeric | 需要计算的快线周期数 |
| SlowLength | Numeric | 需要计算的慢线周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 快慢速周期的数值型序列值的振荡值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("PriceOscillator:" + Text(PriceOscillator(Open, 10, 20)));
    }
```
