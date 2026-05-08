---
title: "AvgTrueRange-求平均真实范围"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=940"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "940"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# AvgTrueRange-求平均真实范围

### AvgTrueRange-求平均真实范围 

```cpp
Numeric AvgTrueRange(Numeric Length)
```

**说明：**

> 该函数计算当前周期的真实高点和真实低点的Length周期的平均差值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Length | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 平均真实范围 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("AvgTrueRange:" + Text(AvgTrueRange(10)));
    }
```
