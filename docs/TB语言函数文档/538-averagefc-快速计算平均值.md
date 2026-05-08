---
title: "AverageFC-快速计算平均值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=538"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "538"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# AverageFC-快速计算平均值

### AverageFC-快速计算平均值

```cpp
Numeric AverageFC(Numeric Price,Numeric Length)
```

**说明：**

> 计算指定周期内的数值型序列值的平均值；<br>
> 当序列值的CurrentBar小于Length时，该函数返回无效值；<br>
> 使用该函数时,第二个参数不能使用变量.如果第二个参数需要使用到变量,请使用Average函数。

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
                Numeric value = AverageFC(Open, 5);
                Print("Symbol:" + Symbol + ",AverageFC:" + Text(value));
            }
        }
    }
```
