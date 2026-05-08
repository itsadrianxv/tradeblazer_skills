---
title: "Median-中位数"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=542"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "542"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Median-中位数

### Median-中位数

```cpp
Numeric Median(Numeric Price,Numeric Length)
```

**说明：**

> 计算指定周期内的数值型序列值的中位数;<br>
> 当序列值的CurrentBar小于Length时，该函数返回无效值;<br>
> 如果Length为偶数，返回值为两个中位数的平均值，如果Length为奇数，返回值为中位数。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Numeric | 用于求中位数的值 |
| Length | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的中位数 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {
                Numeric value = Median(High, 5);//求中位数
                Print("Symbol:" + Symbol + ",Median:" + Text(value));
            }
        }
    }
```
