---
title: "Detrend-求趋势平滑"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=951"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "951"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Detrend-求趋势平滑

### Detrend-求趋势平滑

```cpp
Numeric Detrend(Numeric Price,Numeric Length)
```

**说明：**

> 该函数计算指定周期内的数值的趋势平滑值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Numeric | 用于求趋势平滑的值 |
| Length | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值的趋势平滑值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Detrend:" + Text(Detrend(Open, 10)));
    }
```
