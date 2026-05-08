---
title: "LinearRegSlope-线性回归的斜率"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=577"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "577"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# LinearRegSlope-线性回归的斜率

### LinearRegSlope-线性回归的斜率

```cpp
Numeric LinearRegSlope(Numeric Price,Numeric Length)
```

**说明：**

> 计算指定周期内的数值型序列值的线性回归斜率值;<br>
> 当序列值的CurrentBar小于Length时，该函数返回无效值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Numeric | 用于求线形回归的值 |
| Length | Numeric | 需要计算的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的线性回归斜率值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {
                //求线性回归的斜率
                Numeric value = LinearRegSlope(High, 5);
                Print("Symbol:" + Symbol + ",LinearRegSlope:" + Text(value)); 
            }
        }
    }
```
