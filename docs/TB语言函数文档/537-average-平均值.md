---
title: "Average-平均值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=537"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "537"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Average-平均值

### Average-平均值

```cpp
Numeric Average(Numeric Price,Numeric Length)
```

**说明：**

> 计算指定周期内的数值型序列值的平均值;<br>
> 当序列值的CurrentBar小于Length时，该函数返回无效值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Numeric | 用于求和的值 |
| Length | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的平均值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {
                Numeric value = Average(Open, 5);
                Print("Symbol:" + Symbol + ",Average:" + Text(value));
            }
        }
    }
```
