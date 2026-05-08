---
title: "XAverage-求指数平均"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=943"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "943"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# XAverage-求指数平均

### XAverage-求指数平均 

```cpp
Numeric XAverage(Numeric Price,Numeric Length)
```

**说明：**

> 该函数计算指定周期内的数值的指数平均值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Numeric | 用于求指数平均的值 |
| Length | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值的指数平均值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("XAverage:" + Text(XAverage(Open, 10)));
    }
```
