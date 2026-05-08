---
title: "Momentum-求动量"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=952"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "952"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Momentum-求动量

### Momentum-求动量 

```cpp
Numeric Momentum(Series<Numeric> Price,Numeric Length)
```

**说明：**

> 该函数计算指定周期内的数值型序列值的动量值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Series&lt;Numeric&gt; | 用于求动量的值 |
| Length | Numeric         | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的动量值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Print("Momentum:" + Text(Momentum(Open, 10)));
    }
```
