---
title: "PercentR-求威廉指标"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=963"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "963"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PercentR-求威廉指标

### PercentR-求威廉指标 

```cpp
Numeric PercentR(Numeric Length)
```

**说明：**

> 该函数计算指定周期内的数值的威廉指标值。
> 公式应用中%R=100-PercentR()。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Length | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值的威廉指标值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("PercentR:" + Text(PercentR(10)));
    }
```
