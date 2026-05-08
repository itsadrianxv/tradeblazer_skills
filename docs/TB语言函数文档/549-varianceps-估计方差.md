---
title: "VariancePS-估计方差"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=549"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "549"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# VariancePS-估计方差

### VariancePS-估计方差

```cpp
Numeric VariancePS(Series<Numeric> Price,Numeric Length,Numeric DataType) 
```

**说明：**

> 计算指定周期内的数值型序列值的估计方差;<br>
> 当序列值的CurrentBar小于Length时，该函数返回无效值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price    | Series&lt;Numeric&gt; | 用于求估算方差的值 |
| Length   | Numeric | 需要计算的周期数 |
| DataType | Numeric | 求估计方差的类型，1 – 求总体方差，2 – 求样本方差 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的估计方差 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {
                Numeric value = VariancePS(High, 5, 1);//求估计方差
                Print("Symbol:" + Symbol + ",VariancePS:" + Text(value)); 
            }
        }
    }
```
