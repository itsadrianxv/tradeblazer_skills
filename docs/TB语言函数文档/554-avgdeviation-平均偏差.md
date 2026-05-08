---
title: "AvgDeviation-平均偏差"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=554"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "554"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# AvgDeviation-平均偏差

### AvgDeviation-平均偏差

```cpp
Numeric AvgDeviation(Series<Numeric> Price,Numeric Length)
```

**说明：**

> 计算指定周期内的数值型序列值的平均背离值。<br>
> 当序列值的CurrentBar小于Length时，该函数返回无效值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price    | Series&lt;Numeric&gt; | 用于计算平均背离的值 |
| Length   | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的平均背离值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {
                Numeric value = AvgDeviation(High, 5);//求平均偏差
                Print("Symbol:" + Symbol + ",AvgDeviation:" + Text(value)); 
            }
        }
    }
```
