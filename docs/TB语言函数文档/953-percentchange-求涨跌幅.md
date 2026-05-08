---
title: "PercentChange-求涨跌幅"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=953"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "953"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# PercentChange-求涨跌幅

### PercentChange-求涨跌幅

```cpp
Numeric PercentChange(Series<Numeric> Price,Numeric Length)
```

**说明：**

> 该函数计算指定周期内的数值型序列值的涨跌幅。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Series&lt;Numeric&gt; | 用于求涨跌幅的值 |
| Length | Numeric         | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的涨跌幅 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("PercentChange:" + Text(PercentChange(Open, 10)));
    }
```
