---
title: "SAverage-求平滑平均"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=946"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "946"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# SAverage-求平滑平均

### SAverage-求平滑平均 

```cpp
Numeric SAverage(Numeric Price,Numeric Length)
```

**说明：**

> 该函数计算指定周期内的数值的平滑平均值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Numeric | 用于求平滑平均的值 |
| Length | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值的平滑平均值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("SAverage:" + Text(SAverage(Open, 10)));
    }
```
