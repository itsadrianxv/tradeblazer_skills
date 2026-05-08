---
title: "WAverage-求权重平均"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=947"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "947"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# WAverage-求权重平均

### WAverage-求权重平均 

```cpp
Numeric WAverage(Series<Numeric> Price,Numeric Length)
```

**说明：**

> 该函数计算指定周期内的数值型序列值的权重平均值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Series&lt;Numeric&gt; | 用于求权重平均的值 |
| Length | Numeric         | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的权重平均值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("WAverage:" + Text(WAverage(Open, 10)));
    }
```
