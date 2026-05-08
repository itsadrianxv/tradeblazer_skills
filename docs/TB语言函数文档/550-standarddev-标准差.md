---
title: "StandardDev-标准差"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=550"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "550"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# StandardDev-标准差

### StandardDev-标准差

```cpp
Numeric StandardDev(Numeric Price,Numeric Length,Numeric DataType)
```

**说明：**

> 该函数计算指定周期内的数值型序列值的标准差;<br>
> 当序列值的CurrentBar小于Length时，该函数返回无效值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price    | Numeric | 用于求标准差的值 |
| Length   | Numeric | 需要计算的周期数 |
| DataType | Numeric | 求标准差的类型，1 – 求总体方差，2 – 求样本方差 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的标准差 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {
                Numeric value = StandardDev(High, 5, 1);//求标准差
                Print("Symbol:" + Symbol + ",StandardDev:" + Text(value)); 
            }
        }
    }
```
