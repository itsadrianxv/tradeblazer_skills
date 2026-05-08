---
title: "LinearRegValue-线性回归值"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=579"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "579"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# LinearRegValue-线性回归值

### LinearRegValue-线性回归值

```cpp
Numeric LinearRegValue(Numeric Price,Numeric Length,Numeric TgtBar)
```

**说明：**

> 计算指定周期内的数值型序列值的线性回归值;<br>
> 当序列值的CurrentBar小于Length时，该函数返回无效值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price  | Numeric | 用于求线形回归的值 |
| Length | Numeric | 需要计算的周期数 |
| TgtBar | Numeric | 计算历史或未来的Bar的线形回归值，0为当前Bar，>0为历史的Bar,<0为未来的Bar |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的数值型序列值的线性回归值 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {
                //求线性回归的角度
                Numeric value = LinearRegValue(High, 5);
                Print("Symbol:" + Symbol + ",LinearRegValue:" + Text(value)); 
            }
        }
    }
```
