---
title: "Covar-协方差"
source: "https://tbq3.tbquant.net/helper?product_id=991&keyword=TB语言函数文档&content_id=551"
product_id: "991"
keyword: "TB语言函数文档"
content_id: "551"
downloaded_at: "2026-05-07T07:33:07.824Z"
---

# Covar-协方差

### Covar-协方差

```cpp
Numeric Covar(Series<Numeric> Price1,Series<Numeric> Price2,Numeric Length)
```

**说明：**

> 计算指定周期内的两组数值型序列值的协方差。<br>
> 当序列值的CurrentBar小于Length时，该函数返回无效值。

**参数：**

| 参数名 | 类型 | 说明 |
| ------ | ---- | ---- |
| Price1 | Series&lt;Numeric&gt; | 求协方差的数据源1 |
| Price2 | Series&lt;Numeric&gt; | 求协方差的数据源2 |
| Length | Numeric | 需要的周期数 |

**返回值：**

| 类型 | 说明 |
| ---- | ---- |
| Numeric | 指定周期内的两组数值型序列值的协方差 |

**示例：**

```cpp
Events
    OnBar(ArrayRef<Integer> indexs)
    {
        Range[0:DataCount - 1]
        {
            if(CurrentBar <= 10)
            {
                Numeric value = Covar(High, Open, 5);//求协方差
                Print("Symbol:" + Symbol + ",Covar:" + Text(value)); 
            }
        }
    }
```
